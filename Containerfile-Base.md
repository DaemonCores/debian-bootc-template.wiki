# Containerfile.base

You normally never edit this file. It exists so that `apt install <your-package>` works in every Containerfile of the repository without any plumbing.

The pipeline builds it once per build job as `localhost/debian-bootc-base` and passes the result as `BASE_IMAGE`. It is never pushed.

| Build argument | Source | Use |
|---|---|---|
| `PRODUCT_NAME` | repository name, dashes to spaces | Brands the UEFI boot entry; empty keeps the debian-bootc value. |
| `BOOTC_APT_URL` | `https://<owner>.github.io/<repo>`, derived by CI | Base URL of the APT repository the pipeline publishes. |
| `BOOTC_GPG_SHA256` | SHA-256 of the public signing key, derived from the `APT_GPG_KEY` secret | The downloaded key is verified against it before use. |

When both repository arguments are set, the file downloads `gpg.key`, verifies its checksum, and writes `/etc/apt/sources.list.d/<repo>.sources` with the image architecture and the Debian codename of the base. When they are empty (first run, before a key exists) the repository is simply not configured. No URL, key hash or repository name is written in the repository.
