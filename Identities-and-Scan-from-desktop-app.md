# Identities and "Scan from desktop app"

Your identity is a certificate. Servers recognise you by it: your registered name, your friends and your permissions on a server all belong to that certificate. There is no Mumcord account; the identity is made on and kept on your device.

On Android, identities are encrypted with a key in the phone's secure hardware. On iPhone and iPad they're kept in the Keychain. Either way they're left out of backups and never synced to another device, so keep a backup of an identity you care about (see **Export a backup** below).

Manage them under **More → Identities**. The first start offers the same three ways in.

<p>
  <img src="https://raw.githubusercontent.com/Mumcord/mumcord-mobile/main/docs/images/screenshots/android-identities-list-dark.png" alt="Identities with the default identity and the three ways to add one (dark theme, Android)" width="30%" />
  <img src="https://raw.githubusercontent.com/Mumcord/mumcord-mobile/main/docs/images/screenshots/android-identities-scan-dark.png" alt="Scanning the desktop's QR codes, code 3 of 7 (dark theme, Android)" width="30%" />
  <img src="https://raw.githubusercontent.com/Mumcord/mumcord-mobile/main/docs/images/screenshots/android-identities-scan-preview-dark.png" alt="What arrives before the import: one identity and four servers (dark theme, Android)" width="30%" />
</p>

## Scan from desktop app

The easiest way, if you already use Mumcord on a computer. Bring your identity over and your name, friends and permissions stay as they are. On the desktop you need Mumcord 0.10.0 or newer.

1. **Start on the desktop.** In Mumcord, open Settings → Account & Identity and click **Send to your phone…**. Pick the identities to send and whether your server list comes along.
2. **QR codes and a code.** Mumcord shows a loop of QR codes along with an 8-digit code that's valid for 2 minutes. Nothing goes over the network, and saved passwords and channel tokens are never included.
3. **Scan on the phone.** Tap **Scan from desktop app** and point the camera at the codes. The app counts them ("Code 3 of 7"); then you type in the 8-digit code. It shows you what's arriving and only imports it once you tap **Import**.

It's a one-time import, not a sync. Things already on the phone are skipped. The first time, the app explains why it needs the camera before the system asks.

If something goes wrong, the app says what to do:

| Message | What to do |
|---|---|
| "Wrong code. 2 tries left." | Check the code on the desktop and type it again |
| "The code was wrong three times." | Start **Send to your phone** again on the desktop and scan the new codes |
| "The codes are older than two minutes." | The same: start again on the desktop |
| "The clocks of your computer and your phone differ too much." | Set both to the right time and scan again |
| "This QR code is not from the desktop app's “Send to your phone”." | Point the camera at the codes of Send to your phone, nothing else |
| "This transfer needs a newer version of Mumcord on this phone." | Update the app |

## Import a .p12 file

Pick the file from your phone (a backup from the phone, or an identity exported from the desktop or the Mumble client) and enter its password; leave it empty if the file has none. The app tells you whether the password was wrong or the file holds no identity.

## Create a new identity

Mumcord creates a new certificate on the phone with the name you choose. Servers see you as a new person.

## Default identity, backups and deleting

- **Set as default:** new servers use your default identity.
- **Export a backup:** saves the identity as a `.p12` file protected with a password you choose now, through the share sheet. You need that password to import it again.
- **Delete:** asks you to type the identity's label first and offers **Back up first**. Without a backup you lose the names and permissions registered with this identity on servers. Mumcord needs at least one identity, so the last one can't be deleted.
