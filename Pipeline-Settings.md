# workflows/env.yml

The recipe of the **build environment**: the image your `.deb` packages are built in. The `build-env` reusable workflow assembles it with buildah (no Containerfile), pushes it to `ghcr.io/<owner>/<repo>-buildenv`, and rebuilds it monthly. Package jobs run inside it, so they start without installing a toolchain.

| Key | Meaning |
|---|---|
| `base` | Image to start from. |
| `env` | Environment variables baked into the image. |
| `phases` | Ordered list; each entry is `apt: [packages]` or `run: |script`. |

Order matters: the base image has no `ca-certificates`, so the clone/SSL dependencies come first, third-party APT repositories after them, then the packaging toolchain. Downloaded binaries (`yq`, `gh`) are verified by SHA-256 per architecture, so the image builds the same on amd64 and arm64 runners.

The template ships the minimal toolchain for the `custom` and `repacked` package classes. A package that compiles something needs its `-dev` packages added to phase 3. Rebuild the environment after editing the file: run the pipeline with the `rebuild_env` box ticked.
