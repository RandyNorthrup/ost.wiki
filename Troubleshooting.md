# Troubleshooting

Press **F1** in OST for the built-in Help, which has a Troubleshoot
section. The most common problems:

## OST doesn't start, or starts with an empty window

- Start it from a terminal (`ost-desktop`) and read what it prints.
  `ost-desktop --version` prints the version, `ost-desktop --help` the
  options.
- A build from source that reports a missing Qt module (`module
  "QtWebEngine" is not installed` or similar) needs that module's package;
  see [[Building from source|Building-from-source]]. It needs **Qt 6.9 or
  newer**. The AppImage brings its own Qt.
- The AppImage says `GLIBC_2.43 not found`: your system is older than the
  AppImage supports (see [[Installation]]). Build from source instead.
- The AppImage can't mount itself (an error about FUSE or `fusermount3`):
  install your distribution's `fuse3` package, or run it with
  `--appimage-extract-and-run`.
- The log is in `~/.local/state/ost/ost-desktop.log`
  (`ost-desktop-<profile>.log` for other profiles). `RUST_LOG=info
  ost-desktop` prints more, and **Settings ▸ Privacy ▸ Extended
  diagnostics data** keeps a longer log.
- Launching OST while it already runs brings the running window to the
  front instead of starting a second copy. If it's hidden in the system
  tray, use the tray icon.

## Sign-in

- OST signs in with Microsoft's sign-in page inside its window. If the page
  stays blank, check your network and that Qt WebEngine is installed.
- OST keeps its tokens in your system keyring. Make sure a Secret Service
  keyring (GNOME Keyring, KWallet) runs and is unlocked. On a machine
  without one, start OST with `OST_NO_KEYRING=1`.
- If your organization requires compliant devices or blocks third-party
  clients, sign-in fails with Microsoft's message about it; only your IT
  admin can change that.
- See [[First sign-in|First-sign-in]].
- `teams-cli login` says the profile uses OST desktop's browser sign-in and
  exits: that's on purpose, so the desktop's embedded apps keep working.
  Run `ost-desktop` to sign in again, or `teams-cli login --device-code`
  to switch the profile to a device-code sign-in (see
  [[Terminal client|Terminal-client]]).

## No sound, wrong microphone, no camera

- Check **Settings ▸ Devices**: speaker, microphone and camera, and use
  **Make a test call**.
- In a call, **More ▸ Settings ▸ Audio settings** switches devices.
- OST uses PipeWire for audio; make sure PipeWire (with its PulseAudio or
  ALSA compatibility) and WirePlumber run.
- A camera another app holds can't be opened. Close the other app.

## Screen sharing does nothing

Sharing goes through your desktop's screen-cast portal. Install
`xdg-desktop-portal` and the backend for your desktop
(`xdg-desktop-portal-kde`, `-gnome`, `-hyprland`, `-wlr`…). The desktop's
picker then asks what to share.

## No notification banners

- Check **Settings ▸ Notifications and activity**, and that you're not in
  Do not disturb.
- On Wayland, Teams-style banners need a layer-shell desktop (KDE Plasma,
  Hyprland, sway, other wlroots desktops) and **LayerShellQt** installed
  (`layer-shell-qt`). Elsewhere (GNOME's Wayland, for example) OST uses the
  desktop's notifications.

## Bluetooth headset buttons

Mute works out of the box; answer and hang-up need a one-time setup. See
[[Bluetooth headsets|Bluetooth-headsets]].

## OST shows English although I picked another language

The language's strings are downloaded on first use. If you were offline,
restart OST once you're online. See [[Translations]].

## Report a problem

**Settings and more (···) ▸ Feedback ▸ Report a problem**
(Ctrl+Alt+Shift+R) fills in an issue on OST's GitHub, optionally with OST's
recent log lines (names, addresses, message text and tokens are masked
first). You review and submit it in your browser. Issues are public.

To collect a fuller log for a report: right-click OST's tray icon ▸
**Help ▸ Collect Support Files**. OST writes a folder with its log and
version to your Desktop; look through it before attaching anything.

![Report a problem form (Ctrl+Alt+Shift+R) with sample text, Yes, share selected](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/feedback-report.png)
