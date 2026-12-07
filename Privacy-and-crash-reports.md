# Privacy and crash reports

There's no Mumcord account, no ads, no tracking and no analytics. This page explains what the app sends and when. The legal text is the [privacy policy for Mumcord Mobile](https://mumcord.app/en/privacy#mobile); if the two ever differ, the policy counts.

## Who the app talks to

| To | When | What |
|---|---|---|
| **The Mumble servers you choose** | While you're connected | Your name and certificate fingerprint, your voice while you talk, your messages, images and GIFs, your comment and picture, and your camera only after you tap "Start sharing". Whoever runs a server decides what it stores |
| **Other Mumcord users, directly** | Only if you allow direct connections | Streams and cameras. A direct connection shows your IP address to the other person, so the app asks first |
| **The public Mumble server list** | Only when you open **Browse public servers** | The list is loaded, and the rows you can see are pinged. Those servers see your IP address |
| **GitHub** | At most once a day, while the app is open | One question: is there a newer version? Switch it off under Settings → Updates |
| **crash.mumcord.app** | Only when you tap "Send report" | The crash report you've seen first, see below |

All connections are encrypted. TLS is always on, and unknown or changed server certificates are shown to you, never accepted silently.

## On the phone

- Your identities, server passwords and channel passwords are kept in the phone's secure storage (Android: encrypted with a key in the secure hardware; iOS: the Keychain) and left out of backups.
- Logs contain no chat, names or audio.
- Chat history stays on the phone. **Settings → Chat → Delete chat history older than** removes old messages automatically; the server is not affected.
- Notifications can show the sender only: **Settings → Notifications → Show sender only**.

## Direct connections

Streams and cameras can go directly between two devices. Direct connections are faster, but the other person can see your IP address. The first time one would be used, the app asks **Allow direct connections?**. Your answer is saved as **Settings → Privacy & Connections → Allow direct connections to other Mumcord users**, where you can change it. If you say no, streams come through the server's relay where there is one.

## Crash reports

Crash reports are opt-in.

1. When Mumcord closes unexpectedly, it saves a short report on the phone. The next start says "Mumcord closed unexpectedly." and offers **Report…**.
2. The report shows exactly what will be sent: time, version, phone details, what went wrong and the last log lines. You can add a comment.
3. It's sent only if you tap **Send report**. Nothing leaves the phone otherwise.

A report contains no names, addresses, chat content or audio, and no identifier of you or your phone; the app's own folders show as `<private>`. It's sent over an encrypted connection to the Mumcord team at crash.mumcord.app and kept for 90 days.

Saved reports are listed under **More → About Mumcord → Crash reports**, where you can report or delete them. The app keeps the last 10.

## Permissions

| Permission | What for |
|---|---|
| Microphone | Your voice. Listening works without it |
| Camera | Sharing your camera, scanning the desktop's QR codes, and on iOS photos you take for the chat |
| Notifications | Private messages and mentions; on Android also the running voice session |
| Local network | Mumble servers in your home or office network |

The app doesn't ask for your location or your contacts. When you pick a picture in the system's picker, it gets only that picture. A profile picture is encoded again on the phone before it's sent, so no location or other photo data goes with it.
