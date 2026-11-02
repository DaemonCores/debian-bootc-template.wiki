# Handoff — current state

## Where the project stands (2026-11-02)

- Template folder prepared, not yet published as a repository: the owner validates the structure first.
- Ships a minimal `custom` package (`example-package`), an overlay example, base boot tests, thin workflow callers, quality gates (`make check`) and the GitHub community-health files.
- The product APT repository is implicit: `Containerfile.base` consumes the CI build arguments `BOOTC_APT_URL` and `BOOTC_GPG_SHA256`.
- Single secret `PIPELINE_PAT` (fine-grained: Secrets and Actions read/write).

## Not yet verified

- Template never run through the real pipeline (needs the repository to exist).
- hadolint not run locally (not installed); yamllint and the shared tests-manifest and build-context checks pass.
