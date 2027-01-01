# Security Policy

LUKS-Android decrypts LUKS2 volumes and handles passphrases, derived key material, and the contents of encrypted drives. Treat anything that could leak plaintext, bypass authentication, or produce a memory-safety bug in the Rust core as a security issue.

## In scope

- Passphrase or key material leaking to logs, disk, crash dumps, or the diagnostic ring buffer.
- LUKS2 header/keyslot parsing or key-derivation bugs (Argon2id, PBKDF2, AES-256-XTS).
- Memory-safety issues in `core/` or `jni/` (UB, use-after-free, buffer overflows), including in `unsafe` blocks.

## Out of scope

UI bugs, corruption, crashes without a security implication, performance regressions, and feature requests — file these as normal [issues](https://github.com/rDelmotra/Nyx/issues) instead.

## Reporting a vulnerability

Please use GitHub's private vulnerability reporting for this repository (**Security** tab → **Report a vulnerability**) rather than a public issue, so it isn't disclosed before a fix is available:

<https://github.com/rDelmotra/Nyx/security/advisories/new>

Include as much as you can: affected file/commit, reproduction steps, and impact (what an adversary could gains). Hardware-dependent findings should include device model, USB bridge chipset, and drive filesystem where relevant.

## Disclosure

Coordinated disclosure is preferred: please hold off on public disclosure until a fix ships. Credit is given in the release notes unless you'd rather stay anonymous.
