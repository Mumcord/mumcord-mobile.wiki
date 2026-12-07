# Getting started

Mumcord Mobile runs on **Android 12 and newer** (64-bit ARM phones and tablets) and on **iPhone and iPad with iOS 17 and newer**.

| | Where | State |
|---|---|---|
| Android | Signed APK on the [GitHub releases page](https://github.com/Mumcord/mumcord-mobile/releases/latest) | Available from 0.1.0 |
| Android | Google Play | Coming soon |
| iPhone and iPad | TestFlight | Internal testers first; a public link follows once the app is stable |
| iPhone and iPad | App Store | Coming soon |

## Android: install the APK

1. Open the [latest release](https://github.com/Mumcord/mumcord-mobile/releases/latest) and download `mumcord-mobile-<version>-arm64.apk`.
2. Optional, on a computer: download `SHA256SUMS` into the same folder and run `sha256sum --check --ignore-missing SHA256SUMS`. It must say `OK` for the APK.
3. Open the APK on the phone. Android asks whether your browser or file manager may install apps; allow it for this one install.

There is one APK for 64-bit ARM. Phones that only run 32-bit apps, and x86 devices, are not supported.

**Updates.** Once a day at most, while the app is open, it asks GitHub whether a newer version is out. If there is one, the server list says "Version X is available." and **Download** opens the APK in your browser. Installing it over the old one keeps your servers, identities and settings. The app never downloads or installs anything by itself, and you can switch the check off under **Settings → Updates → Check for updates**.

## Android: Google Play

Coming soon. Until then, the APK above is the way to get the app.

## iPhone and iPad: TestFlight

The iOS app goes through Apple's TestFlight. A small internal group tests first; the public TestFlight link follows once the app is stable, and the App Store later.

If you're invited:

1. Install **TestFlight** from the App Store.
2. Open the invitation email (or, later, the public link) on the iPhone or iPad and tap **Accept**, then **Install**.
3. TestFlight keeps the app up to date. When a new version is out, the app also says "Version X is available." and **Open TestFlight** takes you there.

## The first start

1. **Your identity.** Servers recognise you by a certificate. Bring the one you use in the desktop app with **Scan from desktop app**, import a `.p12` file, or create a new one on the phone. See [Identities and "Scan from desktop app"](Identities-and-Scan-from-desktop-app).
2. **How do you want to talk?** Pick voice activity (your mic opens when you speak) or push-to-talk (hold a button to talk). You can change it any time in Settings, where "Always on" is the third choice. See [Talk modes and voice](Talk-modes-and-voice).
3. **Permissions.** Before the system asks, the app explains why it needs the microphone, and on Android the notification for the running voice session. Listening works without the microphone.
4. **Add a server.** Tap **Add server**, or **Browse public servers** to find one. See [Connecting to a server](Connecting-to-a-server).

## Languages

The app has the 37 languages of the desktop app and follows your phone's language. To choose another one:

- **Android 13 and newer:** Settings → Language in the app. Android 12 has no language per app, so the app follows the phone.
- **iPhone and iPad:** the system's Settings → Mumcord → Language. Settings → Language in the app opens it for you.

Texts that only the phone app has are in English or German for now.
