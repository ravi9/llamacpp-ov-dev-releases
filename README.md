# llamacpp-ov-dev-releases

On-demand OpenVINO-only release packages of [ravi9/llama.cpp](https://github.com/ravi9/llama.cpp) (`dev_backend_openvino`), built on GitHub-hosted runners.

## Make a release

- Actions → **Release (OpenVINO)** → **Run workflow**, or:
  ```sh
  gh workflow run release.yml -R ravi9/llamacpp-ov-dev-releases -f ref=dev_backend_openvino
  ```
- The release appears under Releases as a pre-release tagged `<ref>-b<build>-<sha>`, with:
  - `llama-<tag>-bin-ubuntu-openvino-<ov>-x64.tar.gz`
  - `llama-<tag>-bin-win-openvino-<ov>-x64.zip`
- Rebuilding a commit that already has a release fails fast: delete the release (and its tag) first.

## How the workflow is kept in sync

`.github/workflows/release.yml` and `ui-build.yml` are **generated** from the source branch's own workflows. Do not edit them by hand.

| File | What it is |
|---|---|
| `sync/generate.py` | Takes `release.yml` of the source branch, keeps the OpenVINO jobs, points their checkouts at `ravi9/llama.cpp` |
| `sync/overlay.yml` | Hand-written parts: trigger, `check-release` job, `publish` job (from the fork's `release-publish.yml`) |
| `.github/workflows/release.yml` | Generated: overlay + `ubuntu-24-openvino`, `windows-openvino`, `windows-cpu` (x64), `ui-build` |
| `.github/workflows/ui-build.yml` | Generated: the fork's `ui-build.yml`, checking out `ravi9/llama.cpp` |

- Every release run first checks that the committed workflow matches the branch being built. If packaging changed upstream (and reached `dev_backend_openvino`), the run fails with a diff.
- To update (needs Python 3 + PyYAML):
  ```sh
  python3 sync/generate.py            # from dev_backend_openvino; --ref <branch> or --src <llama.cpp checkout> for others
  git commit -am "Sync release workflow with dev_backend_openvino" && git push
  ```
- If the generator stops with an error (a job was renamed, or a kept job needs a new job), update `KEEP_JOBS` / `MATRIX_FILTER` in `sync/generate.py`.
- The `publish` job in `sync/overlay.yml` is maintained by hand: when the fork's `release-publish.yml` changes its "Merge artifacts" step, port the change.
