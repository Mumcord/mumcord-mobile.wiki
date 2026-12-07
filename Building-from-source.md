# Building from source

The full guide is [docs/development.md](https://github.com/Mumcord/mumcord-mobile/blob/main/docs/development.md) in the repository. This page is the short version.

## How it fits together

- **Engine:** the Rust engine of the [Mumcord desktop app](https://github.com/Mumcord/mumcord). This repository pulls it in as a library, pinned to an exact commit or release tag in `engine.lock.toml`. Engine changes land in Mumcord/mumcord first, then the pin moves.
- **Bridge:** the Rust crate `mumcord-mobile-bridge` (UniFFI) gives the engine a small interface for Kotlin and Swift: commands in, state and events out.
- **Android:** Kotlin and Jetpack Compose, minimum Android 12. Android leads: it's built and checked first, and iOS follows the same behaviour.
- **iOS:** Swift and SwiftUI, iOS 17 and newer, with the Xcode project generated from `ios/project.yml` (XcodeGen).

The specification is `specs/05-mobile-app-specification.md` in the desktop repository.

## Android

Linux on x86_64 with KVM, or a Mac with Apple silicon. You need `rustup`, `curl`, `unzip`, `tar`, the build tools for the video codecs (`meson`, `ninja`, `nasm`, `make`, `perl`) and about 12 GB of free disk space. Then:

```sh
git clone https://github.com/Mumcord/mumcord-mobile.git && cd mumcord-mobile
scripts/setup-android.sh
```

The setup script needs no `sudo` and leaves your system alone: it fetches its own JDK 21, the Android SDK, NDK and emulator, and the Rust targets. The daily commands (emulator, building the engine, app logs) are in [docs/development.md](https://github.com/Mumcord/mumcord-mobile/blob/main/docs/development.md#daily-commands).

## iOS

Only on a Mac, with Xcode 26 or newer, `rustup`, and `brew install xcodegen cmake meson ninja`. The build script makes the bridge for device and simulator, the Swift bindings and the Xcode project; see [iOS](https://github.com/Mumcord/mumcord-mobile/blob/main/docs/development.md#ios) in the guide.

## Tests

- Unit and UI tests for Android, iOS and the bridge run in CI.
- End-to-end tests run the real app in an emulator against a local Mumble test server (`e2e/run.sh`). Never test against public servers.
- [docs/device-checklist.md](https://github.com/Mumcord/mumcord-mobile/blob/main/docs/device-checklist.md) lists what only a real phone can show, checked by hand before each release.

## Contributing

- Bug reports and ideas: [issues](https://github.com/Mumcord/mumcord-mobile/issues).
- Translations come from the desktop app; texts only the phone has are in `i18n/mobile/<language>.json`. See "Translations" in the guide.
- Code: Conventional Commits, a [CHANGELOG.md](https://github.com/Mumcord/mumcord-mobile/blob/main/CHANGELOG.md) line for every user-visible change, and an SPDX licence header (`AGPL-3.0-only`) in every new source file.
- Releases: [RELEASING.md](https://github.com/Mumcord/mumcord-mobile/blob/main/RELEASING.md).
