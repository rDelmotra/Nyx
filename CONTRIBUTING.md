# Contributing

## Reporting bugs

Open an [issue](https://github.com/rDelmotra/Nyx/issues) with as much info as possible, eg:
- Device model, Android version, and the USB bridge/drive chipset if it's hardware-related.
- Kernel version if you're grading output against a Linux oracle (`cryptsetup`, `e2fsck`, `btrfs check`).
- ADB diagnostic output where relevant — see [doc/testing.md](doc/testing.md) for how to pull the forensic ring buffer.

Suspected security issues (leaked key material, memory-safety bugs, etc) go through [SECURITY.md](SECURITY.md) — not a public issue.

## Development setup

See [Build from source](README.md#build-from-source) in the README for toolchain requirements and build commands.

## Testing expectations

This project grades correctness against real Linux kernel tooling, not just its own test suite:

- Run `tools/run-harness.sh --all` before opening a PR. This executes unit, integration, kernel-oracle grading, and Android JVM tests.
- `cargo test --workspace` (with `--features luks_core/dangerous-write-support,luks_jni/dangerous-write-support` for write path) is for local development only. It does not run kernel-oracle grading.
- Tests must fail when the code under test is actually broken. A passing test over an empty collection, a mocked assertion, or a swallowed error (`.ok()`, `let _ =`, `unwrap_or_default()`) proves nothing — don't add one.
- No silent skips. If a fixture or tool is missing, the test should panic or record an explicit skip, not pass quietly.

## Hardware-in-the-loop changes

Changes to the Btrfs/ext4 write path or the USBFS transport are gated on a real device run, not just unit tests — corruption bugs here might be effectively unrecoverable for whichever's drive gets corrupted. If you're testing writes:
- Use a disposable USB stick, never an irreplaceable drive.
- Include the hardware event count, SCSI error count, and post-run `btrfs check`/`e2fsck` result in your PR description.
- Parsing logic, filesystem implementation usually takes numerous runs to test and review; verifying on a disposable usb device at least is crucial.

## Commit messages

Clear, imperative summary line. Explain *why* in the body if it's not obvious from the diff — not a restatement of the diff itself. Reference issue numbers where relevant.
