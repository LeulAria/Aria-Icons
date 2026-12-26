# Aria gap round 3b — import batch (2026-12-26)

Source research (attached to the import agent):

- `aria-gap-round3-manifest.json` — 323 candidate families; icon total **603,203**
  (`icons/*` + `icons-aggregator/*`; clipart excluded from that total).
- `aria-pr-r3-manifest-snapshot.json` — 198 families from the prior round-3 PR window.
- `aria-gap-round3-progress.md` — nightly research log / licence exclusions.

## This import

- **125** strict `kind=icons` families in the research manifest that were not already
  shipped on `main` after PR #16 / earlier gap imports.
- Research `verified_unique` sum for those 125: **313,553**.
- Pre-import skips: clipart (Clker / Openclipart), all `icons-aggregator` buckets
  (SVG Repo / SVGFind / Wikimedia — same policy as PR #16),
  `@houstonicons/react` (commercial LICENSE), and 181 families already on main.

## Import result (`bun run fetch:r3b -- --pack`)

| Status | Families | Notes |
|--------|----------:|-------|
| ok (packed) | **119** | **437,878** icons after pack quality/dedupe |
| empty | 1 | `glyphora-icon` — no SVG files in the npm tarball |
| skipped (NC LICENSE) | 2 | `sensingclues/icons`, `taselo/taselo-icons` |
| skipped (unreachable) | 3 | GitHub 404: `blatt-und-nadel`, `community-icons`, `omacolorbar` |

Packed licence split: permissive **437,280** / copyleft **598**.

Importer: `apps/web/scripts/fetch-r3b-families.ts`  
Registers under `// GAP_R3B_START` … `// GAP_R3B_END` in `src/lib/icon-sets.ts`.  
Licence notes: `apps/web/icons/licenses/r3b/`.

Catalog estimate after this batch: about **1,833,155** icons across **1,448** sets
(previous baseline 1,395,277 / 1,329).
