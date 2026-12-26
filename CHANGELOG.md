# Changelog

All notable changes to Aria Icons are documented here and in the in-app changelog (`apps/web/src/lib/changelog.ts`).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2026-12-26] — Round-3b open icon families (gap research refresh)

Vendored **119** open SVG icon families from the December 2026 gap-research refresh (**437,878** icons after the pack quality/dedupe pass). Catalog estimate: about **1,833,155** icons across **1,448** sets (previous baseline 1,395,277 / 1,329).

Of the packed icons, **598** are from copyleft families and **437,280** are from permissive licences. Licence, copyleft, and CC-BY attribution fields are stored on each set in `icon-sets.ts`, with per-family notes under `apps/web/icons/licenses/r3b/`. Icons ship as packed JSON under `apps/web/icons/vendored/`. Oversized packs use Git LFS.

Research manifest total was **603,203** verified-unique icons across 323 families (icons + aggregators; clipart excluded). This import covers the **125 strict icon families** not already on `main` after PR #16; aggregators/clipart stay skipped.

### Added (highlights)

| Family | Source | License | Icons |
|--------|--------|---------|------:|
| Kashi UI icons | [npm @kashi-ui/icons](https://www.npmjs.com/package/@kashi-ui/icons) | MIT | 56,683 |
| UIX Icons | [mdrakibshekh/uix-icons](https://github.com/mdrakibshekh/uix-icons) | MIT | 23,201 |
| Taddicons | [taddicons/icons](https://github.com/taddicons/icons) | MIT | 31,794 |
| Oddy Ink | [npm @oddy-ink/static](https://www.npmjs.com/package/@oddy-ink/static) | MIT | 30,848 |
| Xerobi | [npm @xerobi/icons-core](https://www.npmjs.com/package/@xerobi/icons-core) | MIT | 30,376 |
| Icon Monks | [npm @icon-monks/core](https://www.npmjs.com/package/@icon-monks/core) | MIT | 30,173 |
| … | 113 more families | see set metadata | … |

Full per-family licence metadata is in `apps/web/src/lib/icon-sets.ts` (GAP_R3B block), `apps/web/icons/licenses/r3b/`, and `apps/web/scripts/data/aria-r3b/import-report.json`.

### Skipped

| Family / bucket | Source | License | Reason |
|-----------------|--------|---------|--------|
| Clipart (Clker / Openclipart) | Hugging Face | CC0 | Clipart — excluded by import policy |
| SVG Repo / SVGFind / Wikimedia aggregators | HF / Commons | per-split | Same aggregator policy as PR #16 |
| @houstonicons/react | [npm](https://www.npmjs.com/package/@houstonicons/react) | commercial | Paid/non-redistributable (already skipped in PR #16) |
| 181 families already on main | various | — | Shipped via earlier gap imports / PR #16 |
| glyphora-icon | [npm](https://www.npmjs.com/package/glyphora-icon) | MIT | No usable SVG files (path JSON only) |
| sensingclues/icons | GitHub | GPL-3.0* | LICENSE file declares NC / non-redistributable terms |
| taselo/taselo-icons | GitHub | GPL-2.0* | LICENSE file declares NC / non-redistributable terms |
| os2357/blatt-und-nadel, robgrame/community-icons, alshareedah22/omacolorbar | GitHub | various | Upstream repos unreachable (404) |

### Changed

- Added `bun run fetch:r3b` (`apps/web/scripts/fetch-r3b-families.ts`) — manifest-driven importer for the round-3b gap refresh.
- Research artefacts under `apps/web/scripts/data/aria-r3b/` (manifest, snapshot, progress log, import report).

## [2026-10-11] — Round-3 open icon families (gap research)

Vendored **170** open SVG icon families from the October 2026 gap research round 3 (**93,708** icons after the pack quality/dedupe pass). Catalog estimate: about **1,395,277** icons across **1,329** sets (previous baseline 1,301,569 / 1,159).

Of the packed icons, **5,400** are from copyleft families (GPL/LGPL/CC-BY-SA/MPL) and **88,308** are from permissive licences. Licence, copyleft, and CC-BY attribution fields are stored on each set in `icon-sets.ts`, with per-family notes under `apps/web/icons/licenses/r3/`. Icons ship as packed JSON under `apps/web/icons/vendored/`. Oversized packs use Git LFS.

Research claimed ~292k verified-unique icons including aggregator buckets and Houston Icons; this import covers the **strict icon families** only (see skips).

### Added (highlights)

| Family | Source | License | Icons |
|--------|--------|---------|------:|
| krz-icons | [npm krz-icons](https://www.npmjs.com/package/krz-icons) | MIT | 20,130 |
| stria-icons | [npm stria-icons](https://www.npmjs.com/package/stria-icons) | MIT | 12,572 |
| appica-icons | [appica-dev/appica-icons](https://github.com/appica-dev/appica-icons) | MIT | 5,006 |
| iconkit | [npm @ferran_suils/iconkit](https://www.npmjs.com/package/@ferran_suils/iconkit) | MIT | 4,580 |
| Splunk icon library | [lyderhansen/splunk-icon-library](https://github.com/lyderhansen/splunk-icon-library) | Apache-2.0 | 3,847 |
| zenicons | [mic-360/zenicons](https://github.com/mic-360/zenicons) | MIT | 3,023 |
| … | 164 more families | see set metadata | … |

Full per-family licence metadata is in `apps/web/src/lib/icon-sets.ts` (GAP_R3 block), `apps/web/icons/licenses/r3/`, and `apps/web/scripts/data/aria-r3/import-report.json`.

### Skipped

| Family / bucket | Source | License | Reason |
|-----------------|--------|---------|--------|
| Clker.com / Openclipart | Hugging Face datasets | CC0 | Clipart — excluded by import policy |
| @houstonicons/react | [npm](https://www.npmjs.com/package/@houstonicons/react) | commercial (LICENSE.md) | Paid/non-redistributable despite CC0 in package.json |
| Exact set-id duplicates | various | — | Already shipped on main (e.g. visa-nova-icons-svg, next-core-brick-icons) |
| SVG Repo / SVGFind licence splits | Hugging Face | per-split | Residual path lists not in upload; full splits would reintroduce geometry duplicates |
| Wikimedia Commons aggregators | Commons / HF | per-file | HF dataset 401; mixed licences; SVG road signs not trivially separable |
| emelfm2-svg-icons / gnome-icon-theme-gartoon | Debian | — | No `.deb` download link resolved |
| madebyretcy/azul | GitHub | MIT | No usable SVGs after fetch/filter |
| rhds-icons / soikat27-currently / moka-icon-theme | npm/git | — | Pack quality pass left 0 usable icons |

### Changed

- Added `bun run fetch:r3` (`apps/web/scripts/fetch-r3-families.ts`) — manifest-driven importer for gap research round 3.
- Licence-file scan at import time rejects proprietary/NC terms even when `package.json` claims a permissive SPDX id.

## [2026-10-08] — ~300k open icon families (gap research rounds 1 + 2)

Vendored **597** open SVG icon families from the October 2026 gap research (**274,321** icons after the pack quality/dedupe pass). Catalog estimate: about **1,301,569** icons across **1,159** sets (previous baseline 1,027,248 / 562).

Of the packed icons, **135,099** are from copyleft families (GPL/LGPL/CC-BY-SA/MPL/EPL) and **139,222** are from permissive licences. Licence, copyleft, and CC-BY attribution fields are stored on each set in `icon-sets.ts`. Icons ship as packed JSON under `apps/web/icons/vendored/` (same approach as prior large imports), not as loose SVGs.

Research target was 300,147 new unique icons across 621 families; 24 families were skipped (unreachable, empty, or non-extractable sources — nothing substituted).

### Added (highlights)

| Family | Source | License | Icons |
|--------|--------|---------|------:|
| PhyloPic silhouettes | [phylopic.org](https://www.phylopic.org/) | CC0 / PDM / CC-BY | 11,067 |
| Lazycons Pro | [xprateek/lazycons_pro](https://github.com/xprateek/lazycons_pro) | Apache-2.0 | 5,936 |
| luceviasicons | [luceviasicons/luceviasicons](https://github.com/luceviasicons/luceviasicons) | MIT | 4,802 |
| Besgnulinux Circle | [opendesktop 2158340](https://www.opendesktop.org/p/2158340) | GPL-3.0 | 4,622 |
| Alfa-Bank UI primitives | [npm ui-primitives](https://www.npmjs.com/package/ui-primitives) | MIT (package.json) | 4,287 |
| Cisco Momentum Design | [momentum-design/momentum-design](https://github.com/momentum-design/momentum-design) | MIT | 3,223 |
| … | 591 more families | see set metadata | … |

Full per-family licence metadata is in `apps/web/src/lib/icon-sets.ts` (GAP_300K block) and `apps/web/scripts/data/aria-300k/import-report.json`.

### Skipped

| Family | Source | License | Reason |
|--------|--------|---------|--------|
| AdLib Icons full theme | [opendesktop 2319998](https://www.opendesktop.org/p/2319998) | GPL-3.0 | Archive corrupt or not a valid zip/tar |
| AIGA/US DOT symbol signs | [Commons](https://commons.wikimedia.org/wiki/Category:AIGA_symbol_signs) | PD / CC0 / CC-BY | Wikimedia originals unreachable |
| Arc Elementary Icons | [opendesktop 1084955](https://www.opendesktop.org/p/1084955) | GPL-3.0 | Pling download unreachable |
| Arc Flat Elementary Icons | [opendesktop 1089818](https://www.opendesktop.org/p/1089818) | GPL-3.0 | Pling download unreachable |
| Ardis circle and square | [opendesktop 1011967](https://www.opendesktop.org/p/1011967) | GPL-2.0 | No usable SVGs after fetch/filter |
| bold-colors | [opendesktop 1532872](https://www.opendesktop.org/p/1532872) | GPL-3.0 | Archive corrupt or not a valid zip/tar |
| Bonandry's GNOME Icons for LibreOffice | [opendesktop 1011937](https://www.opendesktop.org/p/1011937) | GPL-3.0 | Pling download unreachable |
| cscs-icons-svg | [npm](https://www.npmjs.com/package/cscs-icons-svg) | MIT | Archive extract failed |
| Flexicons | [opendesktop 1508659](https://www.opendesktop.org/p/1508659) | GPL-3.0 | Archive corrupt or not a valid zip/tar |
| Game/Forum icons (OpenGameArt) | [OGA](https://opengameart.org/content/gameforum-icons) | CC0 | No usable SVGs after fetch/filter |
| GitLab illustrations | [gitlabhq/gitlab-svgs](https://github.com/gitlabhq/gitlab-svgs) | MIT | Git clone failed |
| Glitch Food & Drink Items (SVG) | [OGA](https://opengameart.org/content/glitch-food-drink-items-svg) | CC0 | No usable SVGs after fetch/filter |
| Graphis (npm font package) | [npm graphis](https://www.npmjs.com/package/graphis) | MIT | Path list is font tables only (repo Graphis was imported separately) |
| GruvAdwat icon theme | [opendesktop 2366662](https://www.opendesktop.org/p/2366662) | GPL-3.0 | Pling download unreachable |
| Inkscape UI icons | [inkscape/inkscape](https://github.com/inkscape/inkscape) | GPL-2.0-or-later | No usable SVGs after fetch/filter |
| Lila-Ubuntu | [opendesktop 1012315](https://www.opendesktop.org/p/1012315) | GPL-2.0 | No usable SVGs after fetch/filter |
| Luminary Icon Set | [opendesktop 1269689](https://www.opendesktop.org/p/1269689) | GPL-3.0 | Archive extract failed |
| MyMint Elementary | [opendesktop 1012040](https://www.opendesktop.org/p/1012040) | GPL-3.0 | Pling download unreachable |
| NIH BioArt Source | [bioart.niaid.nih.gov](https://bioart.niaid.nih.gov/) | Public Domain | Per-id authenticated API; not automated |
| Papirus Colors | [opendesktop 1012110](https://www.opendesktop.org/p/1012110) | CC-BY-SA-4.0 | Archive corrupt or not a valid zip/tar |
| scarce | [opendesktop 1506885](https://www.opendesktop.org/p/1506885) | GPL-3.0 | Archive corrupt or not a valid zip/tar |
| TurkinOS icon Theme | [opendesktop 1369690](https://www.opendesktop.org/p/1369690) | GPL-3.0 | Pling download unreachable |
| Yr weather symbols | [nrkno/yr-weather-symbols](https://github.com/nrkno/yr-weather-symbols) | CC-BY-4.0 | No usable SVGs after fetch/filter |
| ZevenOS icons | [opendesktop 1442196](https://www.opendesktop.org/p/1442196) | GPL-2.0-or-later | Archive corrupt or not a valid zip/tar |

### Changed

- Added `bun run fetch:300k` (`apps/web/scripts/fetch-300k-families.ts`) — manifest-driven importer for the gap research batch.
- Extended `IconSetConfig` with optional `license`, `copyleft`, and `attribution`.
- `pack:icons --only` accepts comma-separated set ids for incremental packing.
- Registered Cisco Momentum Design (`momentum-icons`) and Clarity (`clarity-icon-theme`) which were listed in `fetch:p0` but never registered.

## [2026-10-08] — Ten more open icon families

Vendored 10 open icon families from the October 2026 gap report (~27,099 icons after the quality/dedupe pass). Catalog estimate: about **1,027,248** icons across **562** sets (previous baseline 1,000,149 / 552).

### Added

| Family | Source | License | Icons | Notes |
|--------|--------|---------|------:|-------|
| With Icons | [withevergrow/withicons](https://github.com/withevergrow/withicons) (`@withicons/static`) | MIT | 9,999 | 500 icons × 20 styles |
| MX Icons | [ig-imanish/mx-icons](https://github.com/ig-imanish/mx-icons) | MIT | 10,832 | 6 styles; foreign duplicates dropped |
| Reicon Glass | [dqev/reicon-glass](https://github.com/dqev/reicon-glass) | MIT (README; no LICENSE file) | 2,665 | Path glyphs from `icon-data.json` |
| Obra Icons | [Obra-Studio/obra-icons-mr](https://github.com/Obra-Studio/obra-icons-mr) | MIT | 1,047 | |
| Meya Icons | [nazmijavier/meya-icons](https://github.com/nazmijavier/meya-icons) | MIT | 858 | Outline + Duotone |
| Finicon | [npm finicon](https://www.npmjs.com/package/finicon) | MIT (README) | 512 | Extracted from package font |
| Singularity Icons | [singularityos-lab/singularity-themes](https://github.com/singularityos-lab/singularity-themes) | GPL-3.0 | 474 | Desktop theme; same GPL class as Papirus etc. |
| Animated Icons (Koven Labs) | [kovenlabs/animated-icons](https://github.com/kovenlabs/animated-icons) | MIT | 335 | Static path extracts |
| Its Hover | [itshover/itshover](https://github.com/itshover/itshover) | Apache-2.0 | 211 | Static extracts; Tabler-overlap dupes dropped |
| Iconimate | [smammar100/Iconimate](https://github.com/smammar100/Iconimate) | MIT | 166 | Static extracts (Phosphor-grid geometry) |

### Skipped

| Family | Source | License | Reason |
|--------|--------|---------|--------|
| 3dicons | [realvjy/3dicons](https://github.com/realvjy/3dicons) | CC0-1.0 | No usable static SVGs — 3D raster/Blender renders (previously removed for blurred artwork) |
| Morphicons | [guillermolg00/morphicons](https://github.com/guillermolg00/morphicons) | MIT | Morphing library, not an icon pack; already an Aria npm dependency |

### Changed

- Added `bun run fetch:gap` (`apps/web/scripts/fetch-oss-gap-families.ts`) for this import batch.
- Pack hash indexing skips Git LFS pointer files so packing works on shallow checkouts.
