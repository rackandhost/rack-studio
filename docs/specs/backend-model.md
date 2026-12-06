# Spec: `backend-model` (normalized harness events and capabilities)

- Status: approved (2026-12-06); revised after technical review (decision 1 reversed); revised again before B1 (third technical review, decisions 5 to 9)
- Parent: [`agent-backend.md`](agent-backend.md) (capability map; this is the first module, no dependencies)
- Depends on: none. Unblocks: `session-port`, `pi-adapter`, `acp-adapter`, `capability-gating`.

## Naming

`gentle_core::backend` already exists and means **where agents run** (this computer, WSL, a command). The agent program is called a **harness** here. The new module is `gentle_core::harness`. The module id `backend-model` stays (ids are stable) but code never uses "backend" for the agent.

## Objective

`Transcript` and the pure helpers around it parse Pi's wire JSON directly: `Transcript::apply(&Value)` matches on `"agent_start"`, `"message_update"`, `"tool_execution_end"`, reads `toolName`, `contentIndex`, `result.details`, and so on. Nothing else can feed the conversation.

Introduce a harness-neutral event model and capability set in `gentle-core`, move all Pi JSON interpretation into one pure mapper, and make `Transcript` consume the model. A second protocol (ACP) then only has to write another mapper.

Success is invisible: the Pi path produces exactly the same conversation as before.

### In scope

1. `gentle_core::harness::{Event, Capabilities}` and their supporting types.
2. `gentle_core::harness::pi`: pure mapper from Pi RPC records and `get_messages` payloads to `Event`s.
3. `Transcript` consuming `Event` (`apply_event`, history as events); `Item::Tool` carrying the extra fields ACP needs.
4. Pure helpers that read Pi tool names or Pi JSON and live in `core` (`tools::summarize` via the `ToolView` struct below), and `Effects::files_touched` set from the mapper. `tools::todo_tasks` reads `details.gentleTodo` (Gentle-only) and its callers (`events.rs`, `rpc.rs`) belong to `session-port`, so it stays as it is. `TurnActivity::tool_started` / `tool_ended` in `events.rs` read raw JSON in the `app` crate and stay for `session-port`.
5. Capabilities constructors for the Pi/Gentle harness (from the methods and events its Desktop RPC `capabilities` answer lists).
6. Golden-parity tests proving the above changed nothing.

### Out of scope (other modules)

- The app-to-harness `Command` type, the `Ask` request type, the `Harness` enum, the Gentle Desktop sidecar (`Option<DesktopChannel>`), and rewriting `SessionView` state and `events.rs` (all `session-port`).
- Process and transport code (`pi-rpc`, the ACP crate).
- The ACP mapper (`acp-adapter`; it implements the contract defined here).
- Hiding UI by capability (`capability-gating`).

`events.rs`, `rpc.rs`, `view.rs` and `view_tests.rs` keep working during this module through call-site adjustments only: they ask the Pi mapper for events and feed the transcript; the other raw-JSON reads in `events.rs` stay until `session-port`.

## Assumptions

1. `core` stays pure: new dependencies are limited to `serde`, `serde_json`, `regex` (architecture rule 3).
2. Mappers are pure state machines: `fn feed(&mut self, input) -> Vec<Event>`; state exists only to resolve protocol differences (message grouping, content indexes). No clock, no IO.
3. The model is derived from the union of Pi and ACP (parent spec, contract table); anything only one side can produce goes through `Extension`.
4. During migration `Transcript::apply(&Value)` may exist as a thin wrapper (`pi::events` then `apply_event`) so the existing tests keep running unchanged. It is deleted before the module is done (no shim left behind).

## Design

### Event model (`harness/event.rs`)

Illustrative; names and fields are fixed in review, shape is the requirement.

```rust
pub enum Event {
    TurnStarted,
    TurnEnded { stop: StopReason, usage: Option<TurnUsage> },
    Reset,                                   // history replaces the transcript (dirty.reset)
    Message(MessageEvent),
    Tool(ToolEvent),
    ShellRun { command: String, output: String, exit_code: Option<i64> }, // a finished `!cmd` replayed from history (Pi `bashExecution`); see rule 10
    Plan(Vec<PlanEntry>),
    Context(ContextUsage),                   // used, size, cumulative cost
    Compaction(Compaction),                  // Started | Finished { before: u64, after: Option<u64> } | Failed(String) | Cancelled
    Retry(Retry),                            // Started { attempt, max, reason } | Failed(String)
    Queue { steering: Vec<String>, follow_up: Vec<String> },
    SessionTitle(Option<String>),
    OptionChanged(OptionChange),             // model, mode, thinking level
    Notice { level: NoticeLevel, text: String },
    Extension(ExtensionEvent),               // { source, name, payload: Value }: in-stream Gentle-only data (not the Desktop RPC channel)
}

pub enum MessageEvent {
    Started { id: Option<MessageId>, role: Role, text: String, images: Vec<UserImage> }, // user messages arrive whole
    Block(BlockEvent),                       // assistant content, indexed
    Ended { content: Option<Vec<FinalBlock>>, error: Option<String>, usage: Option<Usage> },
                                             // Some: the final blocks replace all streamed ones (Pi `message_end`); None: keep them (ACP)
    Custom { kind: String, text: String, details: Value }, // a visible extension message, becomes `Item::Custom`
}
pub enum BlockEvent {
    Start { index: usize, kind: BlockKind }, // Text | Thinking | ToolAnnouncement
    Delta { index: usize, text: String },
    End   { index: usize, text: String },    // final content replaces the accumulated one
}

pub enum ToolEvent {
    Started { call: CallId, name: Option<String>, kind: ToolKind, title: Option<String>, input: Value,
              locations: Vec<String> },       // host paths: the adapter translates remote ones
    Updated { call: CallId, status: Option<ToolStatus>, title: Option<String>, input: Option<Value>,
              locations: Option<Vec<String>>, output: Option<String>,
              content: Option<Vec<ToolContent>>,  // None = unchanged; Some(v) replaces the whole array (ACP `tool_call_update` semantics)
              details: Option<Value> },           // None = unchanged; the harness payload shown while the call runs (Pi: `gentle_ui` only)
    Ended   { call: CallId, failed: bool, output: String, images: Vec<UserImage>, content: Vec<ToolContent>,
              details: Value, duration_ms: Option<u64>, may_change_files: bool },
}
pub enum ToolContent { Diff { path: String, old: String, new: String }, Text(String) }
pub enum ToolKind { Read, Edit, Delete, Move, Search, Execute, Think, Fetch, Other }
```

Rules that make mapping safe:

1. `index` in `BlockEvent` keeps Pi's `contentIndex` semantics exactly (an `End` replaces the block's text; gaps fill with tool-announcement placeholders). The ACP mapper synthesizes indexes: a new block starts when the kind changes or a tool starts.
2. `ToolEvent::Updated` or `Ended` for an unknown `call` creates the item (ACP may update before it announces, and replay sends updates only). A second `Started` for the same `call` updates, never duplicates. Pi parity: today `apply` ignores updates and ends for unknown calls (tested in `dirty_from_tracks_the_first_changed_item`), so the Pi mapper keeps the set of calls it has seen, live and from history (a resumed session gets live updates for tools loaded by `get_messages`), and drops updates and ends for any other call.
3. `name` is optional (opencode sends none) and is **never synthesized**: `Item::Tool.name` is `None` when the harness gave none. The harness `title` stays in `title`. Name-keyed code (device detection of `bash` commands, the todo tool, `files_touched`) keys on `name` for Pi and on `kind` plus `input` for generic behavior (`may_change_files` below already does).
4. `TurnEnded` while tools are running settles them, as Pi's `agent_settled` does today.
5. Unknown input is dropped by the mapper, never a panic and never an error item.
6. `may_change_files` is decided by the mapper (Pi: tool name in `edit`, `write`, `bash`; ACP: kind `Edit`, `Delete`, `Move`, `Execute`). `Effects::files_touched` is set from it. This preserves today's exact behavior, including `bash_background` not counting.
7. History is events: `Reset`, then the same `Message`/`Tool` events a live turn would produce. There is no separate load path. Pi's `get_messages` joins `toolResult` messages to the tool calls by `toolCallId` inside the mapper.
8. Gentle-only content is decided by the Pi mapper and never appears in the ACP mapper: it drops the agent-wake user message (`is_agent_wake`, only when it has no images), emits visible custom messages (`gentle-agents.*`, `display` not false, non-empty text) as `MessageEvent::Custom`, and sets `ToolEvent::Updated.details` only for `gentle_ui`. `Transcript` no longer compares tool names with `genui::TOOL`.
9. `Reset` clears items, the streaming message and the running counters and marks the list dirty with `reset`, as `load_messages` does today. It changes neither `running` nor `last_usage`; replayed assistant messages update `last_usage` through `Ended.usage`.
10. The live `!cmd` is not a protocol event: the app starts it before the `bash` request (`submit.rs`), its output arrives as `bash_execution_update`, and its end in the request's answer. `Transcript::start_shell`, `shell_output` and `finish_shell` stay as the app's API; `events.rs` keeps feeding `shell_output` until `session-port`. Only history produces an event, `ShellRun`.

### Item changes (`transcript.rs`)

`Item::Tool.name` becomes `Option<String>` and the item gains `kind: ToolKind`, `title: Option<String>`, `locations: Vec<String>` (already translated to host paths by the adapter) and `content: Vec<ToolContent>`; the other fields stay (`details` is still the Pi payload). Every site that matches on `name` handles `None`. Nothing else in `Item` changes.

### Tool summaries (`tools.rs`)

`tools::summarize` takes one struct, `ToolView { name: Option<&str>, kind, title: Option<&str>, args: &Value, locations: &[String], content: &[ToolContent], details: &Value }`, instead of today's three positional parameters (`name`, `args`, `details`).

1. A Pi-vocabulary arm (`bash`, `edit`, `write`, `read`, `grep`, `find`, `ls`, `todo`, `browser`, `screen`) applies only when `name` matches **and** the keys that arm reads are present (`command` for `bash`, `path` for `edit`, …). Output for Pi is unchanged, byte for byte.
2. Otherwise the generic path runs: title from the harness `title`, else the formatted name, else the `ToolKind` label; subject from the first location, else the first non-empty of `path`, `filePath`, `command`, `query`, `url`, `pattern`, `prompt`, `task`.
3. `+N −M` is counted from `ToolContent::Diff` when present; the Pi `details.diff` text path stays for Pi.
4. `ToolKind` chooses the icon and category label only.

### Capabilities (`harness/capabilities.rs`)

Plain data, constructed by adapters, read by the UI. Fields as in the parent spec's table: `steer` (`None`, `Native`, `Replace`, `Merge`), `queue_view`, `sessions` (list, load, resume, fork, close, rename, delete), `plan_events`, `ask_user` (none, permission, form), `tool_names`, `images` (Pi: true; ACP: `promptCapabilities.image`), `inline_shell` (`!cmd`: Pi only), `subagents`, `jobs`, `compaction` (structured or text), `permission_modes` (live, restart, none), `usage_cost`, `desktop` (the Gentle Desktop sidecar is present).

- `Capabilities::none()` is the conservative default: every optional feature off.
- `Capabilities::pi(desktop: Option<&DesktopOffer>)` reproduces what the app decides today. `DesktopOffer { methods: Vec<String>, events: Vec<String> }` is a `core` type: the app copies it from `pi_rpc::desktop_rpc::Capabilities` (`core` cannot depend on `pi-rpc`). Both lists are needed: the gates call `supports` and `emits` (`supports_session_sections` requires `get_snapshot` and the `session_snapshot` event). `None` means no Desktop RPC or not known yet, and maps to the safe value. The Shell version is not an input: it is displayed, not gated on.
- Capabilities are immutable for a session. What can change during a session (models, modes, thinking levels, commands) is an `Event`, not a capability.

### Module layout

```text
crates/core/src/harness/
├── mod.rs            # re-exports
├── event.rs          # Event and supporting types
├── capabilities.rs
└── pi.rs             # Pi record -> Event mapper; history mapper
crates/core/src/transcript.rs   # apply_event, no serde_json::Value navigation of protocol fields
```

## Parity plan (ADR 0003, characterization first)

0. **Baseline.** Before touching logic, freeze today's behavior: the existing `transcript.rs` tests stay as they are, and goldens are added for the gaps (text turn, thinking, tool success, tool failure, abort during a tool, compaction success, failure and cancel, auto-retry, custom messages, resumed `get_messages` with tool results and `bashExecution`, agent-wake filtering). Each golden is a sequence of calls on the **old** code and the state after every call: `items`, `running`, `last_usage`, `Effects`, `streaming_item()`, `running_tools()`, `shells_running()` and `take_dirty()`. Stream goldens call `apply` and `load_messages`; the `!cmd` golden calls `start_shell`, `shell_output` and `finish_shell`, because `apply` ignores `bash_execution_update`. Queue, session title and thinking level are not `Transcript` state and stay out. The golden file renders only the fields that exist at the baseline, by hand (no snapshot crate: `Cargo.*` is "Ask first"), so the new `Item::Tool` fields and the `name` type change never regenerate a snapshot.
1. Add `harness::{Event, Capabilities}` with no consumers.
2. Add `harness::pi` with one unit test per record type and the edges below. The goldens cannot check it yet (they need `apply_event`); they become its gate in step 3.
3. Add `Transcript::apply_event`; make `apply(&Value)` a wrapper over `pi::events` + `apply_event`. All existing tests and goldens must pass unchanged.
4. Switch every caller to events: `session/events.rs:79`, `session/rpc.rs:928` and `:943`, the test in `session/view.rs:4378`, and the eight call sites in `session/view_tests.rs` (`load_messages` at 1112 and 6363, `apply` at 3887, 4118, 4129, 6400, 6402, 6409). Deleting `apply` or `load_messages` before all of them move would break `cargo test`.
5. Migrate the remaining helper signature (`tools::summarize`) to model types.
6. Delete `apply(&Value)`, `load_messages` and any wrapper. Port the tests that fed raw JSON to feed the mapper's output (`view_tests.rs` included); the goldens stay as they are.

Each step compiles and passes the whole suite before the next starts.

`Item::Tool.name` becomes optional without a broken commit: first add an accessor (`Item::tool_name() -> Option<&str>`), then move the readers (twelve files build or match `Item::Tool`; `ThreadItem::Tool` in `agents.rs`, `state/desktop/output.rs`, `core/activity.rs` is another type) to it in small commits while the field is still a `String`, and only then change the field type in a last small commit. Splitting by crate would not compile, because `app` matches on `name` (for example `name == gentle_core::genui::TOOL`).

Fixture capture: event streams are not stored in session files. Real streams are recorded with a wrapper script set as `GENTLE_SHELL_BIN` (see Decision 3), which needs no change to `pi-rpc`; the wrapper is a development aid for Linux or macOS. Until a real Shell with a signed-in provider is available, the baseline goldens come from the 18 existing `transcript.rs` tests, the fake backend in `view_tests.rs` and hand-written complete streams; recorded streams are added to the same suite when available. Streams are scrubbed of paths, tokens and user content before commit.

## Commands

```bash
cargo fmt
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test -p gentle-core                  # fast loop for this module
cargo test                                 # before each commit
node scripts/check-locales.mjs             # no new user-facing strings expected; must stay green
rg 'event\["' crates/core/src/transcript.rs    # must print nothing at the end of step 6
```

## Testing strategy

- **Goldens (parity):** described above; the gate for steps 3 to 6.
- **Mapper unit tests (`harness/pi.rs`):** one test per record type and each edge: empty `usage` in an early `message_update` keeps the previous numbers; `agent_settled` with a running tool settles it; `toolcall_start` placeholders keep block positions; `text_end` replaces accumulated text; `message_end` carries the final blocks; `message_end` with `role: custom` becomes `MessageEvent::Custom` (hidden and empty ones yield nothing); an update or end for a call never started yields nothing, but one for a call loaded from history does; an unknown `type` yields no events.
- **Model rules (`transcript.rs`):** update before start creates the tool; duplicate start does not duplicate; a missing `name` stays `None` and never becomes a Pi name; `Reset` marks the whole list dirty and leaves `running` as it was; `TurnEnded` settles running tools; replayed history leaves no streaming item.
- **Tool summaries (`tools.rs`):** Pi shapes keep exactly today's output (`Edit src/a.rs +12 −3`, `Bash cargo test`); omp `edit` with `{input}` and opencode `read` with `{filePath}` produce a non-empty subject from `title` or the first location; `+N −M` comes from `ToolContent::Diff` when present; a known name with its keys missing falls to the generic path.
- **Capabilities:** table test of `Capabilities::pi` over Desktop capability lists: none (older Shell without Desktop RPC, or not known yet), 4.8.0, 4.9.0, the current one, and one without `set_permission_mode`.
- No tests that only restate a mapping table, copy fields, or check source text (repo rule).

## Boundaries

- Always: keep the Pi path byte-identical in observable behavior; commit baseline goldens before changing logic; one step per commit; keep `core` free of IO, clock and GPUI.
- Ask first: adding any dependency to `gentle-core`; changing a public `Item` variant beyond the new `Tool` fields and `name` becoming optional; touching `.github/`, `Cargo.*`, `packaging/`.
- Never: put harness-specific names or strings in `harness::event` types; synthesize Pi tool names for other harnesses; interpret Gentle-only data in generic code; leave the `apply(&Value)` wrapper in place; fix unrelated bugs in the same commit (ADR 0003).

## Success criteria

1. `cargo fmt`, `cargo clippy --workspace --all-targets --locked -- -D warnings` and `cargo test` pass on macOS, Windows and Linux CI.
2. Every golden stream and every pre-existing `transcript.rs` test produces the same results as the baseline commit, unmodified in expectation.
3. `rg 'event\["' crates/core/src/transcript.rs` and `rg 'message\["' crates/core/src/transcript.rs` return no protocol-field reads; `Transcript::apply(&Value)` and `load_messages(&[Value])` no longer exist.
4. `gentle-core`'s `Cargo.toml` dependencies are unchanged.
5. When a Shell with a signed-in provider is available: a Pi session run by hand in the isolated data dir (`GENTLE_SHELL_GPUI_DATA_DIR=$(mktemp -d)`) looks the same: streaming, thinking, tool cards, a failed tool, abort, compaction, resume from disk. Without one, the gate is criteria 1 and 2 plus the arm-by-arm review of the old `apply` against the mapper, and the manual run is added when a provider exists.
6. `Capabilities::pi` enables the same set of features that the app enables today for each tested Desktop capability list.
7. A synthetic ACP-shaped event sequence (hand-written in a test, no ACP mapper yet) renders the expected items: message with `End` text, tool announced by update only, diff content counts, plan entries accepted.

## Risks

| Risk | Mitigation |
| --- | --- |
| Hidden behavior in `apply` that the goldens do not cover | Review the old `apply` arm by arm against the mapper; add real recorded streams to the goldens when a provider is available |
| The model drifts toward Pi and ACP needs workarounds | Criterion 7 exercises ACP-shaped input before `acp-adapter` starts; the parent spec's table is the reference |
| `Event` too coarse for `session-port` | `session-port` may add variants; additive changes to a pure enum are cheap, and `Extension` is the escape hatch for Gentle-only data |
| Pi-keyed summary arms (`bash`, `edit`, `read`, …) render an empty or wrong subject for other harnesses' arguments | Arms apply only when the name matches **and** the keys they read are present; otherwise the generic path uses `title`, locations and `ToolContent::Diff`; tests use omp's `edit` and opencode's `read` shapes |

## Decisions (resolved open questions)

Approved on 2026-12-06:

1. ~~Fallback tool names derive from `ToolKind`.~~ **Reversed (technical review, confirmed by the owner):** tool names are never synthesized. `name` is `Option<String>` end to end; `ToolKind` drives the icon and category only; `tools::summarize` falls back to the harness `title` and `ToolContent::Diff`. Evidence: opencode sends `read` with `rawInput.filePath` and no `name`; omp sends `name: "edit"` with `rawInput: {"input": "<hashline>"}`. Neither matches Pi's argument keys, so a Pi-keyed summary arm would render an empty subject even for a real name.
2. `Extension` carries an opaque `Value` for **in-stream** Gentle events only (`gentle-agents.*` messages, `gentle_ui` and `gentle_design` results, `details.gentleJobs`). The Gentle Desktop RPC channel is not part of this model; it is a sidecar owned by `session-port`.
3. Real Pi streams are captured outside production code: a local wrapper script set as `GENTLE_SHELL_BIN` (`tee -a in.jsonl | gentle-shell "$@" | tee -a out.jsonl`), which also records what the app sends. No change to `pi-rpc`. Where no real Shell and provider are at hand, the goldens start from synthetic fixtures (see Parity plan).
4. `Item::Custom` stays as it is.
5. ~~`Shell` (`!cmd`) stays in the generic model.~~ **Revised (third technical review):** the live `!cmd` is not a protocol event (rule 10): it starts in the app before any request, and it ends in the answer to that request. Only the history record is an event, `ShellRun`. The `inline_shell` capability still gates the composer.

Third technical review, before B1 (2026-12-06; the owner accepted the recommendations):

6. The `Event` model covers every arm of today's `apply` and `load_messages`: `MessageEvent::Ended.content` (final blocks), `MessageEvent::Custom`, `ToolEvent::Updated.details`, `Compaction::Finished.after` optional, the Pi mapper's known-call filter (rule 2) and the `Reset` rule (rule 9).
7. `Capabilities::pi` takes a `core` `DesktopOffer` with methods and events; the Shell version is not an input.
8. Goldens record every observable the app reads from `Transcript` (`streaming_item`, running counters, dirty range) and render only baseline fields, so they never change during this module.
9. `tools::todo_tasks` and `core/activity.rs` leave this module's scope.

## Open questions

None blocking.
