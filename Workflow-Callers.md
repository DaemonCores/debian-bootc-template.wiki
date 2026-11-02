# .github/workflows

Callers are **thin**: they declare triggers and concurrency, nothing else. GitHub evaluates triggers and concurrency in the calling repository, not in the reusable workflow; the whole job graph lives in DaemonCores-CI, so a fix there reaches every repository at once.

| File | Calls | Role |
|---|---|---|
| `pipeline.yml` | `full-pipeline.yml` | Change plan (untouched stages are skipped), optional base rebuild, build environment, packages, image, ISO. Triggers: push to `main`, monthly schedule, manual dispatch with one box per stage. |
| `release.yml` | `release.yml` | Versions from Conventional Commits: an `edge` pre-release for each push to `main` with a fix, feat or breaking change; `stable` only when run by hand. |
| `lint.yml` | `lint.yml` | Runs `make check`, the same entry point as local runs. |
| `dependabot.yml` | | Keeps action pins current. |

`secrets: inherit` passes `PIPELINE_PAT` and the generated secrets (`APT_GPG_KEY`, `SB_SIGNING_KEY`, `SB_SIGNING_CERT`) to the shared pipeline. The job permissions block grants what the shared jobs need (`packages: write` for GHCR, `pages: write` for the APT repository).
