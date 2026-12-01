# VectorXR Fork — Status
Updated: 2026-12-01

## Daily driver & branches
- Stock daily driver: `DienerTech/vectorxr` `v0.20.2` (`3f1e174` on untouched `master` mirror).
- Fork default branch: `fork-main` (`master` + `fork-layer-build.yml` + workflow docs).

## Active candidate (headset queue: 1 build)
- Branch `experiment/vectorxr-vram-capture-20261122` (`8564aa92`): Build `#3` (`VectorXR Fork Layer Build & Tests #3`, run `45253132467`).
- Evidence (`CI WARP` + `local RTX 5070 bench` + review APPROVE): 31/31 CPU tests + 8/17 WARP tests pass; VRAM saved `-167 MiB (-21.8%)` at 4060x3228 and `-196 MiB (-21.9%)` at 4448x3536; 0.000% pixel diff on bit-exact replay vs Build `#1`. Cleared for headset test.

## Active PRs
- None open yet (open 1 Draft PR targeting `fork-main` for any new feature branch).

## Next
1. Activate Build `#3` (`8564aa92`) via `Install-Layer.ps1` (without touching stock `v0.20.2`) and run STALKER 2 / PSVR2 headset test.
2. Check VectorXR logs against VRAM (`~598 MB`), `ring=5`, `standDowns=0`, and `captureDoneMs <= stock`; tag daily driver or roll back.
3. Capture a 5-frame STALKER 2 sequence (`Capture-FrameGen.ps1`) to unlock Sprints 2–3 offline diffs.
