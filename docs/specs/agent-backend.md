# Spec: Agent-backend abstraction (harness-agnostic app)

- Status: draft, awaiting review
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

1. The project is a fork named Rack Studio ([ADR-0005](../adr/0005-fork-rack-studio.md)); upstream sync policy and rebranding scope are decided in `fork-governance` before any code lands.
2. Pi/Gentle behavior is frozen by ADR 0003 (behavior-preserving refactors): this initiative adds a seam, it does not change what Pi users see.
3. Two implementations now justify a trait (architecture rule 8 required "a boundary that needs substitution, several implementations").
4. The official `agent-client-protocol` crate (Rust SDK, 1.0) is evaluated first; the app has no Tokio (`smol` only), so the adapter may instead hand-roll JSONL JSON-RPC over the existing `async-channel` transport (`pi-rpc` already does this for Pi).
5. CI cannot run real agents; correctness is proven with recorded frames and a mock ACP agent.

## Capability map

| Module id | Responsibility | Depends on |
| --- | --- | --- |
| `fork-governance` | Name, remotes, upstream sync, license notices, credits; no code | none |
| `backend-model` | Normalized events and capabilities in `gentle-core` (`gentle_core::harness`); `Transcript` consumes them; Pi JSON mapper | none |
| `session-port` | Extract the seam in `SessionView`: it drives a backend through the model, not through Pi JSON | `backend-model` |
| `pi-adapter` | Existing Pi + Desktop RPC dialect mapped to the model; byte-for-byte behavior parity | `backend-model`, `session-port` |
| `acp-adapter` | ACP v1 client: launch, JSON-RPC, mapping to the model, dialect quirks of omp and opencode | `backend-model`, `session-port` |
| `capability-gating` | UI shows only what the active backend's capabilities support; graceful degradation | `session-port` |
| `app-tools-mcp` | App-hosted MCP server for `gentle_ui`, `gentle-browser`, `gentle-screen`; injected per session | `session-port` |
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

## Tech stack

Rust 2024, GPUI + gpui-kit, `serde_json`, `async-channel`, `smol`. New dependency candidate: `agent-client-protocol` (decision in the `acp-adapter` spec; adding a dependency needs a Code Owner review per `docs/security.md`). Hand-rolled MCP server (loopback HTTP) or an MCP crate: decided in `app-tools-mcp`.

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
crates/acp/                       # NEW (name TBD in acp-adapter spec): ACP client, no GPUI
crates/app/src/features/session/  # SessionView talks to a `Harness`
crates/app/src/features/tools_mcp/# NEW: MCP server hosting app tools
docs/specs/                       # this file and one spec per module
```

Dependency rules (extend `architecture.md`): `core` still depends on nothing project-internal; the ACP crate, like `pi-rpc`, must not know GPUI or tabs; `app` depends on both adapters, never the reverse.

## The contract (`backend-model`)

The contract is the shape below, not a final API; the module spec fixes names and fields.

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
| `Extension` | opaque JSON, adapter-tagged | Gentle widgets and events | none |

`ToolKind` is a closed set (read, edit, execute, search, think, other) taken from ACP; the Pi adapter derives it from the tool name. The tool **name** is optional: opencode does not send it.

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
| `desktop_extensions` | bool (profiles, subscription usage, review mode, config stores) | yes | no | no |

Invariants:
1. The model is pure and lives in `gentle-core`; no IO, no clock, no GPUI.
2. A capability that is absent hides the feature. It is never shown as an empty or broken panel.
3. The adapter, not the UI, resolves dialect quirks (for example omp's `cancelled` answer to a prompt that a steer superseded must not surface as a user cancel).
4. Gentle-only data crosses the seam only as `Extension` and is interpreted by Gentle-only code gated on `desktop_extensions`.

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
- Introduce the `Harness` seam (start, send command, receive events, shutdown, capabilities) as a trait or an enum (open question 2). It also owns the app-to-harness `Command` and the `Ask` request types, which need the call sites in `rpc.rs` and `submit.rs` in view.
- `SessionView` state (`Backend`, `Models`, `Usage`, `TurnActivity`, `TodoIsland`, `ExtensionUi`) is fed from `Event`, not from JSON paths.
- Saved tabs gain `backend` (kind and launch spec). Absent means Pi, so existing `workspaces.json` loads unchanged.

### `pi-adapter`
- Wraps `PiProcess` and `desktop_rpc`; maps Pi/Gentle messages to `Event`/`Command`; advertises the capability row above.
- Exit gate: no user-visible difference (golden transcripts, existing tests, manual smoke of a real session).

### `acp-adapter`
- Launch: command + args per harness (`omp acp`, `opencode acp`, any custom command). Env and cwd as `pi_rpc::command` does today; same process-tree kill rules.
- Initialize with `protocolVersion: 1`; advertise `plan`, `session.notices`, `session.compaction`, boolean config options, elicitation `form`. Do **not** advertise `terminal` or `fs.writeTextFile`. `fs.readTextFile` is decided in the spec (it would let agents see unsaved editor buffers).
- Auth: reuse local credentials when the agent offers it; terminal-login agents open a terminal tab with the command.
- Dialect handling observed in the spike: omp steer-as-replace, opencode steer-as-merge, one `agent_thought_chunk` per token from opencode (batch before render), `tool_call` with empty `rawInput` filled by a later update (opencode), no tool `name` (opencode), `todowrite` shim, unsupported `session/delete` and no client title method (hide rename and delete).
- Tests: recorded frames per harness as fixtures plus a mock ACP agent in-process.

### `capability-gating`
- Inventory every feature that reads Pi-only data (Agents panel, Jobs chip, profiles, usage windows, review mode, session rename and delete, queue chip, ODD phase, device and browser detection by tool name) and bind each to a capability.
- Result: on an ACP backend the title bar, settings and palette show only supported entries; no dead buttons.

### `app-tools-mcp`
- The app hosts a loopback HTTP MCP server and passes it in `mcpServers` (`type: "http"`) on `session/new`. Both omp and opencode connected, listed tools and called them with structured arguments.
- Security (required): bind to `127.0.0.1` on a random port, require a per-run bearer token via `headers`, validate `Origin`, no secrets in tool results, per-tab scoping.
- Time limit: opencode aborts MCP calls at 60 s (`-32001`). Tools must return within a few seconds. A panel that waits for the user returns "shown" immediately; the user's edits come back as a **follow-up user message**, as `/gentle-ui:event` does today. The follow-up format for non-Pi backends is an open question.
- Correlation: an MCP call carries its own `progressToken`, not the ACP `toolCallId`. Panels get their own id in arguments and results; the chat card is matched by title plus input. omp presents MCP tools to the client as a fake `bash` command, so the card must not rely on parsing it.
- The Pi extension path (`gentle-ui.ts`) stays until MCP reaches parity on Pi.

### `backend-selection`
- Per tab and per workspace default; detection of `omp`, `opencode` and custom commands on the login PATH (`pi_rpc` already probes it for Gentle Shell).
- First-run setup must no longer require Node, `gentle-pi` or Engram when the chosen backend does not need them.
- New strings in `crates/core/locales/en.json` and `es.json`.

## Testing strategy

- Pure model and mappers: unit tests in `gentle-core` and the adapters with recorded frames; cases: steer replace and merge, cancel racing a turn end, tool update before start, missing tool name, replay of a loaded session, unknown update kinds (ignored, never fatal).
- Parity: golden `Transcript` equality for Pi fixtures before and after `session-port`.
- Capability gating: state tests per capability set (Pi, omp, opencode, empty).
- MCP: server unit tests plus a smoke test with a real harness; failure case at 60 s timeout.
- No tests that restate the implementation (repo rule). Real-agent runs are manual smoke, documented in `docs/development.md`.

## Boundaries

- Always: behavior-preserving steps for the Pi path; fixtures before refactor; `fmt`, `clippy`, `test`, `check-locales` before each commit; every new string in en and es; child processes through `pi_rpc::command`.
- Ask first: new dependencies (ACP SDK, an MCP crate); changes to `workspaces.json` schema; any change to `.github/`, `packaging/`, `Cargo.*`; advertising ACP `terminal` or `fs.write*`.
- Never: break the Pi path to simplify the seam; show a Gentle-only feature against a backend that lacks it; put Gentle-specific logic in the ACP adapter; send secrets or tokens through model-visible content; test against someone's real app (use the isolated data dir).

## Success criteria

1. After `pi-adapter`: all existing tests pass, golden transcripts match, and a manual session shows no visible difference; CI green on macOS, Windows and Linux.
2. With `omp acp` and `opencode acp`, a tab can: start, stream text and thinking, show tool cards with diffs, cancel in under one second, switch model and mode, answer a permission request, show context and cost, list and resume a saved session.
3. With either harness, no screen shows an empty or broken panel; the capability inventory in `capability-gating` is complete and tested.
4. `gentle_ui` renders a native panel from the app-hosted MCP server on both harnesses; the edit round-trips as a follow-up message without any call lasting over a few seconds.
5. A saved workspace from before the change opens unchanged.

## Risks

| Risk | Mitigation |
| --- | --- |
| The seam leaks Pi shapes and ACP agents look second-class | Model derived from the union of both (table above); review it before `session-port` starts |
| Large `session` feature (about 49k lines) makes `session-port` slow and risky | Strangler order: events first, commands second, state third; golden tests at each step |
| Harness dialects drift (omp already had steering bugs, see its issues #1050, #10707) | Quirks isolated in the adapter, one fixture set per harness, version recorded in the fixture |
| Upstream keeps changing the files this touches | `fork-governance` sync policy; land `backend-model` and `session-port` early and small |
| MCP loopback server exposes the app to other local processes | Token, loopback, Origin check, per-tab scope; security review by a Code Owner |

## Open questions

1. Binary and crate names, rebranding scope and upstream sync policy (the name, Rack Studio, is fixed in ADR-0005).
2. Trait object versus an enum `Harness { Pi, Acp }`. The repo rule favors the simplest thing; two variants may not need a trait.
3. Official ACP SDK versus hand-rolled JSON-RPC (runtime fit with `smol`, dependency review).
4. Advertise `fs.readTextFile` so agents see unsaved editor buffers? It changes what agents read.
5. Follow-up message format for panel edits on non-Pi backends.
6. Which harnesses are officially supported (tested with fixtures) versus best effort through the registry.
7. Should the todo island fall back to `todowrite` parsing for opencode, or stay hidden?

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
