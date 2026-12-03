# Privacy and data

OST is a Microsoft Teams client. It talks to the same services Teams does,
for your signed-in account only, and only to do what you ask. Your
organization's Microsoft 365 policies apply as they do in Teams. The full
statement is in
[PRIVACY.md](https://github.com/RandyNorthrup/ost/blob/main/PRIVACY.md);
how OST protects your sign-in and how the releases are built is in
[SECURITY.md](https://github.com/RandyNorthrup/ost/blob/main/SECURITY.md).

## What OST sends

- **No telemetry, no analytics, no crash reporting.** OST sends nothing to
  the OST project. The few things it fetches from outside Microsoft are
  listed below.
- **Microsoft's services**, over HTTPS, for your account:
  - Teams and Skype services: `teams.microsoft.com`,
    `teams.cloud.microsoft`, `teams.live.com`,
    `*.trouter.teams.microsoft.com` (notifications), `*.skype.com`
    (registrar, chat, presence, calls), `ic3.teams.office.com`,
    `config.teams.microsoft.com` (Teams' feature settings).
  - Sign-in: `login.microsoftonline.com`, `login.microsoft.com`, and for a
    [personal account](Personal-accounts) `login.live.com`.
  - Microsoft Graph: `graph.microsoft.com`.
  - Microsoft 365: `substrate.office.com` (search), `outlook.office.com`,
    your organization's `*.sharepoint.com` (files, OneDrive),
    `*.officeapps.live.com` (Office viewers), Loop, Whiteboard and Copilot.
  - Microsoft's content networks for Teams' own resources:
    `statics.teams.cdn.office.net` (backgrounds, Teams' translated
    strings), `teams.public.onecdn.static.microsoft` (emoji),
    `res.public.onecdn.static.microsoft` (video clip music),
    `res.cdn.office.net`.
  - Calls and meetings: the media relays and servers Teams' services hand
    out for each call.
- **The Microsoft 365 web apps** that OST shows inside its window, as Teams
  does, run Microsoft's own web code, which can send Microsoft its usual
  web-app telemetry. OST neither adds to it nor blocks it.
- **Update check**: 20 seconds after it starts, and then once a day, OST
  asks GitHub (`api.github.com`) whether a newer OST release exists, as
  Teams checks for updates. GitHub sees your IP address and OST's version
  (in the request's user agent, `ost/<version>`); nothing else is sent.
  See [Installation](Installation#updating).
- **Giphy**: GIF search goes through Teams' service, but the GIF pictures
  load straight from Giphy (`media*.giphy.com`) while the GIF picker is
  open or a message shows a GIF, as in Teams. With **Settings ▸ Privacy ▸
  Optional connected experiences** off, the picker has no GIFs and link
  previews are off too.
- **Models**: two models download the first time you use the feature that
  needs them, and are checked against a pinned SHA-256 hash: sign language
  detection from Hugging Face (`huggingface.co`, when you turn it on in a
  meeting) and Voice isolation from GitHub (`github.com`, once you have a
  voice profile). The background effects model is part of OST.
- **Translations**: the first time you use a language, OST downloads
  Teams' string files from Microsoft's content network, as Teams on the web
  does. See [Translations](Translations).
- **The Diagnostic Data Viewer**, only when you turn it on (see
  [below](#view-diagnostic-data)).

Links to other sites (LinkedIn, Clipchamp, app publishers' pages) open in
your browser.

What OST hands to other programs and pages is limited, as Teams limits it:

- **Links**: only `https:`, `http:`, `mailto:` and `tel:` links open
  outside OST (in your browser, mail or phone app). Any other kind of
  link in a message, card, app or web page (`file:`, `smb:`, `sftp:`,
  other apps' schemes) is refused and logged, and a card shows it as plain
  text. OST's own calls to Teams' services use HTTPS only.
- **Teams links given to OST** (`msteams:`, `ost-desktop '<link>'`) are
  taken only for Teams' own hosts and never fetched by OST; see
  [Meeting links](Meeting-links).
- **Embedded apps** get answers (sign-in tokens, the Teams context) only
  for their own pages: a page an app's frame navigates to on another site
  gets nothing, and tokens are made only for the app's own domains and
  resources.
- **Cameras and microphones in embedded pages**: until a page actually
  holds the camera or microphone, it can't list your devices (so it can't
  make the web engine open every camera to list them), and it gets a
  camera only where its app's Media permission is on.

## Microphones

OST records from the microphone you chose:

- **Calls and meetings** use `OST_MIC_DEVICE`'s microphone when it's set,
  else the one in **Settings ▸ Devices**.
- **Video clips** (from 0.4.2) use the microphone picked in the recorder's
  Mic menu, else `OST_MIC_DEVICE`'s, else the one in Settings ▸ Devices,
  and the system's default only when none of these names one. With the
  mic off, the recorder opens no microphone at all and the clip gets a
  silent sound track. If the chosen microphone is missing, the clip records
  silence instead of using another device. Up to 0.4.1 the recorder always
  opened a microphone, even with the mic off (it was only muted), and could
  fall back to the system's default microphone.

## Sign-in storage

OST keeps your sign-in tokens (access, refresh, Skype, Graph and calling
tokens) only in your desktop keyring, through the Secret Service (GNOME
Keyring, KWallet, KeePassXC): one entry with the service name `ost` and the
account `teams-tokens` (`teams-tokens:<profile>` for another account,
with `@io.github.RandyNorthrup.ost` added in the Flatpak up to 0.4.0; see
[In the Flatpak](#in-the-flatpak) for later releases). Any app of yours
that can unlock the keyring can read it, as with any Secret Service secret.

- **Without a working keyring**, OST keeps the tokens in memory only: you
  stay signed in until OST quits, and it asks you to sign in again the next
  time it starts. **Settings ▸ Accounts and orgs** then shows "Your sign-in
  isn't saved" and how to fix it: start and unlock a keyring such as GNOME
  Keyring or KWallet, then restart OST.
- **Stay signed in without a keyring**: that card's switch, or starting
  OST with `OST_NO_KEYRING=1`, stores the tokens in
  `~/.config/teams-cli/config.toml` instead. The file is readable only by
  you (mode 0600) but **not encrypted**, so this is weaker than a keyring.
  The switch applies only while there's no keyring; `OST_NO_KEYRING=1`
  skips the keyring altogether.
- **Tokens from older versions**: OST 0.2.1 and earlier wrote the tokens to
  `config.toml` whenever the keyring failed. OST now moves them to the
  keyring; without one, and without the opt-in, it keeps them in memory
  for that run and removes them from the file.

OST sends a token only over HTTPS and only to the Microsoft service it is
for. Pictures from other sites (in cards and link previews) load without
any sign-in, and never over plain HTTP.

Signing in also leaves Microsoft's sign-in cookies in OST's **web
profile**, which the embedded Microsoft 365 apps (Loop, Planner,
Whiteboard and others) use too: `~/.local/share/OST/QtWebEngine/ost-apps`
and `~/.cache/OST/QtWebEngine/ost-apps`, or `ost-apps-<profile>` for each
other account (`OST_PROFILE`). Each account has its own; two accounts
never share cookies or site data.

### In the Flatpak

From 0.4.1, the Flatpak doesn't use the Secret
Service at all: it has no access to it, so it can't see other apps'
secrets either. It asks the desktop's **Secret portal** (GNOME Keyring or
KWallet) for a secret of OST's own, kept in your keyring, and keeps the
tokens sealed with it (AES-256 encrypted and authenticated) in
`~/.var/app/io.github.RandyNorthrup.ost/config/teams-cli/tokens.sealed`
(`profiles/<name>/tokens.sealed` for another account), readable only by
you. A copy of that file is useless without the secret in your keyring.
Without a Secret portal, you stay signed in until OST quits, as without a
keyring.

The Flatpak up to 0.4.0 kept the sign-in in the Secret Service, as the
other packages do. The sandbox can no longer reach that entry, so after
updating you **sign in again once**, and remove the old copy yourself:

```bash
secret-tool clear service ost username teams-tokens@io.github.RandyNorthrup.ost
```

(or delete it in Seahorse or KWalletManager). OST's log names this command
when it finds such a sign-in.

### Signing out

Your picture ▸ **Sign out** deletes the account's tokens, removes the
account from OST's account list, and deletes that account's web profile
(cookies, local storage, IndexedDB, cache and service workers of the
sign-in page, the embedded apps, Loop and the file viewers), so the next
sign-in starts fresh. Your other accounts' web profiles are left alone.

- **Your only account**: OST restarts and deletes the web profile before
  it opens again.
- **Other accounts stay signed in**: the account's window closes, and its
  web profile is deleted as it quits (an added account's whole profile
  folder goes with it). In 0.4.0 the first account's web profile stayed on
  disk until that account next started; from 0.4.1
  it goes as its window closes too.

Sign-out leaves the caches, the drafts and the log on your computer;
delete the folders below to remove them.

## What OST keeps on your computer

Everything is in your home folder, and readable only by you where the
content is personal:

| Where | What |
| --- | --- |
| `~/.config/teams-cli/` | `config.toml` (your tenant, name, sign-in address, service endpoints and licenses; the tokens only if you opted in), `accounts.json` (your signed-in accounts), `hub.json` and `hub-pins.json` (each account's unread counts and recent chats, for the account switcher), `calling-endpoint-id` (a random ID for this device's calls). Other accounts are in `profiles/<name>/`. |
| `~/.config/ost/` | `desktop.json` (OST's settings), `ddv.json` (Diagnostic Data Viewer). |
| `~/.config/autostart/ost-desktop.desktop` | Only while **Auto-start OST** is on. |
| `~/.local/state/ost/` | The log (`ost-desktop.log`), unsent drafts and messages (`drafts.json`, `outbox.json`), and the list of files you downloaded with OST (`downloads.json`). |
| `~/.cache/ost/` | Message images, profile pictures, video clips, recordings, file thumbnails and previews, emoji, Teams' translated strings and feature settings, call backgrounds, downloaded models, and feedback reports. Safe to delete; OST fetches what it needs again. |
| `~/.local/share/ost/backgrounds/uploads/` | Call backgrounds you added. |
| `~/.local/share/ost/hfp-calls/` | Only after the Bluetooth headset setup: what it changed, for `--uninstall`. |
| `~/.local/share/OST/QtWebEngine/ost-apps[-<profile>]`, `~/.cache/OST/QtWebEngine/ost-apps[-<profile>]` | The web profile: cookies, site storage and cache of the sign-in and the embedded Microsoft 365 apps. Removed when you sign out. |
| Your Downloads folder | Files you download (Settings can change the folder). |

The [Configuration](Configuration#files-ost-keeps) page lists every file.
The research variables `OST_TROUTER_DUMP_DIR` and `OST_DUMP_RTP` write
message contents or call data to disk when you set them; they're for
protocol research on test accounts only (see
[Configuration](Configuration#research-and-test-variables)). From
0.4.1 they work only in development builds with the test
harness, and released packages ignore them (see
[Release builds have no test hooks](#release-builds-have-no-test-hooks)).

### The log

The log records what OST does at the `info` level (sign-in and call
states, the services it called, errors). It keeps to shapes and states,
not message text, and it never holds tokens: tokens, cookies and token,
code and signature parameters in addresses are removed from every line
before it is written, in the desktop app's log file and on stderr, and in
`teams-cli`.

From 0.4.1, the masking goes further:

- **Every credential** is taken out: tokens (JWTs, refresh, ID, Skype and
  Microsoft account tokens), `Authorization` and cookie headers in any
  form, client secrets and passwords, signed-address parameters (SAS
  `sig`, `tempauth`, `authkey`), sign-in codes, meeting passcodes (`?p=`)
  and sharing links (SharePoint's and OneDrive's `/:w:/…` and `1drv.ms`
  links, `?e=`, `?share=`). Fields are matched by name in any JSON a line
  holds (`access_token`, `refreshToken`, `client_secret`…, also JSON
  carried inside a string), and by pattern everywhere else.
- **What identifies people** is taken out of the log file too: e-mail
  addresses and UPNs, phone numbers, names and message text in JSON
  fields (`displayName`, `content`, `subject`…), and the owner part of
  personal OneDrive addresses.
- **The interface's own messages** (Qt's and QML's) go through the same
  masking; before, they went to stderr as they were.
- **stderr** gets both kinds of masking when OST was started from the
  desktop, where the session's journal keeps it. Run from a terminal,
  stderr loses the credentials but keeps the names.
- **The log file is readable only by you** (mode 0600, also when an
  older log is reused), whatever your umask; in 0.4.0 it took the umask's
  mode.

The log is rewritten each time OST starts (with **Extended diagnostics
data** on, it keeps up to 64 MB across starts). Help ▸ **Collect Support
Files** copies it to a folder on your Desktop as it is; feedback that
shares log lines also masks names, addresses, ids and message text (see
[Feedback](#feedback)). Look through the log before you send it to
anyone.

To remove everything: delete the folders above and the `ost` entry in your
keyring (Seahorse, KWalletManager or your keyring's app). In the Flatpak,
the same folders are under `~/.var/app/io.github.RandyNorthrup.ost/`.

## Flatpak permissions

The Flatpak asks only for what OST uses; each permission is explained in
its manifest
([`desktop/packaging/flatpak/io.github.RandyNorthrup.ost.yml`](https://github.com/RandyNorthrup/ost/blob/main/desktop/packaging/flatpak/io.github.RandyNorthrup.ost.yml)):

- **Network**: OST is a client of Microsoft's online services and does
  nothing without it: sign-in, chat and presence, calls and meetings, and
  the embedded web apps. Flatpak has no narrower network permission (no
  rules per host).
- **Wayland, or X11** where there's no Wayland session (with X11's shared
  memory, which X11 rendering needs).
- **The GPU** only. Cameras come through the desktop's camera portal,
  which asks you once and then shows OST only the cameras (PipeWire's); no
  other devices are visible. USB headsets' call buttons, lights and ring
  (HID) would need access to all devices, so they aren't available in the
  Flatpak: use the .deb, .rpm or AppImage for them.
- **PipeWire and PulseAudio**: microphones, speakers, ringtones and the
  screen-share streams the desktop's portal hands over. With PulseAudio,
  Flatpak also shows the sandbox the sound card nodes (`/dev/snd`); OST
  doesn't open them.
- **The Downloads folder** only: downloaded files go there without a
  dialog, as in Teams. Nothing else in your home folder is visible to it.
  The file chooser portal grants one file per dialog, so it couldn't do
  this without asking at every download.
- **Session bus names**: notifications, the tray icon and launcher badge,
  and KDE's KWin (keeping OST's own windows out of screen shares). Up to
  0.4.0 also the keyring (Secret Service); from 0.4.1 the
  Flatpak no longer has it, and the sign-in is sealed with a
  secret from the Secret portal instead (see
  [In the Flatpak](#in-the-flatpak)).
- **System bus names**, to read: logind (away when the screen locks),
  NetworkManager (work location from the Wi-Fi network's name), BlueZ (a
  Bluetooth scan for nearby Teams Rooms while the pre-join screen looks for
  them; nothing is paired or changed).

The KDE runtime adds read access to KDE's global settings (`kdeglobals`:
theme, fonts) and the bus names KDE apps use to follow settings changes and
the global menu.

Screen sharing, opening links and picking files go through the desktop
portals, which ask you each time.

## Optional system changes

OST's packages install their files under `/usr` like any package and change
nothing else. Only one optional setup changes your system: the
[Bluetooth headset](Bluetooth-headsets) answer and hang-up buttons on stock
PipeWire (`install-hfp-calls.sh`). Before it changes anything it lists
every change and asks; `--dry-run` only lists them:

1. `~/.config/wireplumber/wireplumber.conf.d/ost-hfp-calls.conf`: PipeWire's
   Bluetooth gateway hands a headset's answer and hang-up to OST's calls
   (never to a real modem's). WirePlumber is restarted.
2. `/etc/dbus-1/system.d/ost-hfp-calls.conf` (with `sudo`): your user may
   own ModemManager's name on the system bus, where OST offers its calls to
   PipeWire. Nobody else gains anything.
3. ModemManager, only if it runs without a modem and only with your
   separate yes (or `--disable-modemmanager`): it's stopped and disabled,
   so OST can take its name. A modem plugged in later isn't detected until
   it's enabled again. With a modem, ModemManager is never touched.

Nothing runs this setup for you: no package's install script and no OST
start does, and it changes nothing unless you agree when it asks (without
a terminal to ask at, it changes nothing). The ModemManager question is
separate, and `--yes` never answers it.

**To undo it**, `install-hfp-calls.sh --uninstall` puts everything back as
it was: files it replaced are restored, the ones it added removed, and
ModemManager enabled and started again if it was. By hand, without the
script:

```bash
rm ~/.config/wireplumber/wireplumber.conf.d/ost-hfp-calls.conf
sudo rm /etc/dbus-1/system.d/ost-hfp-calls.conf
sudo systemctl enable --now ModemManager   # only if the setup disabled it
systemctl --user restart wireplumber
```

The headset's mute button works without any of this.

## Release builds have no test hooks

OST's desktop test harness (launch flags that drive the app, take
screenshots or run JavaScript in its pages) is compiled only with the
`test-harness` build feature, which development builds and CI's tests turn on and no
package does. A release build refuses those flags before anything starts
(since 0.3.0).

From 0.4.1, the harness's script runner and its QML
checks aren't in a release build at all, the traffic-dump and endpoint
variables (`OST_TROUTER_DUMP_DIR`, `OST_DUMP_RTP`, `OST_DUMP_MIC`,
`OST_PICKER_DEBUG`, `TEAMS_EPCONV_URL`) are ignored, and CI checks the
release build's resources and binary for them on every pull request.

## Feedback

Report a problem and Give a compliment open a **public** issue on OST's
GitHub in your browser. Before the browser opens, OST shows what GitHub
will receive: the text you typed and your answer to **May we contact you
about your feedback?** With **Open filled-in form** they're part of the
page's address, so GitHub receives them as soon as the page opens, even if
you never select Create. With **Copy text and open a blank form**, GitHub
gets nothing you typed until you paste it in and select Create. OST
doesn't post anything itself, and nothing else leaves your device. You
decide whether to submit the issue under your own GitHub account. Replies come on the issue. Your e-mail address is never added.

Everything else stays in a folder on your device that OST opens for you
(`~/.cache/ost/feedback/<time>/`, readable only by you), for you to review
and attach yourself if you want to:

- **OST report details.txt**: OST's version, your operating system, where
  in OST you sent the feedback from, and the names of the screenshots and
  files you added.
- If you answer **Yes, share**: the most recent lines of OST's log, in the
  same file. Names, e-mail addresses, phone numbers, ids, chat and message
  text, addresses' query parameters and tokens are masked first.
- Your screenshots and files.

Feedback on suggested replies works the same way: the issue form holds your
comment (or the reasons you picked), and the details, including the
message the suggestions were for when you choose to attach it, are saved
in a file for you to review and attach.

The **call quality survey** is off by default (Settings ▸ Privacy ▸
Surveys); when on, **Good** sends nothing and **Had issues** opens Report a
problem with the call's technical details (no one's name) in the details
file. See [Help and feedback](Help-and-feedback).

## View Diagnostic Data

**Settings ▸ Privacy ▸ View Diagnostic Data** (**Manage**) lists what OST
has sent on its own (the update checks and feedback), as Teams' viewer
lists its telemetry. With **Enable data viewing** on and a connection
string entered, it also streams those events to Microsoft's Diagnostic
Data Viewer for 24 hours. Unlike Teams, OST streams over plain HTTP only to
this device (a loopback address such as `127.0.0.1:7070`). A viewer on
another device needs an `https://` address, or a port forwarded to it over
SSH, for example `ssh -L 7070:localhost:7070 <viewer's host>`, then
`127.0.0.1:7070` as the address.

![The Diagnostic data viewer](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/settings-ddv.png)

## Encrypted calls

With **Settings ▸ Privacy ▸ End-to-end encrypted calls** on for both
people, 1:1 calls are end-to-end encrypted, with the same verification
numbers Teams shows. All calls are encrypted in transit (SRTP) either way.
See [Calls and voicemail](Calls-and-voicemail#end-to-end-encryption).
