# Containerfile

The image of your product. It starts `FROM ${BASE_IMAGE}`: the pipeline builds [Containerfile.base](Containerfile-Base) first and passes its result in, so the image already trusts your own APT repository.

What the template does, in order:

1. Sets the image metadata (`PRODUCT_NAME` is injected by CI from the repository name).
2. `COPY ./src/overlay /` ships configuration files and systemd units as they are.
3. `apt install` installs packages: Debian ones, and the ones built by this repository from `packages.yml`.

Extending it:

* Add `Containerfile.<variant>` next to it (a desktop flavour, a minimal flavour). The pipeline discovers every `Containerfile*`; each becomes one image tag, `latest` for `Containerfile` and the suffix for the others.
* A Containerfile starting from another image of the same repository (`FROM ghcr.io/<owner>/<repo>:<tag>`) is built after its parent passes.
* Keep one layer per intent: the pipeline hashes the build context, and an unchanged image is skipped.
* A `LABEL org.daemoncores.arches="amd64"` limits an image to the listed architectures.
