# Connecting to a server

Mumcord Mobile connects to any standard Mumble server (murmur / mumble-server). Nothing has to be installed or changed on the server. Servers see the app as `Mumcord Mobile` with its version.

<p>
  <img src="https://raw.githubusercontent.com/Mumcord/mumcord-mobile/main/docs/images/screenshots/android-server-list-dark.png" alt="Server list with favourites, people online and latency (dark theme, Android)" width="30%" />
  <img src="https://raw.githubusercontent.com/Mumcord/mumcord-mobile/main/docs/images/screenshots/android-server-form-dark.png" alt="The Add server form (dark theme, Android)" width="30%" />
  <img src="https://raw.githubusercontent.com/Mumcord/mumcord-mobile/main/docs/images/screenshots/android-public-servers-list-dark.png" alt="The public server list with search and a country filter (dark theme, Android)" width="30%" />
</p>

## Add a server

Tap **Add server** on the server list and fill in:

| Field | What goes in |
|---|---|
| **Address** | The server's host name or IP address |
| **Port** | 64738 unless the server's owner tells you another one |
| **Name** | Optional. Leave it empty to show the address |
| **User name** | The name others see on this server |
| **Server password** | Optional. It's kept in the secure storage of this phone |

**Save**, then tap the server to connect. The server list shows right away how many people are online and what the latency is. Edit and remove servers with **Edit** at the top of the list.

## Public servers

**Find more → Browse public servers** opens the public Mumble server list, with search by name, address or country and a country filter. The list is loaded only when you open it, and only the rows you can see are pinged, a few at a time. **Add** puts a server on your list, **Connect** connects right away. These servers see your IP address when they're pinged.

## `mumble://` links

A `mumble://` link from a website, a chat or a note opens Mumcord. It shows the server, the channel and the user name from the link and connects only after you agree. A server that isn't on your list yet is added to it.

## "Trust this server?"

The first time you connect, Mumcord has not seen the server before and cannot confirm its identity on its own. It shows the server's certificate fingerprint (SHA-256). If you know the fingerprint, compare it, then **Trust and connect**.

If a server you trusted before presents a different certificate, the app stops and says **Server identity changed**. Someone may be trying to intercept your connection. Only trust the new certificate if the server's operator has confirmed the change. Mumcord never accepts an unknown or changed certificate silently.

<img src="https://raw.githubusercontent.com/Mumcord/mumcord-mobile/main/docs/images/screenshots/android-certificate-unknown-dark.png" alt="Trust this server? with the certificate fingerprint (dark theme, Android)" width="30%" />

## Channels

In the channel tree a tap means join, and whoever's talking gets a ring. A channel with a password asks for it once and keeps it in the phone's secure storage. Tap a person to set their volume just for you, mute them for you, send a private message or whisper to them.

The voice bar sits on every tab with mute, deafen and leave; tap it for the full voice view. **More → Disconnect** leaves the server.

Moderation (move, server mute, kick and ban) shows up in a person's sheet only where the server lets you.

## Themes per server

A server can have its own theme: **Edit** the server and pick one under **Theme**. While you're connected to it, the whole app takes its colours.

## When it doesn't connect

The app says what went wrong in plain words, for example:

- "The server could not be reached. Check the address, the port and your internet connection."
- "The server needs a password, or the password was wrong."
- "This name is already in use on the server. Choose another name."
- "This server runs a version of Mumble that is too old for Mumcord."
- "You are banned from this server."

More in [FAQ and troubleshooting](FAQ-and-troubleshooting).
