# workflows/bootc-debs-builder/packages.yml

One entry per package **class**. The `variants` mechanism expands one build script across every package of the class, so adding a package is a few lines, not a new job.

```yaml
packages:
  - name: custom
    variant-env: PKG
    variant-source: "{variant}"
    env:
      HELPERS_VER: 6
    build: |
      deb_custom "${PKG}" "${PKG_VER}" "${PKG}"
    deb-glob: "{variant}_*"
    variants:
      example-package:
        env:
          PKG: example-package
          PKG_VER: 1.0.0
```

| Key | Meaning |
|---|---|
| `name` | Class name. |
| `variant-env` | Environment variable that receives the variant name in the build script. |
| `variant-source` | Source directory of a variant, next to the file; `{variant}` is replaced. |
| `env` | Variables for every variant; per-variant `env` overrides them. |
| `build` | Script run in the build environment. The `deb_*` helpers come from DaemonCores-CI and need no import. |
| `deb-glob` | Which produced files are the output of the variant. |
| `HELPERS_VER` | Hashed per entry: bump it when the DaemonCores-CI deb helpers change, since that repository is outside the content hash. |

Classes available in the shared helpers: `custom` (package a directory tree you wrote), `repacked` (take a Debian package, patch it, republish under a `+suffix` version), `overlay-tree` (lay a tree of files over an upstream package). The [DaemonCores-VE](https://github.com/DaemonCores/DaemonCores-VE) repository has large examples, including source builds and kernels.

## A package directory

`workflows/bootc-debs-builder/example-package/` mirrors the final layout of the package: `usr/share/example-package/README` is installed at that path, and `DEBIAN/control` is the metadata. `{{ VER }}` and `{{ DEPS }}` in `control` are filled in by the builder. Only changed packages are rebuilt: each is content-hashed.

The result is signed and published as an APT repository on GitHub Pages; [Containerfile-Base](Containerfile-Base) makes it available to your images.
