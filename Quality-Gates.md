# Quality gates

`make check` runs three gates; the `Lint` workflow runs the same target.

| Gate | Tool | What it checks |
|---|---|---|
| `check-yaml` | yamllint (`.yamllint.yml`) | All YAML files, 160-column lines (build scripts live inside `packages.yml`). |
| `check-containerfile` | hadolint (`.hadolint.yaml`) | Every `Containerfile*`. The ignored rules are explained in the file: these are OS images built with Podman, not application images. |
| `check-shared` | DaemonCores-CI scripts | The tests manifest (every test has a `diag`, timeouts are positive integers) and the build context. |

`check-shared` clones DaemonCores-CI into the untracked `.ci/` directory on first use; set `CI_REPO` to a local checkout to test uncommitted changes. `.editorconfig` fixes indentation and line endings for editors.
