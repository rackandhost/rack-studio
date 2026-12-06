# Implementation plan: harness-agnostic Rack Studio (V1 and V2)

Specs: [`docs/specs/agent-backend.md`](../docs/specs/agent-backend.md) (initiative), [`docs/specs/backend-model.md`](../docs/specs/backend-model.md) (approved module spec), [`docs/adr/0005-fork-rack-studio.md`](../docs/adr/0005-fork-rack-studio.md).
Task list: [`tasks/todo.md`](todo.md).

## Overview

Put a harness-neutral seam between the UI and the agent protocols, keep the Pi/Gentle path byte-identical, then add an ACP client so omp, opencode and any ACP v1 agent run in the same workspace. V1 is everything except `app-tools-mcp`; V2 is `app-tools-mcp`.

Only `backend-model` has an approved module spec. The plan is **detailed for `backend-model` and coarse for the rest**: each later phase starts with a task that writes that module's spec, and its tasks are re-sliced after the spec is approved.

## Facts the plan relies on (read from the code)

- Callers of `Transcript::apply(&Value)` and `load_messages(&[Value])` outside `transcript.rs`: `session/events.rs:79`; `session/rpc.rs:928` and `:943`; a test in `session/view.rs:4378`; and eight in `session/view_tests.rs` (`load_messages` at 1112 and 6363; `apply` at 3887, 4118, 4129, 6400, 6402, 6409). All must move before the old API is deleted.
- `Item::Tool` is built or matched in twelve files (`ThreadItem::Tool` in `agents.rs`, `state/desktop/output.rs` and `core/activity.rs` is another type). `app` matches on `name` (for example `view.rs:1394`), so a type change of `name` cannot be split by crate: it goes through an accessor first.
- `Transcript::apply` ignores `bash_execution_update`, `queue_update`, `session_info_changed` and `thinking_level_changed`; a live `!cmd` goes through `start_shell` (before the `bash` request, `submit.rs`), `shell_output` (`events.rs`) and `finish_shell` (the request's answer).
- The Desktop capability gates read `supports` and `emits` (about 39 sites); `gentle-core` cannot see `pi_rpc::desktop_rpc::Capabilities`, so `Capabilities::pi` takes a `core` `DesktopOffer`.
- `PiProcess::spawn` has one production call, `session/lifecycle.rs:461`. `view_tests.rs` (line 5711) already spawns a fake backend.
- The Desktop sidecar surface is large (`self.desktop.` 53 times in `rpc.rs`, 28 in `events.rs`, 21 in `agents.rs`, plus `state/desktop/*`); `state.rs` is 8,251 lines, `rpc.rs` 1,635. It travels on the same stdin and stdout as its `PiProcess`, so it lives inside `Harness::Pi`.
- `pi_rpc` is imported by 18 session files, 14 settings, 8 setup, 6 profiles, 5 usage, 5 sessions: setup and onboarding are Pi-coupled.
- Window-level screens reach the active tab through `Workspace::active_session` (35 uses in `workspace/*`).
- Persistence: `SavedTab { layout: PaneTree<SavedPane>, … }` holds panes; `SavedPane.session` is `Option<PathBuf>` (a Pi `.jsonl`). The new field is `SavedPane.harness: Option<SavedHarness>`; an ACP `sessionId` lives inside it.
- `gentle_core::backend` means where agents run. Path translation is `Backend::path` (host to backend) and `Backend::host_path` (backend to host); `distro_path` only handles WSL shares.
- `deny.toml` and `security.yml` run `cargo deny check advisories bans sources` on every PR.
- ACP `tool_call_update.content` replaces the whole array, so the model uses `Option<Vec<ToolContent>>`.
- `GENTLE_SHELL_BIN` is resolved first by `launch.rs`, so a wrapper script can capture real streams without touching `pi-rpc`.

## Dependency graph

```mermaid
flowchart TD
    F[Phase 0: governance and visible branding] -.parallel.-> BM
    BM[Phase 1: backend-model] --> SP[Phase 2: session-port and Pi parity]
    SP --> AC[Phase 3: acp-adapter]
    SP --> CG[Phase 4: capability-gating]
    AC --> BS[Phase 5: backend-selection]
    CG --> BS
    SP --> MCP[Phase 6, V2: app-tools-mcp]
```

Phase 0 runs in parallel with the start of Phase 1, in separate commits (ADR 0003 and 0005). Phases 3 and 4 run in parallel after Phase 2.

## Phases and gates

| Phase | Module | Spec status | Gate |
| --- | --- | --- | --- |
| 0 | `fork-governance` | ADR-0005, decisions open | Owner decides fork type, binary name, data migration |
| 1 | `backend-model` | approved | Checkpoints A, B, C |
| 2 | `session-port`, `pi-adapter` | outline only: spec first (SP0) | Pi parity: goldens, full suite, manual smoke |
| 3 | `acp-adapter` | outline only: micro-spike, then spec (AC0) | Mock agent in CI; omp and opencode smoke |
| 4 | `capability-gating` | outline only: spec first (CG0) | No dead button for any capability set |
| 5 | `backend-selection` | outline only: spec first (BS0) | One workspace with a Pi, an omp and an opencode tab |
| 6 (V2) | `app-tools-mcp` | outline only | Reaches a remote backend |

## Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| No real Gentle Shell with a provider to record Pi streams | Medium | Checkpoint A does not wait for it: goldens start from the 18 existing `transcript.rs` tests, the fake backend in `view_tests.rs` and hand-written complete streams; real recordings are added when available |
| Synthetic goldens protect only what they cover | Medium | Review each old `apply` arm against the mapper; add real recordings later |
| `session-port` is large and tangled with the sidecar | High | Own spec first; commands, then events, then state; each slice keeps the suite green |
| `Item::Tool.name` change breaks compilation if split by crate | High | Accessor first, readers second, type flip last; every commit compiles |
| Deleting `apply` / `load_messages` before all callers move | High | Caller list above is part of B8 and B10 acceptance |
| Late tasks are coarse and may be mis-sized | Medium | Re-slice after each module spec |
| New dependency fails `cargo deny` | Medium | AC1 acceptance includes `cargo deny check advisories bans sources` |
| Restoring an ACP pane runs a saved command | Medium | `SavedHarness` stores a harness id, resolved at restore time |
| Local verification is Linux only | Medium | CI covers macOS and Windows |

## Decisions and inputs needed from the owner

1. Soft or hard fork, binary name, upstream policy and data migration (F1). Recommendation: soft fork during V1, `[[bin]] name = "rack-studio"`. Blocks F2 and F3.
2. Rack Studio brand assets from Rack&Host (blocks F2).
3. Whether a real Gentle Shell with a signed-in provider is available to record one session through the `GENTLE_SHELL_BIN` wrapper. Optional: Checkpoint A does not depend on it.
4. The list of officially supported harnesses for CI fixtures. Proposed: `gentle-shell`, `omp`, `opencode`; any other ACP agent is best effort through a custom command.
5. Approval of each later module spec before its tasks are sliced.
