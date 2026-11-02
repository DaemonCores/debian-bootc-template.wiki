# workflows/tests.yml

The tests run on a **real boot** of the built image: `bootc install` to a virtual disk, QEMU/KVM, commands executed over SSH, before the image is pushed. A failing test blocks the push.

| Key | Meaning |
|---|---|
| `boot_timeout` | Seconds to wait for the VM to answer SSH after install. |
| `reboot_timeout` | Seconds to wait for SSH again after a reboot. |
| `tests[].name` | Label in the CI log. |
| `tests[].run` | Command run on the VM; passes on exit 0. |
| `tests[].expect` | Optional: passes when this string is in the output instead. |
| `tests[].diag` | **Required.** Run over SSH when the test fails, to capture the runtime state behind the failure. |

`diag` is not optional: the harness and `make check` both refuse a manifest where a test lacks one, so a failure can never be undiagnosable. Write the diag to show the state that explains the failure (unit status, journal tail, files), not to repeat the test.

On architectures without KVM the boot runs under emulation; the harness scales systemd start timeouts for it automatically, you configure nothing.

The template ships three base tests (booted through bootc, root on composefs/overlay, no failed systemd units) and two examples that prove the example package and the overlay file are present.
