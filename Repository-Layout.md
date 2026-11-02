# Repository layout

| Path | Role | Page |
|---|---|---|
| `Containerfile` | Your image, `FROM` the base. Add `Containerfile.<variant>` for more flavours: every `Containerfile*` becomes one image tag. | [Containerfile](Containerfile) |
| `Containerfile.base` | debian-bootc plus this repository's own APT repository, wired from CI build arguments. Rarely edited. | [Containerfile-Base](Containerfile-Base) |
| `src/overlay/` | Files copied as-is to `/` in the image. | [Containerfile](Containerfile) |
| `workflows/env.yml` | Toolchain image used to build your `.deb` packages. | [Pipeline-Settings](Pipeline-Settings) |
| `workflows/bootc-debs-builder/packages.yml` | Manifest of the packages built by CI. | [Packages-Manifest](Packages-Manifest) |
| `workflows/bootc-debs-builder/<package>/` | One directory per package: `DEBIAN/control` plus files at their final path. | [Packages-Manifest](Packages-Manifest) |
| `workflows/tests.yml` | Boot tests run on the real image before it is pushed. | [Boot-Tests](Boot-Tests) |
| `.github/workflows/` | Thin callers of the shared pipeline. | [Workflow-Callers](Workflow-Callers) |
| `Makefile`, `.yamllint.yml`, `.hadolint.yaml`, `.editorconfig` | Local and CI quality gates. | [Quality-Gates](Quality-Gates) |
