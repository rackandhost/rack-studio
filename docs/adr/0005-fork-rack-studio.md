# ADR-0005: Fork the app as Rack Studio

- Status: accepted for the name; the remaining decisions below are open
- Date: 2026-12-06

## Context

This repository is the Gentle Shell desktop app. The fork's goal is to host any coding agent that speaks ACP, not only Gentle Shell (see [`docs/specs/agent-backend.md`](../specs/agent-backend.md)), so the "Gentle" name and brand no longer describe it. The first candidate, Mando, is already published by Rack&Host as another app.

Availability of the name "Rack Studio" was checked on 2026-12-06 with the public registry and search APIs:

| Where | Result |
| --- | --- |
| crates.io `rack-studio`, `rackstudio`, `rack_studio` | not found; search returns 0 crates |
| npm `rack-studio`, `rackstudio`, `rack_studio`, `@rack/studio` | not found |
| GitHub users and organizations `rack-studio`, `rackstudio`, `RackStudio` | not found |
| GitHub repositories | about 36 repositories with `rack-studio` in the name, the most starred having 118 stars (a Reason Studio rack plugin list); the closest are small projects: a 3D rack builder, a rack inventory app, `RackStudio` repositories with 0 or 1 star |

Not checked: domains, trademark registers, other app stores, and Linux or Homebrew package names. "Rack" is widely used in audio software (VCV Rack, Reason Rack) and as a Ruby web interface, so search results will be mixed.

## Decision

The product is named **Rack Studio**.

Decided (technical review, 2026-12-06): **visible branding now, internal identifiers later.**

- **Changes now (Phase 0):** window title, icons, README, About page, user-facing UI text and packaging display names.
- **Waits for decision 4 (data migration):** app id, desktop entry, installer names and the data directory.
- **Frozen until a hard fork:** crate names (`gentle-core`, `pi-rpc`, `gentle-shell-gpui`), the `gentle_core::…` paths and the `GENTLE_SHELL_GPUI_*` environment variables.

Open, to settle before the first renamed release:

1. **Soft fork or hard fork.** A soft fork keeps merging upstream (UI, Git, terminal, canvas fixes). A hard fork stops merging and may then rename crates and variables. Note that the agent-backend work rewrites `session/`, `transcript.rs` and `core/`, so those files will conflict with upstream either way; the choice mainly decides whether the rest of the tree keeps following upstream.
2. **Binary name.** Proposed `rack-studio`, which a `[[bin]] name` entry can set without renaming the package. A bare `rack` is avoided because of the Ruby ecosystem.
3. **Rebranding scope.** The Gentleman Programming brand assets (`docs/assets/brand/`, `packaging/icons/`, the pixel rose, README images and video) are replaced. Text that presents Gentle Shell as the product is rewritten; mentions of Gentle Shell as a supported harness stay.
4. **Data migration.** Decides the second list above (app id, desktop entry, installer names, data directory): whether Rack Studio adopts the existing `gentle-shell-gpui` data directory or starts clean.
5. **Upstream.** `upstream` remote exists; rebase or merge policy, and which directories stay untouched to keep merges cheap.
6. **Attribution.** The MIT license and copyright notices stay, and `CREDITS.md` keeps the upstream credits.

## Consequences

- The name does not clash with Mando and fits Rack&Host's brand.
- Renaming identifiers is a breaking change for anyone who ran the upstream app, and renaming crates and `use gentle_core::…` paths conflicts with every upstream merge. Until the soft or hard fork decision below is made, internal names stay.
- The rebranding should land as its own commits, separate from the `backend-model` and `session-port` work (ADR 0003: no mixing mechanical renames with behavior changes).
- Trademark and domain checks remain with the owner before a public release.
