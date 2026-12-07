# FAQ and troubleshooting

## General

**Do I need a special server?**
No. Mumcord Mobile works with any standard Mumble server (murmur / mumble-server), and nothing changes on the server. If the server is very old, the app says "This server runs a version of Mumble that is too old for Mumcord."

**Do I need the desktop app?**
No. It helps if you want to bring your identity and server list along, see [Identities and "Scan from desktop app"](Identities-and-Scan-from-desktop-app). Without it, create a new identity on the phone or import a `.p12` file.

**Can people on the official Mumble client hear me and read my messages?**
Yes. You're all on the same server in the same channels. Some extras only work between Mumcord users: for example, when you delete a message, people on the original Mumble client keep it.

**Is there a version for 32-bit or x86 Android devices?**
No. The APK is for 64-bit ARM phones and tablets with Android 12 and newer.

**When is it on Google Play and the App Store?**
Both are coming. Until then, Android has the signed APK on GitHub and iPhone and iPad have TestFlight, see [Getting started](Getting-started).

## Voice

**The others can't hear me.**
- Check the voice bar: are you muted, or muted by the server?
- If it says "Microphone not allowed", tap it and allow the microphone, or allow "Microphone" for Mumcord in the system settings.
- In push-to-talk you have to hold **Hold to talk**.

**Push-to-talk doesn't send when the screen is locked.**
That's on purpose: push-to-talk only works while the app is open. With the screen locked, use voice activity or "Always on". See [Talk modes and voice](Talk-modes-and-voice).

**The sound comes out of the wrong speaker.**
Open the voice view and tap the audio output to switch. A headset that's connected is used automatically. The default for later is under Settings → Voice → Default audio output.

**My EarPods' button ends the session on the iPhone.**
iOS only tells the app "end the call" for that press, not which button it came from, so it leaves the session, like the red End button does. AirPods and car mute keys mute instead. On Android, a headset button always toggles mute.

**I was disconnected after half an hour.**
"Disconnect when alone for 30 minutes" is on (Settings → Battery). The notification a minute before has **Stay connected**.

**"Session ended" when I open the app.**
The system closed Mumcord while you were connected, for example when it needed memory. Tap **Reconnect**.

## Connecting

**"Trust this server?"**
Normal the first time you connect to a server. Compare the fingerprint if you know it, then trust it. See [Connecting to a server](Connecting-to-a-server).

**"Server identity changed"**
The server presents a different certificate than the one you trusted before. Ask the server's operator whether they changed it before you trust the new one.

**"The server could not be reached."**
Check the address, the port (usually 64738) and your internet connection. For a server in your home or office network, the app needs the local network permission (on the iPhone: Settings → Mumcord → Local Network).

**"This name is already in use on the server."**
Someone else has that name, or you're still connected from another device. Choose another name in the server's settings (Edit → User name).

## Chat and notifications

**I don't get notifications.**
Notifications only arrive while you're connected to a server; there is no push server. Also check that notifications for Mumcord are allowed in the system settings, and that Private messages and Mentions are on under Settings → Notifications.

**Images don't load on mobile data.**
"Load images and GIFs" under Settings → Mobile data decides that.

**My comment lost its formatting.**
The phone edits your profile comment as plain text. A comment set on the desktop with bold text, links or a picture loses them when you save it on the phone. Edit formatted comments on the desktop.

**"Can't save: your comment is too long for this server."**
The counter counts the characters you type, but the server counts the comment as Mumble sends it, where some characters take more room. Shorten it a little.

## Streams and camera

**A stream says "Tap to watch".**
You're on mobile data, where streams don't start by themselves. Tap it, or turn on "Start streams automatically" under Settings → Mobile data.

**A stream can't be reached.**
On a server without a relay, streams need a direct connection. Check Settings → Privacy & Connections → "Allow direct connections to other Mumcord users". Behind some mobile networks and routers a direct connection isn't possible.

**Picture-in-picture on the iPhone?**
Not yet. On iOS, a stream plays in the app (full screen or the small window above chat and channels). Android has picture-in-picture.

## Identities

**The scan doesn't finish.**
Hold the phone still and keep the codes on screen until all are read. The codes are valid for 2 minutes: if it says they're too old, or the code was wrong three times, start "Send to your phone" again on the desktop. If it says the clocks differ too much, set the computer and the phone to the right time.

**I deleted the app. Is my identity gone?**
Yes, unless you exported a backup or still have it on the desktop. Identities are left out of phone backups on purpose. Export one under More → Identities → (your identity) → Export a backup.

## Language

**How do I change the language?**
Android 13 and newer: Settings → Language in the app. Android 12 follows the phone's language. iPhone and iPad: the system's Settings → Mumcord → Language.

**Some texts are in English.**
The translations come from the desktop app. Texts that only the phone app has are in English or German for now.

## Updates

**How do I update?**
Android: when the app says "Version X is available.", tap **Download** and install the APK over the old one; your servers and settings stay. Android refuses to install an older version over a newer one. iPhone and iPad: TestFlight updates the app.

## Reporting a problem

Open an [issue](https://github.com/Mumcord/mumcord-mobile/issues) with your phone, the system version and the app version (More → About Mumcord). If the app closed unexpectedly, send the crash report from More → About Mumcord → Crash reports; it shows you everything first, see [Privacy and crash reports](Privacy-and-crash-reports).
