# VectorXR Fork — Working Rules

Clean fork of `DienerTech/vectorxr` (based on `v0.20.2`) focused on Frame Generation GPU/OFA cost, VRAM footprint, and stereo smoothness when paired with UEVR DuoView (PSVR2 / STALKER 2 / RTX 5070).

## Workflow rules (all coding agents)
- First read `STATUS.md` and say `STATUS read: <its Updated date>`.
- One feature = one Draft PR = one builder. Keep working on this feature's existing Draft PR; if you cannot push to its branch, say so instead of opening a new PR.
- `Save` = commit, push, and update the PR description (`Done` / `Next` / `How to test`).
- Update `STATUS.md` (max 20 lines: repo-wide state + active PR links only) as the last step before merging or when active PRs change.
- Ask before merging, force-pushing, deleting branches/files, or changing CI/secrets. Keep paid GitHub Actions spend at $0 and trigger Windows builds only on PRs/manual dispatch.
- The owner is not a programmer and tests on a Windows VR PC using GitHub Actions zips: end every task with exact test steps in plain English.

## Fork engineering rules
- **Branching:** Keep `master` untouched as a clean mirror of `upstream/master`. Default fork branch is `fork-main`; do feature work on `experiment/vectorxr-<topic>-<YYYYMMDD>` branches.
- **Builds & signing:** Build unsigned Release layer zips via GitHub Actions (`fork-layer-build.yml`). Never invoke upstream DienerTech Azure signing scripts or `-Sign`.
- **Evidence & gates:** State evidence level (`compiled` / `CI WARP` / `local RTX bench` / `headset` / `hypothesis`) and full build ID (`<workflow> #<run_number> (<commit 8>)` + run ID). Pre-register absolute + relative GO/NO-GO gates before experiments; No-Go is a valid outcome.
- **Safe rollback:** Never overwrite stock `C:\Program Files\VectorXR\vectorxr-layer\XR_APILAYER_DIENERTECH_VECTORXR.dll`. Register test builds in their own folder via `scripts/Install-Layer.ps1 -ManifestPath ...` with clean rollback to stock `v0.20.2`.
- **Repo hygiene:** Keep R&D working notes out of tracked `docs/` (use ignored `notes/` locally); never delete branches, tags, or releases without explicit approval.
