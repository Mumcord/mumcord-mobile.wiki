# Talk modes and voice

<p>
  <img src="https://raw.githubusercontent.com/Mumcord/mumcord-mobile/main/docs/images/screenshots/android-voice-view-ptt-dark.png" alt="Voice view with the big hold-to-talk button (dark theme, Android)" width="30%" />
  <img src="https://raw.githubusercontent.com/Mumcord/mumcord-mobile/main/docs/images/screenshots/android-voice-view-activity-dark.png" alt="Voice view with voice activity and the microphone level (dark theme, Android)" width="30%" />
  <img src="https://raw.githubusercontent.com/Mumcord/mumcord-mobile/main/docs/images/screenshots/android-talk-mode-choice-dark.png" alt="How do you want to talk? at the first start (dark theme, Android)" width="30%" />
</p>

## Three talk modes

Pick one at the first start, then switch any time in the voice view's talk mode switch or under **Settings → Talk mode**.

| Mode | How it works |
|---|---|
| **Voice activity** | Your mic opens when you speak. Hands-free, with noise suppression on |
| **Push-to-talk** | One big button, **Hold to talk**. Only sends while you hold it, and so only while the app is open |
| **Always on** | Everything your microphone picks up is sent until you mute yourself, also in the background and with the screen locked |

Muting or deafening yourself stops sending at once, in every mode.

## Voice bar and voice view

While you're in a channel, the voice bar sits on every tab with **Mute**, **Deafen** and **Leave**. Tap it for the full voice view: everyone in the channel, the talk mode, the microphone level and the audio output.

**Noise suppression** works like on the desktop and is on by default; switch it under **Settings → Voice**.

## People, whisper and shout

Tap a person to open their sheet:

- **Volume for you** and **Mute for me** change only what you hear; nobody else is affected.
- **Whisper to …** then hold the button: only that person hears you.
- From a channel's menu, **Shout to channel**: hold to talk to everyone in that channel.

## Audio output and headsets

With a headset connected the sound goes there by itself, wired or Bluetooth. Without one, the first connection asks **Loudspeaker or earpiece?**, and you can switch any time from the voice view. The default for later is under **Settings → Voice → Default audio output**. (An iPad has no earpiece, so it doesn't ask.)

The headset button:

- **Android:** one press toggles mute, with a short sound, also with the screen locked. A car kit's hang-up button mutes too; it doesn't leave the channel.
- **iPhone:** a mute request (the stem of AirPods, a car's mute key, mute on the call screen) toggles mute with a short sound. An end request (the red End button, and the single press of wired EarPods) leaves the session, because iOS doesn't tell the app where the request came from.

## In your pocket

Voice keeps running when the app is in the background or the screen is locked. The phone treats the session like a call: on Android a notification with Mute, Deafen and Hang up, on the iPhone the system's call indicator and call screen. Mumcord sessions don't show up in your recent calls.

- **A real phone call** mutes and deafens you until it's over, then your earlier state comes back. You stay in the channel.
- **Wi-Fi to mobile data and back:** the app reconnects by itself into the same channel, with the same mute state.
- **If the system closes the app** while you're connected, the next start says so and offers **Reconnect**.

## Mobile data and battery

Under **Settings → Mobile data**:

- **Start streams automatically**: off by default. On mobile data a stream then says "Tap to watch" and loads nothing before the tap.
- **Load images and GIFs** in the chat on mobile data.
- **Reduced voice quality**: limits your voice to 24 kbit/s on mobile data.

Under **Settings → Battery**, **Disconnect when alone for 30 minutes** does what it says. A notification comes a minute before, with **Stay connected**.
