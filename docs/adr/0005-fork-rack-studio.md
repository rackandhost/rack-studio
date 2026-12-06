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

Open and decided in this ADR's follow-up, before the first renamed release:

1. **Binary and crate names.** Proposed: binary `rack-studio`, crates `rack-studio-*`. A bare `rack` is avoided because of the Ruby ecosystem. A short alias is optional.
2. **Rebranding scope.** The Gentleman Programming brand assets (`docs/assets/brand/`, `packaging/icons/`, the pixel rose, README images and video) are replaced. Text that presents Gentle Shell as the product is rewritten; mentions of Gentle Shell as a supported backend stay.
3. **Identifiers.** App id, desktop entry, installer names, data directory and the `GENTLE_SHELL_GPUI_*` environment variables. Whether to migrate existing user data from the old locations or start clean.
4. **Upstream.** Name of the `upstream` remote, rebase or merge policy, and which directories stay untouched to keep merges cheap.
5. **Attribution.** The MIT license and copyright notices stay, and `CREDITS.md` keeps the upstream credits.

## Consequences

- The name does not clash with Mando and fits Rack&Host's brand.
- Renaming identifiers is a breaking change for anyone who ran the upstream app; the fork starts a new line, so no compatibility shim is added unless decision 3 says otherwise.
- The rebranding should land as its own commits, separate from the `backend-model` and `session-port` work (ADR 0003: no mixing mechanical renames with behavior changes).
- Trademark and domain checks remain with the owner before a public release.
