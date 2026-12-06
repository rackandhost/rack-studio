# Spec: Agent-backend abstraction (harness-agnostic app)

- Status: draft, revised after technical review (Appendix B)
- Scope: capability map and initiative-level spec. Each module in the map gets its own spec (`docs/specs/<module-id>.md`) after the map is approved.
- Evidence: a throwaway ACP client run against `omp 19.4.6` and `opencode 1.19.6` (appendix A). Its code and logs were deleted; fixtures must be re-recorded (module `acp-adapter`, task 1).

## Objective

Today every agent tab is one `gentle-shell --mode rpc` process speaking Pi's RPC dialect plus the Gentle Desktop RPC extension. The app cannot host any other coding agent.

Make the app host any agent that speaks the Agent Client Protocol (ACP v1), **and** keep the current Gentle Shell experience unchanged, by putting a normalized backend contract between the UI and the wire protocols.

Users: people who run opencode, omp, Gemini CLI, Claude Code or Codex through their ACP adapters and want this workspace (panes, files, Git, terminals, browser, previews) around them; and current Gentle Shell users, who must see no difference.

Non-goals:
- Reimplementing Gentle-only features for other harnesses (profiles, subscription usage, review mode, subagent panel). They stay available only with the Pi/Gentle adapter and are hidden elsewhere.
- Supporting ACP v2 (preview). v1 is stable; v2 is a later adapter revision.
- Running the app as an ACP *agent*.
- Changing the visual design.

## Assumptions

1. The project is a fork named Rack Studio ([ADR-0005](../adr/0005-fork-rack-studio.md)); visible branding changes now, internal crate and variable names stay until the soft or hard fork decision.
2. Pi/Gentle behavior is frozen by ADR 0003 (behavior-preserving refactors): this initiative adds a seam, it does not change what Pi users see.
3. The seam is a closed `enum Harness { Pi, Acp }`, not a trait (AGENTS.md: no abstraction without a need).
4. The ACP types come from the `agent-client-protocol-schema` crate. Checked on crates.io (1.22.0): no Tokio in its dependencies, and the full `agent-client-protocol` crate (5.6.1) has Tokio only as a dev-dependency, so `smol` plus the existing `async-channel` transport is enough.
5. CI cannot run real agents; correctness is proven with recorded frames and a mock ACP agent.

## Capability map

| Module id | Responsibility | Depends on |
| --- | --- | --- |
| `fork-governance` | Name, remotes, upstream sync, license notices, credits; no code | none |
| `backend-model` | Normalized events and capabilities in `gentle-core` (`gentle_core::harness`); `Transcript` consumes them; Pi JSON mapper | none |
| `session-port` | Extract the seam in `SessionView`: a `Harness` enum (Pi or Acp), with the Gentle Desktop sidecar inside the Pi variant | `backend-model` |
| `pi-adapter` | Existing Pi + Desktop RPC dialect mapped to the model; byte-for-byte behavior parity | `backend-model`, `session-port` |
| `acp-adapter` | ACP v1 client: launch, JSON-RPC, mapping to the model, dialect quirks of omp and opencode | `backend-model`, `session-port` |
| `capability-gating` | UI shows only what the active backend's capabilities support; graceful degradation | `session-port` |
| `app-tools-mcp` (V2) | App-hosted MCP tools for `gentle_ui`, `gentle-browser`, `gentle-screen`, designed to reach remote backends | `session-port` |
| `backend-selection` | Choosing, detecting and launching a harness per tab; setup and onboarding without gentle-pi | `acp-adapter`, `capability-gating` |

Build order:

```mermaid
flowchart LR
    fork-governance
    backend-model --> session-port
    session-port --> pi-adapter
    session-port --> acp-adapter
    session-port --> capability-gating
    session-port --> app-tools-mcp
    acp-adapter --> backend-selection
    capability-gating --> backend-selection
```

`pi-adapter` ships first and alone: after it the app is identical for users and the seam exists. Everything after is additive.

Milestones:
- **V1**: `backend-model`, `session-port`, `pi-adapter`, `acp-adapter`, `capability-gating`, `backend-selection`. Pi, omp, opencode and any ACP v1 agent in one workspace; no dead buttons.
- **V2**: `app-tools-mcp` (and optionally a deep rename if the fork becomes a hard fork).

## Tech stack

Rust 2024, GPUI + gpui-kit, `serde_json`, `async-channel`, `smol`. New dependency candidate: `agent-client-protocol-schema` (types only, no Tokio; adding a dependency needs a Code Owner review per `docs/security.md`). The full `agent-client-protocol` crate is not needed. MCP (V2) is decided in `app-tools-mcp`.

## Commands

```bash
cargo fmt
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test
node scripts/check-locales.mjs          # any new user-facing string needs en + es
cargo run -p gentle-shell-gpui -- [FOLDER] [-p "text"]
GENTLE_SHELL_GPUI_DATA_DIR=$(mktemp -d) target/release/gentle-shell-gpui $(mktemp -d)   # isolated manual test
```

## Project structure

```text
crates/core/src/harness/          # NEW pure model: event.rs, capabilities.rs, pi.rs (mapper), tests
crates/core/src/transcript.rs     # consumes harness::Event instead of Pi JSON
crates/pi-rpc/                    # transport only; the pure Pi JSON mapper lives in core (harness/pi.rs)
crates/acp-client/                # NEW: ACP client (schema types, transport, dialects), no GPUI
crates/app/src/features/session/  # SessionView talks to a `Harness` enum (Pi | Acp)
# V2: crates/app/src/features/tools_mcp/ (app-hosted MCP tools)
docs/specs/                       # this file and one spec per module
```

Dependency rules (extend `architecture.md`): `core` still depends on nothing project-internal; the ACP crate, like `pi-rpc`, must not know GPUI or tabs; `app` depends on both adapters, never the reverse.

## The contract (`backend-model`)

The contract is the shape below, not a final API; the module spec fixes names and fields. Where they differ, [`backend-model.md`](backend-model.md) wins: its `Event` (`Message`, `Tool`, `Context`, `SessionTitle`, `OptionChanged`, `ShellRun`, …), its `ToolKind` (with `Delete`, `Move`, `Fetch`) and its `Capabilities` replace the rows below. `Ask` and the command catalog (`Commands`) are not events of that enum: they belong to `session-port`. The table stays as the initiative's map of sources. For `session-port`: today `events.rs` and `transcript.rs` read the end of a compaction differently (`events.rs` also checks `cancelled` and `success`), and one `Compaction` event must keep both readings.

**Events (backend → app).** Everything the UI renders is derivable from these:

| Event | Carries | Source in Pi | Source in ACP |
| --- | --- | --- | --- |
| `TurnStarted` / `TurnEnded` | stop reason, optional turn usage | `agent_start` / `agent_settled` | `session/prompt` request / response `stopReason` + `usage` |
| `MessageDelta` | message id (optional), role, `Text` or `Thinking`, text | `message_update` | `agent_message_chunk`, `agent_thought_chunk`, `user_message_chunk` |
| `ToolStarted` | call id, **optional** tool name, `ToolKind`, title, input | `tool_execution_start` | `tool_call` |
| `ToolUpdated` | call id, status, optional title or input, content (text, diff, image), raw output | `tool_execution_update` / `_end` | `tool_call_update` |
| `Plan` | ordered entries with status | synthesized from the `todo` tool | `plan` (omp); opencode: shim from `todowrite` |
| `Usage` | context used and size, cumulative cost | `get_session_stats` | `usage_update` |
| `SessionInfo` | title | `session_info_changed` | `session_info_update` |
| `Commands` | name, description, input hint | `get_commands` | `available_commands_update` |
| `Options` | model, mode, thinking selectors and current values | `get_state` + lists | `configOptions` / `config_option_update` |
| `Ask` | permission request, or form with schema; answered via a command | `extension_ui_request` | `session/request_permission`, `elicitation/create` |
| `Notice` | level, text | `notify` | `notice` or an agent message |
| `Queue` | steering and follow-up lists | `queue_update` | none |
| `Extension` | opaque JSON, adapter-tagged | In-stream Gentle events (`gentle-agents.*`, `gentle_ui`, `details.gentleJobs`); the Desktop RPC channel is a sidecar, not an event | none |

`ToolKind` is a closed set (read, edit, execute, search, think, other) taken from ACP; the Pi adapter derives it from the tool name. The tool **name** is optional and never synthesized: opencode does not send it, and omp's `edit` carries arguments that are not Pi's.

**Commands (app → backend):** `Prompt { text, attachments, delivery }`, `Cancel`, `SetOption`, `NewSession`, `LoadSession`, `ListSessions`, `Answer(AskId, outcome)`, `RunSlash`.

**Capabilities** are data, read once per session, and every optional UI path checks them:

| Capability | Values | Pi/Gentle | omp | opencode |
| --- | --- | --- | --- | --- |
| `steer` | `None`, `Native` (queue visible, restorable), `Replace` (second prompt joins the running turn; the first prompt answers `cancelled`), `Merge` (both prompts answer `end_turn` for one turn) | Native | Replace | Merge |
| `queue_view` | bool | yes | no | no |
| `sessions` | list, load, resume, fork, close, rename, delete (each a flag) | all | list, load, resume, fork, close | list, load, resume, fork, close |
| `plan_events` | bool | via shim | yes | via shim |
| `ask_user` | none, permission, form | form | permission, form | permission |
| `tool_names` | bool | yes | yes | no |
| `subagents`, `jobs` | structured / none | structured | none | none |
| `compaction` | structured / text | structured | text | text |
| `permission_modes` | live / restart / none | live | restart (launch flag) | restart (config) |
| `usage_cost` | bool | yes | yes | yes |
| `images` | bool (ACP: `promptCapabilities.image`; when false the drop and paste of images is disabled with a notice) | yes | yes (advertised, not exercised in the spike) | yes (advertised, not exercised in the spike) |
| `inline_shell` | bool (`!cmd` in the composer; no ACP equivalent, the Terminal panel exists) | yes | no | no |
| `desktop` | bool: the Gentle Desktop sidecar exists (profiles, subscription usage, review mode, config stores, agents and jobs) | yes | no | no |

Invariants:
1. The model is pure and lives in `gentle-core`; no IO, no clock, no GPUI.
2. A capability that is absent hides the feature. It is never shown as an empty or broken panel.
3. The adapter, not the UI, resolves dialect quirks (for example omp's `cancelled` answer to a prompt that a steer superseded must not surface as a user cancel).
4. Gentle-only data reaches the app in two ways: the Desktop sidecar (Pi variant only) and `Extension` events for in-stream data. Both are interpreted by Gentle-only code gated on the `desktop` capability.
5. Paths crossing the seam are host paths; adapters translate with `core::backend`.

### Mixed workspaces: global screens

A workspace may hold Pi tabs and ACP tabs at once. Window-level screens read from the active tab through `Workspace::active_session`, so each needs a rule:

| Screen | Active tab is Pi | Active tab is ACP |
| --- | --- | --- |
| Agents dock, Jobs chip, Review mode chip | Current behavior (sidecar) | Hidden |
| Profiles | Current behavior | Applies to Gentle Shell only: reads and writes its files, labeled as such; hidden when the workspace has no Pi tab and no Gentle Shell install |
| Usage | Current behavior | Local stats for Gentle Shell only, labeled; the ACP tab's own context and cost stay in its composer chips |
| Sessions | Pi sessions (sidecar or files) | The tab's harness `session/list` and `session/load`, when `sessions.list` is true |
| Settings | Current behavior | Gentle Shell sections show their data, labeled; harness-specific sections are not offered |

Each screen states which scope it shows (this tab, Gentle Shell, or global). The implementation lives in `capability-gating`.

## Module outlines

Each outline is what its own spec must settle. Tasks are sized later by `planning-and-task-breakdown`.

### `fork-governance`
- Decide name and branding scope, `upstream` remote, rebase vs merge policy, which upstream directories stay untouched to keep merges cheap.
- Keep MIT notices and `CREDITS.md`.
- Output: an ADR (`docs/adr/0005-...`). No code.

### `backend-model`
- Add `crates/core/src/harness/` (`gentle_core::backend` already exists and means where agents run; "harness" names the agent program). `Transcript` is rewritten to consume `harness::Event`; the pure mapper from Pi JSON to `Event` lives in core (`harness/pi.rs`). Detailed in [`backend-model.md`](backend-model.md).
- Characterization first (ADR 0003): record real Pi event streams and `get_messages` payloads as fixtures; assert the resulting `Transcript` is identical before and after.

### `session-port`
- The seam has two layers. **Core `Harness`**: conversation, streaming, tools, cancel, permissions and questions, modes and models, basic usage, session list and load. Both drivers implement it. **Gentle Desktop sidecar** (`Option<DesktopChannel>`): the eight `gentle-shell.desktop-rpc/v1` slices (permission, supervision, subscription, config, design, review, sections, reads). It exists only inside `Harness::Pi`, owned by `SessionView`, because it travels multiplexed on the same stdin and stdout as its `PiProcess` (`desktop_rpc.rs`: each call is a standard Pi prompt), so its lifetime is the process's. It never enters the generic `Event`. Window-level screens read it through `Workspace::active_session`, or through the first Pi tab for global settings.
- `enum Harness { Pi(PiDriver), Acp(AcpDriver) }`, a closed enum rather than a trait object (AGENTS.md: no abstraction without a need; no `async-trait`; exhaustive matches; direct access to the Pi sidecar). It also owns the app-to-harness `Command` and the `Ask` request types, which need the call sites in `rpc.rs` and `submit.rs` in view.
- `SessionView` state (`Backend`, `Models`, `Usage`, `TurnActivity`, `TodoIsland`, `ExtensionUi`) is fed from `Event`, not from JSON paths; Gentle-only state is fed from the sidecar and from `Extension` events.
- Persistence: `SavedPane` (`crates/app/src/features/workspaces/mod.rs`) gains `harness: Option<SavedHarness>`, absent meaning Pi. `SavedPane.session` stays `Option<PathBuf>` for Pi; an ACP pane keeps its opaque `sessionId` inside `SavedHarness::Acp { harness_id, session_id }`, so an old `workspaces.json` loads unchanged and no path/ID ambiguity exists. The pane stores the harness **id** (resolved to a command at restore time), not a raw command line, so editing the file cannot make the app run an arbitrary command.

### `pi-adapter`
- Wraps `PiProcess` and `desktop_rpc`; maps Pi/Gentle messages to `Event`/`Command`; advertises the capability row above.
- Exit gate: no user-visible difference (golden transcripts, existing tests, manual smoke of a real session).

### `acp-adapter`
- Launch: command + args per harness (`omp acp`, `opencode acp`, any custom command) through `pi_rpc::command` (Windows no-window flag, login `PATH`, process group on Unix, Job Object on Windows, same process-tree kill rules), in local, WSL2 and command backends.
- Paths: `session/new` `cwd`, `locations`, diff paths and any `fs/*` path live in the backend's path space. The driver translates host to backend with `Backend::path` and backend to host with `Backend::host_path` (`crates/core/src/backend.rs`). `Backend::distro_path` is not the right call: it only handles WSL share paths and returns `None` for Local, Command and `C:\` paths.
- Types: the `agent-client-protocol-schema` crate. Transport stays the `pi-rpc` pattern: blocking reader and writer threads split on LF, `async-channel` to `smol`, a small bidirectional JSON-RPC dispatcher (the app answers `session/request_permission` and `elicitation/create`). No Tokio.
- Tolerant parsing: dispatch on `params.update.sessionUpdate` over `Value`, deserialize each known variant separately, ignore unknown ones; one bad update never drops the connection.
- Initialize with `protocolVersion: 1`; advertise `plan`, `session.notices`, `session.compaction`, boolean config options, elicitation `form`. Do **not** advertise `terminal` or `fs.writeTextFile`. `fs.readTextFile` is decided in the spec (it would let agents see unsaved editor buffers). `images` capability comes from the agent's `promptCapabilities.image`.
- Auth: reuse local credentials when the agent offers it; terminal-login agents open a terminal tab with the command.
- Dialect handling observed in the spike: omp steer-as-replace (the superseded prompt's `cancelled` is not shown as a user cancel), opencode steer-as-merge, one `agent_thought_chunk` per token from opencode (coalesce in the drain batch before render), `tool_call` with empty `rawInput` filled by a later update (opencode), no tool `name` (opencode, never synthesized), `todowrite` shim, unsupported `session/delete` and no client title method (hide rename and delete).
- Tests: recorded frames per harness as fixtures plus a mock ACP agent in-process.
- Lifecycle: shutdown is `session/cancel` (if a turn is active), close stdin (EOF), a short grace, then terminate the process group (`process_group(0)` and SIGTERM on Unix; `taskkill /T /F` plus the Job Object on Windows). This differs from Pi, whose launcher needs SIGTERM first because Pi drops its handler on stdin EOF.
- Diagnostics: a stderr ring buffer per tab (like `Backend.stderr` today) and a timeout on `initialize`, `session/new`, `session/load` and `session/list`, so a hung or misconfigured agent shows its real stderr instead of staying on "Starting…".
- Resume: `preload_session` (reading the Pi `.jsonl` before the process starts) applies to Pi only. An ACP tab shows a loading state until `session/load` or `session/resume` completes and the replay fills the transcript through `Event::Reset`.
- Before this spec (AC0): a micro-spike against `omp acp` and `opencode acp` for the exact `ContentBlock::Image` shape and for the answer when no credentials exist (`authMethods` and `authenticate`); the first spike did not cover either.

### `capability-gating`
- Inventory every feature that reads Pi-only data (Agents panel, Jobs chip, profiles, usage windows, review mode, session rename and delete, queue chip, ODD phase, device and browser detection by tool name) and bind each to a capability.
- Result: on an ACP backend the title bar, settings and palette show only supported entries; no dead buttons.

### `app-tools-mcp` (V2, out of V1)
- Not part of V1. In V1 the app tools (`gentle_ui`, `gentle-browser`, `gentle-screen`) are hidden for ACP tabs by capability.
- Why: a loopback HTTP server on the host is unreachable from agents running in WSL2, a container or a VM (`GENTLE_SHELL_GPUI_INSTANCE` is already not passed to those backends). V2 must pick a design that crosses `core::backend`: a small stdio bridge launched inside the same backend as the agent, or a loopback server restricted to `Backend::Local`.
- Findings that carry over from the spike (local backend): both omp and opencode connect to an HTTP MCP server, list tools and call them with structured arguments; opencode aborts MCP calls at 60 s (`-32001`), so tools return within a few seconds and a panel that waits for the user returns "shown" while the edits come back as a follow-up user message (as `/gentle-ui:event` does today); an MCP call carries its own `progressToken`, not the ACP `toolCallId`, so panels get their own id; omp shows MCP tools to the client as a fake `bash` command.
- Security when built: bind to loopback on a random port, per-run bearer token via `headers`, validate `Origin`, no secrets in tool results, per-tab scoping, Code Owner security review.
- The Pi extension path (`gentle-ui.ts`) stays untouched.

### `backend-selection`
- Per tab and per workspace default; detection of `omp`, `opencode` and custom commands on the login PATH (`pi_rpc` already probes it for Gentle Shell).
- First-run setup must no longer require Node, `gentle-pi` or Engram when the chosen backend does not need them.
- New strings in `crates/core/locales/en.json` and `es.json`.

## Testing strategy

- Pure model and mappers: unit tests in `gentle-core` and the adapters with recorded frames; cases: steer replace and merge, cancel racing a turn end, tool update before start, missing tool name, replay of a loaded session, unknown update kinds (ignored, never fatal).
- Parity: golden `Transcript` equality for Pi fixtures before and after `session-port`.
- Capability gating: state tests per capability set (Pi, omp, opencode, empty).
- MCP (V2): server unit tests plus a smoke test with a real harness; failure case at 60 s timeout; a remote-backend case.
- No tests that restate the implementation (repo rule). Real-agent runs are manual smoke, documented in `docs/development.md`.

## Boundaries

- Always: behavior-preserving steps for the Pi path; fixtures before refactor; `fmt`, `clippy`, `test`, `check-locales` before each commit; every new string in en and es; child processes through `pi_rpc::command`.
- Ask first: new dependencies (`agent-client-protocol-schema`; an MCP crate in V2); changes to `workspaces.json` schema; any change to `.github/`, `packaging/`, `Cargo.*`; advertising ACP `terminal` or `fs.write*`.
- Never: break the Pi path to simplify the seam; show a Gentle-only feature against a backend that lacks it; put Gentle-specific logic in the ACP adapter; send secrets or tokens through model-visible content; test against someone's real app (use the isolated data dir).

## Success criteria

1. After `pi-adapter`: all existing tests pass, golden transcripts match, and a manual session shows no visible difference; CI green on macOS, Windows and Linux.
2. With `omp acp` and `opencode acp`, a tab can: start, stream text and thinking, show tool cards with diffs, cancel in under one second, switch model and mode, answer a permission request, show context and cost, list and resume a saved session.
3. With either harness, no screen shows an empty or broken panel; the capability inventory in `capability-gating` is complete and tested.
4. (V2) `gentle_ui` renders a native panel from an app-hosted MCP server on at least one local backend and on a remote one, with every call returning in a few seconds; in V1 `gentle_ui`, `gentle-browser` and `gentle-screen` are hidden for ACP tabs.
5. A saved workspace from before the change opens unchanged.

## Risks

| Risk | Mitigation |
| --- | --- |
| The seam leaks Pi shapes and ACP agents look second-class | Model derived from the union of both (table above); review it before `session-port` starts |
| Large `session` feature (about 49k lines) makes `session-port` slow and risky | Strangler order: events first, commands second, state third; golden tests at each step |
| Harness dialects drift (omp already had steering bugs, see its issues #1050, #10707) | Quirks isolated in the adapter, one fixture set per harness, version recorded in the fixture |
| Upstream keeps changing the files this touches | `fork-governance` sync policy; land `backend-model` and `session-port` early and small |
| Remote backends (WSL, command) break paths or reachability | ACP `cwd`, `locations`, diff and `fs` paths are translated with `Backend::path` and `Backend::host_path` (`crates/core/src/backend.rs`); `distro_path` is not enough (WSL shares only, `None` for Local, Command and `C:\`); launching goes through `pi_rpc::command`; tests cover a WSL-style path pair |
| Unknown ACP update kinds fail whole-notification deserialization | Dispatch on `sessionUpdate` over `Value`, deserialize each known variant on its own, drop unknown ones; a test feeds an unknown kind |

## Open questions

1. Soft fork or hard fork (ADR-0005). Decides whether the rest of the tree keeps following upstream and whether crates are ever renamed.
2. Advertise `fs.readTextFile` so agents see unsaved editor buffers? It changes what agents read.
3. V2: follow-up message format for panel edits on non-Pi backends, and how `app-tools-mcp` reaches agents running in WSL or a container (stdio bridge inside the backend, or `Backend::Local` only).
4. Which harnesses are officially supported (tested with fixtures). Proposed: `gentle-shell`, `omp` and `opencode`; any other ACP agent (Claude, Codex, Gemini through their adapters) is best effort through a custom command.
5. Should the todo island fall back to `todowrite` parsing for opencode, or stay hidden?
6. Mixed-workspace global screens (see the table above): is "first Pi tab of the workspace" the right source for Profiles and Usage, or should they read files only?

## Appendix A: spike results (2026-12-06)

Single runs per scenario, one model per agent (omp: `anthropic/claude-sonnet-5-5`; opencode: free `opencode/big-pickle`). Not tested: images, `fs/write_text_file`, `terminal/*`, `session/fork`, URL elicitation, structured compaction with real content, Windows, `authenticate`, Claude, Codex and Gemini through adapters.

| Area | omp 19.4.6 | opencode 1.19.6 |
| --- | --- | --- |
| Handshake | `agentInfo`, `authMethods: [agent]`, `_meta.steering.supported` | `authMethods: [opencode-login]` |
| Session capabilities | list, fork, resume, close, `loadSession` | same |
| Streaming | text; some thought chunks | text; one thought chunk per token (684 updates over the runs) |
| Tool calls | `name`, `kind`, `title`, `rawInput`, `locations`, `diff` content | `kind`, `title`; no `name`; `rawInput` filled in a later update; diff content seen |
| Cancel | answered in about 1 ms, `cancelled` | about 0.3 s, `cancelled` |
| Mid-turn prompt | first prompt `cancelled`, second finishes the work | both `end_turn`, identical usage, one merged turn |
| Usage | `usage_update` with cost; per-turn tokens in response | same, cost 0 on free models |
| Config | `mode` (default, plan), `model`, `thinking` via `session/set_config_option` | `model`, `mode` |
| Permissions | `session/request_permission` with `--approval-mode always-ask`; none by default | same, when config says ask |
| Questions | `elicitation/create` form with `oneOf` | no question tool |
| Plan | `plan` updates from `todo` | `todowrite` tool call only |
| Slash commands | about 100, built-ins plus `skill:*`; description and hint only | skills and commands |
| `/compact` | text message ("Nothing to compact") | summary streamed as message text |
| Sessions | list (`_meta.messageCount`), load replays user and agent chunks | list with title, load replays |
| `session/delete` | `Unknown ACP ext method` | `-32601` |
| Subagents | announced `subagents: {}`; no `subagent_update`; `task` and `wait` are plain tool calls | same; `task` plain tool call |
| MCP over HTTP | connects, lists, calls; survived a 75 s call; presents tools to the client as a fake `bash` command | connects, lists, calls; 60 s timeout (`-32001`) |

Tool argument shapes seen (they differ from Pi's, which is why tool names are never synthesized): omp `edit` has `name: "edit"` and `rawInput: {"input": "<hashline>"}`; opencode `read` has no `name` and `rawInput: {"filePath": …}`.

## Appendix B: revision log

Technical review, 2026-12-06 (confirmed by the owner):

1. ACP types come from the `agent-client-protocol-schema` crate. Checked on crates.io: its dependencies are `serde`, `serde_json`, `indexmap`, `serde_with`, `strum`, `derive_more` and `anyhow`; the base crate has Tokio only as a dev-dependency. The earlier assumption that Tokio was required was wrong.
2. Tool names are never synthesized (reverses `backend-model` decision 1).
3. The seam has two layers: a core `Harness` and a Pi-only Gentle Desktop sidecar.
4. `Harness` is an enum, not a trait.
5. `app-tools-mcp` moves to V2: a loopback HTTP server cannot be reached from WSL or command backends (`docs/integrations.md` already says `GENTLE_SHELL_GPUI_INSTANCE` is not passed to them for that reason).
6. Capabilities `images` and `inline_shell` added; a rule for mixed workspaces added.
7. Remote path translation and tolerant ACP parsing added to `acp-adapter`.
8. ADR-0005: visible branding now, internal identifiers frozen until the soft or hard fork decision.

Second technical review, 2026-12-06 (confirmed by the owner):

9. Persistence moves to `SavedPane.harness: Option<SavedHarness>` (an ACP `sessionId` lives inside it; `SavedPane.session` stays a `PathBuf` for Pi).
10. Path translation uses `Backend::path` and `Backend::host_path`; `distro_path` only handles WSL shares.
11. `ToolEvent::Updated.content` is `Option<Vec<ToolContent>>` (ACP replaces the whole array).
12. Real callers of `apply` and `load_messages` include `view.rs:4378` and `view_tests.rs`.
13. The `pi-rpc` tap is dropped in favor of a `GENTLE_SHELL_BIN` wrapper; Checkpoint A no longer waits for real recordings.
14. `DesktopChannel` lives in `Harness::Pi` inside `SessionView`; ACP lifecycle, stderr ring buffer, timeouts and the resume rule are specified; a micro-spike for images and `authenticate` precedes the ACP spec; `cargo deny` joins the dependency gate.
