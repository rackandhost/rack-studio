# Tasks: harness-agnostic Rack Studio (V1 backlog)

Plan: [`plan.md`](plan.md). Scopes: XS under 1 h, S half a day, M 1 to 2 days, L 2 to 4 days.
Each task is one commit that leaves the tree compiling and green on `cargo fmt`, `cargo clippy --workspace --all-targets --locked -- -D warnings`, `cargo test` and `node scripts/check-locales.mjs`. Phases 2 to 5 are coarse: each starts with a spec task and is re-sliced after that spec is approved. V2 is listed at the end.

## Safeguards for every task

These hold whoever does the task, person or model. A task that cannot meet them stops and reports why; it never weakens a check to get green.

1. **Goldens are frozen after B1.** From B2 on, `git diff --stat <B1 commit> -- crates/core/tests/snapshots` prints nothing. A failing golden means the task is wrong, not the golden.
2. **Existing tests stay untouched until B10.** From B2 to B9, `git diff <B1 commit> -- crates/core/src/transcript.rs crates/app/src/features/session/view_tests.rs` shows no change to test inputs or assertions. Allowed test edits: `Item::Tool` literals (the new fields in B4 and `name` wrapped in `Some(…)` in B5-3, in the `transcript.rs` tests and the helpers listed in B4), and in B8 the form of the listed calls (`apply` / `load_messages` to the mapper plus `apply_event`) with the same JSON and the same assertions. No `#[ignore]`, no deleted test, no relaxed assertion, no new lint suppression.
3. **One task per session.** The input is that task's text from this file plus the spec section it names; never "do Phase 1".
4. **Diff review before merging a hard task.** Tasks marked "frontier review" or "frontier" in the table below get a review of the diff (not of the conversation) by a reviewer other than the author, and so does every checkpoint.
5. **Command output as proof.** The task's final report and commit message include the output of its Verify commands and of the checks in 1 and 2. "It passes" without output does not close a task.

### Who does each task

A starting point, not a measurement: adjust it as tasks show where cheaper models fail. "Any model" still follows rules 1 to 5; the review is of the diff.

| Task | Who does it | Review | Why |
| --- | --- | --- | --- |
| F1 | Owner | — | Product decisions |
| F2, F3 | Any model | Owner looks at the result | Assets and text; `check-locales` guards the catalogs |
| B1 | Any model | Frontier review of the scenario list | Mechanical dump of the old code; the risk is missing coverage and a deliberate break that does not fail |
| B2 | Any model | — | Types copied from the spec, no logic |
| B3 | Frontier | Frontier review | Parity details (calls seen from history, final blocks, agent-wake without images, `details` only for `gentle_ui`); goldens do not check it until B7 |
| B4, B5-1, B5-2, B5-3 | Any model | — | Compiler-guided, exact file lists |
| B6 | Any model | Frontier review if a Pi summary changes | Clear rules; existing tests catch a changed byte |
| B7 | Frontier | Frontier review | The parity gate; highest temptation to "fix" a golden |
| B8 | Any model | — | Closed list of call sites, same JSON and assertions |
| B9 | Frontier | Frontier review | Reading about 39 gates and deciding what each means is semantic judgment |
| B10 | Any model | Frontier review | Porting tests can drop assertions |
| Checkpoints A, B, C | Frontier review | Owner | Gates of the module |
| SP0, AC0, CG0, BS0, MC0 | Frontier | Owner approves | Specs: design with real trade-offs |
| SP1 | Any model | Frontier review | Pure encoder with a golden of encoded commands |
| SP2, SP3a/b/c | Frontier | Frontier review | Large, tangled with the Desktop sidecar |
| SP4 | Any model | Frontier review | Backward-compatible persistence; the load test guards it |
| PA1, Checkpoint 2 | Frontier review | Owner | Pi parity gate |
| AC0-prep | Frontier | — | Spike against real agents; the findings feed a spec |
| AC1 | Any model | Code Owner, `cargo deny` | New dependency |
| AC2 to AC5 | Frontier | Frontier review | Bidirectional protocol, concurrency, shutdown, omp and opencode dialects |
| AC6, Checkpoint 3 | Any model for fixtures; frontier review for the checkpoint | Owner | Recording and wiring fixtures is mechanical; the checkpoint is a gate |
| CG1 to CG4 | Any model | Frontier review of the first one | Applying the CG0 inventory; the first sets the pattern |
| CG5, Checkpoint 4 | Any model; frontier review for the checkpoint | Owner | State tests per capability set |
| BS1 to BS4 | Any model | Frontier review for onboarding (BS3) | Registry, per-tab choice, locales and docs are mechanical; onboarding changes first-run behavior |
| Final V1 checkpoint | Frontier review | Owner | Release gate |

## Phase 0: fork governance and visible branding
Runs in parallel with the start of Phase 1, in separate commits.

- [ ] **F1 (XS): Owner decisions in `docs/adr/0005-fork-rack-studio.md`.** Soft or hard fork, binary name (`[[bin]] name`), upstream policy (merge or rebase), data migration (adopt or start clean). Verify: owner reviews. Depends on: none.
- [ ] **F2 (M): Replace brand assets.** `packaging/icons/*`, `docs/assets/brand/*`, README images; keep MIT and the upstream credits in `CREDITS.md`. Needs assets from Rack&Host. Verify: `rg -i 'pixel rose'` finds no product use; the app shows the new icon. Depends on: F1.
- [ ] **F3 (M): Visible text rebranding.** `crates/core/locales/{en,es}.json`, `README.md`, `docs/README.md`, packaging display names, About page. App id, desktop entry, installer names and data directory are **not** touched (they wait for the data decision). Verify: `node scripts/check-locales.mjs`, `cargo test`. Split by area if more than five files. Depends on: F1.

## Phase 1: `backend-model` (approved spec)

- [ ] **B1 (S): Freeze behavior: goldens from the old code.** `crates/core/tests/golden.rs` and snapshots generated by the **current** code: after every call, `items`, `running`, `last_usage`, `Effects`, `streaming_item()`, `running_tools()`, `shells_running()` and `take_dirty()`, rendered by hand from the fields that exist today (no snapshot crate; snapshots must not change during Phase 1). Stream inputs go through `apply` / `load_messages`: scenarios of the 18 existing `transcript.rs` tests, the fake backend of `view_tests.rs:5711`, and hand-written complete streams for the gaps (abort mid-tool, compaction success, failure and cancel, auto-retry, custom messages, agent-wake, `get_messages` with tool results and `bashExecution`). `!cmd` is not a stream (`apply` ignores `bash_execution_update`): its golden calls `start_shell`, `shell_output` and `finish_shell`, including a failed request. Queue, session title and thinking level stay out (not `Transcript` state). Real recordings (a `GENTLE_SHELL_BIN` wrapper with `tee`, scrubbed of paths, tokens and content) are added to the same suite when a Shell is available.
  - Acceptance: stable across runs; breaking one `apply` arm (for example `settle_tools`) fails a golden, then reverted. Verify: `cargo test -p gentle-core --test golden`. Files: `crates/core/tests/golden.rs`, `crates/core/tests/snapshots/*`, fixtures; no `Cargo.*` change. Depends on: none.

### Checkpoint A: behavior frozen
- [ ] Suite green; goldens committed; the deliberate-break check is in the commit message; owner review.

- [ ] **B2 (S): `harness` types, no consumers.** `crates/core/src/harness/{mod,event,capabilities}.rs`: `Event` (with `ShellRun`, `Compaction::Finished.after: Option<u64>`), `MessageEvent` (`Ended.content: Option<Vec<FinalBlock>>`, `Custom`), `BlockEvent`, `ToolEvent` (`Started.name: Option<String>` and `locations`; `Updated.content: Option<Vec<ToolContent>>` and `Updated.details: Option<Value>`, `None` meaning unchanged), `ToolContent`, `ToolKind`, `DesktopOffer`, and `Capabilities` with every field of the spec (`steer`, `queue_view`, `sessions`, `plan_events`, `ask_user`, `tool_names`, `images`, `inline_shell`, `subagents`, `jobs`, `compaction`, `permission_modes`, `usage_cost`, `desktop`); `Capabilities::none()` has every optional feature off. No new dependency in `crates/core/Cargo.toml`. Verify: `cargo test -p gentle-core harness`. Depends on: none.
- [ ] **B3 (M): Pi mapper.** `crates/core/src/harness/pi.rs`: `Mapper::feed(&Value) -> Vec<Event>` (live: turn, `message_*` with indexed blocks, final blocks and `usage`, custom messages, `tool_execution_*` with `may_change_files` true only for `edit`, `write`, `bash`, `details` on updates only for `gentle_ui`, retry, compaction, queue, session info, thinking level, `extension_error`; unknown `type` yields nothing; agent-wake yields no item; updates and ends for calls never seen yield nothing) and `Mapper::history(&[Value])` on the same mapper (`Reset`, then events; a tool call joins its `toolResult` by `toolCallId`, no result means failed; `bashExecution` becomes `ShellRun`; loaded calls count as seen). `bash_execution_update` is not mapped (spec rule 10). One unit test per record type plus the edge cases in the spec; the goldens check it only from B7. Verify: `cargo test -p gentle-core harness::pi`. Depends on: B2.
- [ ] **B4 (M): `Item::Tool` gains `kind`, `title`, `locations`, `content`** with neutral defaults at every construction site; snapshots unchanged. Verify: `cargo test`. Files: `transcript.rs` plus the test helpers that build `Item::Tool` (`transcript/steps.rs:120`, `todo_view.rs:362`, `session/view.rs:4409`, `genui/tests/links.rs:216`, `genui/tests/panels.rs:1127`): one commit, the five helpers are mechanical. Depends on: B2.
- [ ] **B5-1 (XS): Accessor.** Add `Item::tool_name() -> Option<&str>` (still backed by the `String` field). Verify: `cargo test -p gentle-core`. Depends on: B4.
- [ ] **B5-2 (M, two or three commits): Move readers to the accessor,** grouped as: `core` (`transcript.rs`, `transcript/steps.rs`, `todo_view.rs`, `scroll.rs`); `app` views (`session/view.rs`, `view/transcript_list.rs`, `view/paths.rs`, `view/activity.rs`); the rest (`genui/mod.rs`, `session/rpc.rs:1079`). `ThreadItem::Tool` (`agents.rs`, `state/desktop/output.rs`, `core/activity.rs`) is another type and is not touched. Every commit compiles; behavior unchanged; goldens unchanged. Depends on: B5-1.
- [ ] **B5-3 (XS): Flip `name` to `Option<String>`** once no reader touches the field directly. Verify: `cargo test`; goldens unchanged. Depends on: B5-2.
- [ ] **B6 (M): `tools::summarize(ToolView)`.** One struct argument instead of `(name, args, details)`; Pi arms only when the name matches and their keys exist; generic path from `title`, locations and `ToolContent::Diff`; tests with omp `edit {input}` and opencode `read {filePath}`; Pi output byte-identical. Callers: `session/view.rs:3083`, `session/view/activity.rs:60`. Verify: `cargo test -p gentle-core tools`. Depends on: B5-3.
- [ ] **B7 (M): `Transcript::apply_event(&Event) -> Effects`** with `apply(&Value)` and `load_messages` as temporary wrappers over the mapper. All pre-existing tests and goldens pass unmodified (this is the mapper's parity gate); tests for update-before-start, duplicate start, a missing `name` staying `None`, `Reset` marking everything dirty and leaving `running` as it was. Verify: `cargo test -p gentle-core`. Depends on: B1, B3, B5-3.

### Checkpoint B: the new path equals the old path
- [ ] Suite green; goldens pass through the wrapper with no snapshot change; owner review.

- [ ] **B8 (S): Move every caller to events:** `session/events.rs:79`; `session/rpc.rs:928`, `:943`; the test in `session/view.rs:4378`; `session/view_tests.rs` (`load_messages` at 1112, 6363; `apply` at 3887, 4118, 4129, 6400, 6402, 6409). `start_shell`, `shell_output` and `finish_shell` stay. No call to the old API remains outside the wrappers. Verify: `cargo test`; manual smoke in an isolated data dir when a Shell with a provider is available. Depends on: B7.
- [ ] **B9 (S): `Capabilities::pi` and the ACP-shaped test.** `Capabilities::pi(desktop: Option<&DesktopOffer>)` reproducing today's decisions (inventory of the `supports`, `emits`, `supports_session_sections` and `require` sites in `app`, about 39, most in `session/state.rs`, listed in the commit message); the app builds `DesktopOffer` from `pi_rpc::desktop_rpc::Capabilities`; table test over: no Desktop RPC or still loading, 4.8.0, 4.9.0, current, no `set_permission_mode`. A hand-written ACP-shaped event sequence renders the expected items (text with `End`, tool announced by an update, diff counts, missing name, `TurnEnded` with a running tool, replay via `Reset`) and a `Plan` event is accepted without an item or a panic. Verify: `cargo test -p gentle-core`. Depends on: B2, B7.
- [ ] **B10 (M): Delete the old path and run the gates.** Remove `apply(&Value)` and `load_messages`; port the tests that fed raw JSON, `view_tests.rs` included, to the mapper; `rg 'event\["' crates/core/src/transcript.rs` and `rg 'message\["' crates/core/src/transcript.rs` print nothing; `gentle-core/Cargo.toml` dependencies unchanged; deliberate-break check repeated once; `docs/architecture.md` lists `harness`; spec status updated. Verify: the four repo commands; CI green on three OSes. Depends on: B6, B8, B9.

### Checkpoint C: `backend-model` done
- [ ] Every success criterion in the spec met with command output; without a Shell with a provider, criterion 5 is met by the arm-by-arm review of the old `apply` and the manual run is added once a provider exists; owner confirms before Phase 2.

## Phase 2: `session-port` and `pi-adapter` (coarse)

- [ ] **SP0 (M): Write and approve `docs/specs/session-port.md`.** Settles: `Command` and `Ask`; the `Harness` enum API (start, send, events, shutdown, capabilities); `DesktopChannel` inside `Harness::Pi`, owned by `SessionView`; `preload_session` for Pi only and a loading state for ACP; `SavedPane.harness: Option<SavedHarness>` (Pi absent; `SavedHarness::Acp { harness_id, session_id }`; `session: Option<PathBuf>` unchanged); the migration order of `events.rs`, `rpc.rs`, `state.rs`. Depends on: Checkpoint C.
- [ ] **SP1 (M): `Command` and `Ask` with a pure encoder** `harness::pi::encode`; the `json!({"type": …})` sites in `rpc.rs` and `submit.rs` build `Command`s; golden of encoded commands. Depends on: SP0.
- [ ] **SP2 (M): `enum Harness { Pi(PiDriver), Acp(AcpDriver) }`** with `PiDriver` wrapping `PiProcess` (single spawn site `session/lifecycle.rs:461`) and `Option<DesktopChannel>` extracted from `state/desktop`; the `Acp` variant exists but is unused until Phase 3. Depends on: SP1.
- [ ] **SP3a/b/c (L, three commits): feed `SessionView` state from `Event`:** (a) turn, queue, compaction, session info, thinking level; (b) tool activity (devices, todo, design canvas gated by name and `desktop`); (c) usage and context. First commit moves nothing but isolates `DesktopChannel`. Suite and goldens green after each. Depends on: SP2.
- [ ] **SP4 (S): Persist `SavedPane.harness`** (default Pi) with a backward-compatible load test of an existing `workspaces.json`; the pane stores the harness id, not a command. Depends on: SP2.
- [ ] **PA1 (S, gate): Pi parity.** The full suite including `view_tests.rs` passes unchanged; manual smoke in an isolated data dir (`GENTLE_SHELL_GPUI_DATA_DIR=$(mktemp -d)`) confirms no visible change when a Shell with a provider is available. Depends on: SP3c, SP4.

### Checkpoint 2
- [ ] Pi path identical to the pre-refactor app; the seam exists; the sidecar is isolated.

## Phase 3: `acp-adapter` (coarse; parallel with Phase 4)

- [ ] **AC0-prep (XS): Micro-spike** (about 30 minutes) against `omp acp` and `opencode acp`: the exact `ContentBlock::Image` shape and the answer when no credentials exist (`authMethods`, `authenticate`). Output goes into the AC0 spec. Depends on: Checkpoint 2.
- [ ] **AC0 (M): Write and approve `docs/specs/acp-adapter.md`:** transport; shutdown `session/cancel`, EOF, grace, process-group kill (`taskkill /T /F` plus Job Object on Windows); stderr ring buffer and per-request timeouts (`initialize`, `session/new`, `session/load`, `session/list`); tolerant parsing by `sessionUpdate`; path translation with `Backend::path` and `Backend::host_path`; `fs.readTextFile` decision; resume without `preload_session`. Depends on: AC0-prep.
- [ ] **AC1 (S): `crates/acp-client` and the `agent-client-protocol-schema` dependency** ("Ask first", Code Owner review). Acceptance includes `cargo deny check advisories bans sources` passing, plus the four repo commands. Depends on: AC0.
- [ ] **AC2 (M): JSON-RPC 2.0 transport and dispatcher** over `pi_rpc::command`, LF-split reader and writer threads, `async-channel`, bidirectional requests, orderly shutdown; tested against an in-process mock agent. Depends on: AC1.
- [ ] **AC3 (M): Handshake and sessions:** `initialize`, `authenticate`, `session/new`, `list`, `load`, `resume`, `cancel`; path translation with `Backend::path` and `Backend::host_path`, with a WSL-style pair test. Depends on: AC2.
- [ ] **AC4 (M): Mapper to `harness::Event`,** tolerant of unknown variants (a test feeds one), thought-chunk coalescing, `tool_call_update` with `Option<Vec<ToolContent>>`, omp steer-as-replace (the superseded prompt's `cancelled` is not shown as a user cancel), opencode steer-as-merge. Depends on: AC2, Checkpoint C.
- [ ] **AC5 (M): `session/request_permission` and `elicitation/create` to `Ask`.** Depends on: AC4, SP1.
- [ ] **AC6 (M): Real fixtures for omp and opencode in CI and the manual smoke** documented in `docs/development.md`. Depends on: AC4, AC5.

### Checkpoint 3
- [ ] An ACP tab can start, stream, show tool cards with diffs, cancel in under one second, switch model and mode, answer a permission, show usage, list and resume a session.

## Phase 4: `capability-gating` (coarse; parallel with Phase 3)

- [ ] **CG0 (S): Write and approve `docs/specs/capability-gating.md`:** the full inventory of Pi-only features each bound to a capability, and the mixed-workspace table. Depends on: Checkpoint 2.
- [ ] **CG1 to CG4 (M each):** composer (`steer`, `queue_view`, `images`, `inline_shell`); session chrome (Agents dock, Jobs, Review, todo island); global screens (Profiles, Usage, Sessions, Settings, each labeled with its scope); palette and `/` commands.
- [ ] **CG5 (S): State tests per capability set** (Pi, omp, opencode, none).

### Checkpoint 4
- [ ] No dead button or empty panel under any capability set; every changed string exists in en and es.

## Phase 5: `backend-selection` (coarse; closes V1)

- [ ] **BS0 (S): Write and approve `docs/specs/backend-selection.md`.** Depends on: Checkpoints 3 and 4.
- [ ] **BS1 to BS4 (M each):** registry and PATH detection of `gentle-shell`, `omp`, `opencode` and a custom command, local and remote; per-tab choice and workspace default; onboarding that does not require Node, gentle-pi or Engram for an ACP harness; locales (`en.json`, `es.json`) and docs (`features.md`, `integrations.md`, `architecture.md`, `development.md`).

### Final V1 checkpoint
- [ ] One workspace holds a Pi tab, an omp tab and an opencode tab; `cargo fmt`, `cargo clippy --workspace --all-targets --locked -- -D warnings`, `cargo test`, `cargo deny check advisories bans sources` and `node scripts/check-locales.mjs` green; CI green on three OSes; a saved pre-change workspace opens unchanged.

## V2 (not in V1): `app-tools-mcp`

- [ ] **MC0: Write and approve `docs/specs/app-tools-mcp.md`** after V1 is validated: a design that reaches `Backend::Wsl` and `Backend::Command` (a stdio bridge inside the backend, or loopback restricted to `Backend::Local`), the follow-up message format for panel edits, security (loopback token, `Origin`, per-tab scope) and the 60 s tool limit. Re-slice only after approval.
