# Security

Found a problem? Please email sohaib.ahmad.khan@gmail.com before posting it publicly. Only the latest version gets fixes.

## What the app can reach

| Access | Used for | When |
| --- | --- | --- |
| Calendars | Next meeting and reminders | After you press "Allow calendar access" |
| Camera | Mirror | Only while the mirror is showing; nothing is recorded |
| Automation | Spotify and Music controls | When one of them is running and macOS reports nothing playing |
| Accessibility | Window tiling, volume and brightness keys, pasting snippets | Off until you turn them on |
| Screen Recording | Grab text | Only for the box you drag; the picture is deleted straight after |

## What leaves your Mac

No account, analytics or tracking. The app connects by itself only for:

- **Updates**: a check of this repository's Releases a few times a day. GitHub sees your IP address, as with any download. You can turn it off in Settings → Updates
- **Weather**: the city name you search for and its coordinates, to open-meteo.com
- **Album art**: from Spotify's image servers
- **Sync**, if you turn it on: your own iCloud Drive

A web search, a Join button or an email to the founder opens in your browser or mail app when you click it.

## What is protected

- The vault is encrypted with AES-256-GCM. Its key is locked with your password (PBKDF2-SHA256, 600,000 rounds) and, optionally, a Secure Enclave key that needs your fingerprint.
- Clipboard history is kept in memory only, and skips what password managers mark as private.
- The app runs with the hardened runtime, so other programs can't load code into it.
- It has no third-party code.
- Updates must be signed with a private key kept off GitHub, so someone who breaks into the GitHub account still can't push one to you. Older versions are refused, and nothing is installed until you agree.

## Limits worth knowing

- Tasks, notes and snippets are **not** encrypted, on disk or in the iCloud Drive folder. Put anything private in the vault. Moving a note there removes the readable copy from the sync files, but iCloud, Time Machine or another backup may keep older versions.
- Sync trusts your Apple Account: whoever can write to your iCloud Drive can change synced tasks, notes and snippets. They can't read or change the vault without its password.
- Nothing here protects against malware already running as you, or someone using your Mac while the vault is open.
- The Media tab reads what is playing in any app, including the title of a video in your browser, from macOS itself. It is shown in the notch and not saved or sent anywhere.
- The app isn't sandboxed: tiling windows and handling media keys isn't possible from the sandbox.
- It isn't signed with an Apple Developer ID or notarized, so macOS can't confirm who made it. For the first install, download it only from this repository's Releases page. You can compare the checksum:

```sh
shasum -a 256 NotchDeck-<version>.zip
```
