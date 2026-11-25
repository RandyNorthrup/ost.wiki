# Configuration and environment variables

Everything you normally change is in **Settings** (Ctrl+,), as in Teams.
Most settings roam with your account through Teams' own settings services,
so they follow you to Teams and back. This page covers the command line,
the environment variables OST reads, and the files it keeps on your
computer.

## ost-desktop command line

| Command | What it does |
| --- | --- |
| `ost-desktop` | Opens OST's window, or brings back the one already running (one window per profile). |
| `ost-desktop -h` / `--help` | Prints the options and exits. |
| `ost-desktop -V` / `--version` | Prints the version (`ost-desktop 0.2.1`) and exits. |
| `ost-desktop --room` | Runs as a Teams Rooms device (see [Room mode](Room-mode)); the same as `OST_ROOM=1`. |

OST has other arguments for its test harness (screenshots and scripted
checks); they're for development and listed in
[docs/desktop.md](https://github.com/RandyNorthrup/ost/blob/main/docs/desktop.md#test-harness).

## Several accounts

Each account is a **profile**. In OST, select your picture ▸ **Add another
account**; OST signs the new account in and opens it in its own window.
To start a profile yourself:

```bash
OST_PROFILE=work ost-desktop
OST_PROFILE=work teams-cli tui
```

Profile names may contain letters, digits, `-` and `_`. Run one OST window
per profile at a time; launching the same profile again brings its window
forward. Each profile has its own sign-in, settings folder, drafts, outbox
and log.

## Environment variables

| Variable | Effect |
| --- | --- |
| `OST_PROFILE=<name>` | Use that account profile (see above). |
| `OST_NO_KEYRING=1` | Keep tokens in `config.toml` instead of the system keyring (headless machines, CI). |
| `OST_SYSTEM_FRAME=1` | Use your desktop's own window frame instead of Teams' title bar buttons. |
| `OST_SYSTEM_NOTIFICATIONS=1` | Use the desktop's notifications instead of Teams' banners. |
| `OST_MIC_DEVICE=<name>` / `OST_SPEAKER_DEVICE=<name>` | This instance's microphone / speaker, by the name Settings lists or a PipeWire node name. |
| `OST_CAMERA_DEVICE=/dev/videoN` | This instance's camera instead of Settings ▸ Devices' choice. |
| `OST_SCREENCAST_RESTORE=<file>` | Share the same screen or window again without the desktop's picker (keeps the portal's restore token in that file). |
| `OST_ROOM=1` | [Room mode](Room-mode): run as a Teams Rooms device. |
| `OST_ROOM_AUTO_ACCEPT=disabled\|intenant\|all` | In room mode, which proximity invitations the room accepts by itself (default `intenant`). |
| `OST_ROOM_VIDEO=0` | In room mode, join without the camera. |
| `OST_BT_ADAPTER=hciN` | The Bluetooth adapter Room audio's Nearby scans and room mode advertises on (default: the first). |
| `OST_ROAM_DRAFTS=1` | Roam drafts between devices even where Teams' feature flag is off for your tenant. |
| `OST_QML_DIR=<dir>` | Development: load QML from that folder instead of the compiled-in copy. |
| `RUST_LOG=info` | More logging to stderr. Logs keep to shapes and states, not message text or tokens. |
| `QT_SCALE_FACTOR=1.5` | Qt's own scaling. |

`XDG_CONFIG_HOME`, `XDG_STATE_HOME`, `XDG_CACHE_HOME`, `XDG_DATA_HOME` and
`XDG_DOWNLOAD_DIR` move OST's files as usual.

### Research and test variables

These exist for protocol research and OST's own tests. Some write message
contents or call details to disk: use them only on test accounts.

| Variable | Effect |
| --- | --- |
| `OST_DUMP_RTP=<file>`, `OST_DUMP_RTP_PT=<n>` | Append decrypted RTP packets of one payload type (default 113) to a file. |
| `OST_OFFER_MUCH=1` | Offer Teams' per-speaker meeting audio even with spatial audio off. |
| `OST_TROUTER_DUMP_DIR=<dir>` | Write every push frame (and call SDP) there; contains message text and call links. |
| `OST_DUMP_MIC=<file>` | Write the processed microphone, as sent in calls (raw s16le mono). |
| `OST_APM=off` | Turn off echo cancellation, noise suppression and gain control. |
| `OST_AUDIO_CODEC=pcmu` | Send G.711 instead of Opus. |
| `OST_VOICE_PROFILE_WAV=<file>` | Use that WAV as your voice profile's recording for voice isolation. |
| `OST_BT_ASSUMED_RSSI=<dBm>` | The signal strength assumed when the Bluetooth adapter reports none (emulated adapters). |
| `OST_CQF_ALWAYS=1` | Ask the call quality survey after every call. |
| `OST_CALLING_ENDPOINT_ID`, `OST_LOKI_REGION`, `OST_NOTES_SECRET`, `OST_PICKER_DEBUG` | Calling endpoint, profile service region, meeting notes and people picker diagnostics. |

See [docs/desktop.md](https://github.com/RandyNorthrup/ost/blob/main/docs/desktop.md#environment-variables)
for details.

## Files OST keeps

| Path | What |
| --- | --- |
| `~/.config/ost/desktop.json` | This computer's desktop settings (theme, window, devices, downloads and other device settings) |
| `~/.config/ost/ddv.json` | The Diagnostic data viewer's state |
| `~/.config/teams-cli/config.toml` | Account settings shared by the desktop app and `teams-cli` (non-secret), including `auth_flow`, how the profile signs in (browser sign-in or device code) |
| `~/.config/teams-cli/profiles/<name>/` | The same for each extra account (profile) |
| `~/.config/teams-cli/accounts.json`, `hub.json`, `hub-pins.json` | The accounts on this computer, each account's summary for **Activity in other accounts and orgs**, and pinned orgs |
| System keyring (Secret Service) | Sign-in tokens: service `ost`, one entry per profile |
| `~/.local/state/ost/drafts.json` | Unsent drafts, with their formatting (`drafts-<profile>.json` for other profiles) |
| `~/.local/state/ost/outbox.json` | Messages being sent, failed or queued offline (`outbox-<profile>.json` for other profiles) |
| `~/.local/state/ost/downloads.json` | The Downloads flyout's history |
| `~/.local/state/ost/ost-desktop.log` | The app's log (`ost-desktop-<profile>.log` for other profiles; with Extended diagnostics data on, older parts move to `ost-desktop.previous.log`) |
| `~/.cache/ost/photos/` | Profile and team pictures (refreshed daily) |
| `~/.cache/ost/i18n/` | Language catalogs built from Teams' strings ([Translations](Translations)) |
| `~/.cache/ost/models/` | Downloaded models (voice isolation and others) |
| `~/.cache/ost/backgrounds/` | Teams' video backgrounds, downloaded when picked |
| `~/.cache/ost/` (other files) | Cached service settings and app link data |
| `~/.local/share/ost/backgrounds/uploads/` | Video backgrounds you added |
| `~/Downloads` (or `$XDG_DOWNLOAD_DIR`) | Downloaded files (Settings ▸ Files and links ▸ Downloads can change it) |
| `~/.config/autostart/ost-desktop.desktop` | Only with **Auto-start OST** on |
| `~/.config/wireplumber/wireplumber.conf.d/ost-hfp-calls.conf`, `/etc/dbus-1/system.d/ost-hfp-calls.conf` | Only after the Bluetooth headset setup (see [Bluetooth headsets](Bluetooth-headsets)) |

Tokens are kept in the system keyring (GNOME Keyring, KWallet or another
Secret Service). Without a keyring, or with `OST_NO_KEYRING=1`, they are
written to `config.toml` instead, created readable by you only (0600).

To start over, quit OST, then delete `~/.config/ost`, `~/.config/teams-cli`,
`~/.local/state/ost` and `~/.cache/ost`, and remove the `ost` entries from
your keyring.
