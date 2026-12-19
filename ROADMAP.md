# wavepro-version — Roadmap

**Last updated**: 2026-12-20 (CI checks the format of version.csv)

_Draft by Claude from this repository. Not yet reviewed by the owner._

This public repository holds the version pointer for WavePro. The one line in `version.csv` names the minimum app
version, now `3.3.0`. Release commits update it, so no new features are planned for the pointer.

## Where this stands today

| | |
|---|---|
| **Owner** | Rohan |
| **Status** | active |
| **Last release** | None: this repository has no tag and no GitHub release |
| **Files** | `version.csv`, `renovate.json`, `README.md` |
| **Points at** | `min_version,3.3.0` (commit `59eeafb`, 2026-12-02) |
| **Next milestone** | **The next update of `version.csv` for a WavePro release** |

## Done

- **2026-12-02** — minimum version set to 3.3.0 (commit `59eeafb`)
- **2026-12-13** — Renovate (dependency update bot) settings added (PR #1)
- **2026-12-20** — CI checks the format of `version.csv` on every pull request and push

## Now

- Nothing is open in this repository.

## Next

1. No step beyond that is planned for the pointer

## Later

- Nothing is planned.

## Open questions for the owner

1. Is every release meant to raise the minimum version, or should some upgrades be optional?
2. If a release is withdrawn, should the minimum version here be lowered by hand?
