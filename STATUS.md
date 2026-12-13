# VectorXR Fork — Status
Updated: 2026-12-13

## Daily driver & branches
- Stock daily driver: `DienerTech/vectorxr` `v0.20.2` (`271ed1c5`, untouched).
- `master` mirror: `upstream/master` (`c3a4fdc`, `v0.21.0` + docs).
- `fork-main`: rebased/merged onto `v0.21.0` (`c3a4fdc`) + `fork-layer-build.yml` + workflow docs.

## Active candidate (headset queue: 0)
- `experiment/vectorxr-vram-capture-20261122` (`8564aa92`, Build `#3` on `v0.20.2`) superseded by `v0.21.0` port.

## Active PRs
- None open yet (opening 1 Draft PR targeting `fork-main` for Workstream 1).

## Next
1. Run stock `v0.21.0` baseline CI build & local RTX 5070 benchmarks.
2. Implement Workstream 1 (deep VRAM floor, fused atlas Luma/Pack, lazy cover, `CaptureBatch`, hardened Dynamic guard).
