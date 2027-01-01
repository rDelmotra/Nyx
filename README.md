<div align="center">

<h1>Nyx</h1>

<h3><strong>Linux drives, on Android Smartphones</strong></h3><br>
<p>Open Btrfs and ext4 drives directly from your phone.<br>
Unlock LUKS2 volumes and browse files without root.</p>

<p><a href="https://github.com/rDelmotra/Nyx/releases/latest">Download the latest release</a> ·
<a href="#how-to-use">How to use</a> ·
<a href="#faq">FAQ</a> ·
<a href="#build-from-source">Build from source</a></p>

<img alt="Android 10+" src="https://img.shields.io/badge/Android-10%2B-3DDC84?style=flat-square&logo=android&logoColor=white&labelColor=111318">
<img alt="ARM64" src="https://img.shields.io/badge/ARM64-v8a-0969da?style=flat-square&labelColor=111318">
<img alt="Offline" src="https://img.shields.io/badge/Offline-by%20design-6e7781?style=flat-square&labelColor=111318">
<img alt="License" src="https://img.shields.io/badge/License-MIT%20OR%20Apache--2.0-6e7781?style=flat-square&labelColor=111318">

</div>

| Import | Export | Unlock | Fingerprint | New folder | Revoke fingerprint |
| :---: | :---: | :---: | :---: | :---: | :---: |
| <img src="./readmeAssets/import-write.gif" alt="Import files to the drive" width="210"> | <img src="./readmeAssets/export-save.gif" alt="Export files to Android" width="210"> | <img src="./readmeAssets/unlock-passphrase.gif" alt="Unlock with a passphrase" width="210"> | <img src="./readmeAssets/unlock-fingerprint.gif" alt="Unlock with a fingerprint" width="210"> | <img src="./readmeAssets/create-folder.gif" alt="Create a folder" width="210"> | <img src="./readmeAssets/remove-fingerprint.gif" alt="Remove a fingerprint" width="210"> |

## Why Nyx

Stock Android can struggle with external drives formatted for Linux. Nyx connects directly to USB drives and handles the volume and filesystem in the app, so you do not need root, custom kernels, or a modified bootloader.

Nyx supports:

- Btrfs and ext4
- LUKS2 passphrase unlock
- Fingerprint unlock
- Reading, writing, browsing, and media playback
- Direct transfers between a drive and Android

It is also fully offline. Nyx has no network permission and does not send your files or passphrase anywhere.

> [!WARNING]
> Writing directly to storage carries risk. Use a reliable cable and adapter, keep the device connected, and back up important data before making changes.

## Download

### [Download Nyx](https://github.com/rDelmotra/Nyx/releases/latest)

Download `app-release.apk`, open it on your Android device, and allow installation from that app or browser.

Nyx requires Android 10 or newer and an `arm64-v8a` device.

> [!NOTE]
> **What's new in v0.5.2:** Nyx can read and write ext4 and Btrfs, including `@` and `@home` subvolumes. It adds hardware-backed fingerprint and face unlock, and plays media without extracting files to your phone. The release also improves single-file exports and support for USB bridges with limited cache-sync support.

<details>
<summary>Install with ADB</summary>

```bash
adb install -r app-release.apk
```

</details>

<details>
<summary>Verify the v0.5.2 APK</summary>

```text
40f956747575cda5f6b235ba8e6c600cebd48ee4b7215f52d729d88dbc696412  app-release.apk
```

</details>

## How to use

1. Connect a compatible USB drive to your Android device.
2. Open Nyx and grant USB access.
3. Select the drive. Unlock it with your passphrase or fingerprint if it is encrypted.
4. Browse files, play media, create folders, or transfer files.

For a plain, unencrypted Btrfs or ext4 volume, Nyx can open it without an unlock step.

## Features

- **Btrfs and ext4 read/write** for supported drives and subvolumes.
- **LUKS2 unlock** with passphrases or hardware-backed fingerprint authentication.
- **Media playback** for video and audio on supported volumes.
- **Direct transfers** between a drive and Android storage.
- **Offline and private** with no network permission or telemetry.
- **Encrypted passphrase storage** using Android Keystore.
- **Memory protection** that clears cryptographic material after use.
- **Safety checks** that stop operations when transfers or filesystem state become unsafe.

See [the architecture](doc/architecture.md) for implementation details and benchmarks.

## Compatibility

| Volume | Read | Write |
| :--- | :---: | :---: |
| Plain ext4 | Supported | Supported |
| Plain Btrfs | Supported | Supported |
| Btrfs subvolumes such as `@` and `@home` | Supported | Supported |
| LUKS2 with Argon2id or PBKDF2 | Supported | Supported |
| Btrfs multi-device volumes | Refused | Refused |

FAT32 and exFAT devices are generally handled by Android itself.

## FAQ

### Do I need to root my phone?

No. Nyx uses Android USB Host APIs and runs entirely in userspace.

### Can Android open the drive without Nyx?

Usually no for Btrfs, ext4, or LUKS2 volumes. Android may offer to format the drive instead.

### Can I write to subvolumes?

Yes. Nyx supports write operations on subvolumes such as `@` and `@home`.

### Can I play media from an encrypted drive?

Yes. Nyx can play supported video and audio directly from a decrypted volume.

### Is my passphrase or data sent over the network?

No. Nyx requests no internet permission and does not use network services.

### How fast are transfers?

Speed depends on the phone, cable, drive controller, and USB connection. Recent hardware testing has reached roughly 200 MiB/s for exports and 75–90 MiB/s for imports on a USB-C NVMe setup. Commodity USB flash drives maybe slower.

## Build from source

### Requirements

- Rust 1.80 or newer
- Android NDK r25c or newer
- Android SDK build tools 34 or newer
- JDK 17 or newer

Install the Android Rust target:

```bash
rustup target add aarch64-linux-android
```

### Native library

For a read-only build:

```bash
./tools/build-android-libs.sh
```

For a write-enabled test build:

```bash
./tools/build-android-libs.sh --write
```

### Android app

```bash
cd android

# Debug APK
./gradlew assembleDebug

# Release APK
./gradlew assembleRelease -PallowWriteInRelease=true
```

Debug builds are written to `android/app/build/outputs/apk/debug/app-debug.apk`.

Release builds are written to `android/app/build/outputs/apk/release/app-release.apk`.

Testing instructions and hardware notes are in [doc/testing.md](doc/testing.md).

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Bug reports should include the phone model, Android version, drive or enclosure details, and any relevant logs.

Report suspected security issues privately through [SECURITY.md](SECURITY.md).

## License

Nyx is dual licensed under [MIT](LICENSE-MIT) and [Apache 2.0](LICENSE-APACHE), at your option.
