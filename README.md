# llamacpp-ov-dev-releases

On-demand OpenVINO-only release packages of [ravi9/llama.cpp](https://github.com/ravi9/llama.cpp) (`dev_backend_openvino`), built on GitHub-hosted runners.

**Download:** [Latest Release](https://github.com/ravi9/llamacpp-ov-dev-releases/releases/latest) | [All Releases](https://github.com/ravi9/llamacpp-ov-dev-releases/releases)

## Make a release

- Actions → **Release (OpenVINO)** → **Run workflow**, or:
  ```sh
  gh workflow run release.yml -R ravi9/llamacpp-ov-dev-releases -f ref=dev_backend_openvino
  ```
- The release appears on the [Releases page](https://github.com/ravi9/llamacpp-ov-dev-releases/releases), marked as the latest release and tagged `<ref>-b<build>-<sha>`, with:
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

- Every release run first regenerates the workflow from the latest commit of the ref it builds (`dev_backend_openvino` by default). If that changes the workflow, the run commits it to `main`, starts a new release run, and builds nothing itself. The new run builds and publishes.
- Building another ref commits that ref's workflow; the next `dev_backend_openvino` run syncs it back.
- The commit needs the `WORKFLOW_SYNC_TOKEN` secret, because `github.token` cannot change workflow files. Use a fine-grained token for this repository only, with Contents and Workflows read and write. Without it, a run whose workflow is out of date fails with the diff.
  ```sh
  gh secret set WORKFLOW_SYNC_TOKEN -R ravi9/llamacpp-ov-dev-releases
  ```
- To update by hand (needs Python 3 + PyYAML):
  ```sh
  python3 sync/generate.py            # from dev_backend_openvino; --ref <branch> or --src <llama.cpp checkout> for others
  git commit -am "Sync release workflow with dev_backend_openvino" && git push
  ```
- If the generator stops with an error (a job was renamed, or a kept job needs a new job), update `KEEP_JOBS` / `MATRIX_FILTER` in `sync/generate.py`.
- The `publish` job in `sync/overlay.yml` is maintained by hand: when the fork's `release-publish.yml` changes its "Merge artifacts" step, port the change.

## Key Links

| Resource | Link |
|---|---|
| 📄 Upstream llama.cpp OpenVINO backend docs | [docs/backend/OPENVINO.md](https://github.com/ggml-org/llama.cpp/blob/master/docs/backend/OPENVINO.md) |
| 🔀 Development Branch | [ravi9/llama.cpp — dev_backend_openvino](https://github.com/ravi9/llama.cpp/tree/dev_backend_openvino) |
| 📘 LlamaCPP OpenVINO Backend — Developer Guide | [ravi9/llamacpp-ov-dev-guide](https://github.com/ravi9/llamacpp-ov-dev-guide/tree/main) |
| 🤝 Contributing Guide | [contributing-llamacpp-ov.md](https://github.com/ravi9/llamacpp-ov-dev-guide/blob/main/contributing-llamacpp-ov.md) |
| 🔧 Enable New Ops Guide | [enable-llamacpp-ov-new-ops.md](https://github.com/ravi9/llamacpp-ov-dev-guide/blob/main/enable-llamacpp-ov-new-ops.md) |
| 🐛 Development Team Issues | [ravi9/llama.cpp Issues](https://github.com/ravi9/llama.cpp/issues) |
| 📋 Project Issue Tracker | [ravi9 — Project #4](https://github.com/users/ravi9/projects/4/views/3) |
| 📊 Llama.cpp OV CI dashboard repo | [ravi9/llamacpp-ov-ci-dashboard](https://github.com/ravi9/llamacpp-ov-ci-dashboard) |
| 📈 Llama.cpp releases download metrics | [ravi9.github.io/llamacpp-metrics](https://ravi9.github.io/llamacpp-metrics/) |
| 📚 OpenVINO docs | [docs.openvino.ai](https://docs.openvino.ai/) |
