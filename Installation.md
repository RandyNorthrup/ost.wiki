# Installation

Every [release](https://github.com/RandyNorthrup/ost/releases/latest) has:

- **native packages** for Ubuntu, Debian, Fedora and openSUSE, built against
  each distribution's own Qt 6, FFmpeg and WebRTC audio processing; your
  package manager installs what they need;
- a **Flatpak bundle** for any distribution with Flatpak;
- an **AppImage** (and a tarball with it and the install scripts) for any
  other current 64-bit distribution.

Arch Linux packages for the AUR are ready, but not published: the AUR has closed new account registration. On Arch, use the AppImage or the tarball until it reopens.

## Downloads

Take the files from the [latest release](https://github.com/RandyNorthrup/ost/releases/latest) (0.6.1 when this page
was last updated): older releases have known security flaws, so don't
install one. In the names below, `<version>` is the release's number, such
as `0.6.1`.

| System | Desktop app | Terminal client (optional) |
| --- | --- | --- |
| Ubuntu 26.04 | `ost-desktop_<version>-1.ubuntu26.04_amd64.deb` | `teams-cli_<version>-1.ubuntu26.04_amd64.deb` |
| Ubuntu 26.10 | `ost-desktop_<version>-1.ubuntu26.10_amd64.deb` | `teams-cli_<version>-1.ubuntu26.10_amd64.deb` |
| Debian testing (forky) | `ost-desktop_<version>-1.debian.forky_amd64.deb` | `teams-cli_<version>-1.debian.forky_amd64.deb` |
| Fedora 45 | `ost-desktop-<version>-1.fc45.x86_64.rpm` | `teams-cli-<version>-1.fc45.x86_64.rpm` |
| openSUSE Tumbleweed | `ost-desktop-<version>-1.suse.tw.x86_64.rpm` | `teams-cli-<version>-1.suse.tw.x86_64.rpm` |
| Any distribution with Flatpak (but see [the warning](#flatpak)) | `OST-<version>-x86_64.flatpak` | |
| Any distribution (glibc 2.43+) | `OST-<version>-x86_64.AppImage`, or `ost-<version>-linux-x86_64.tar.gz` with the install scripts | in the AppImage |

Checksums: [`SHA256SUMS`](https://github.com/RandyNorthrup/ost/releases/latest/download/SHA256SUMS)
and [`SHA512SUMS`](https://github.com/RandyNorthrup/ost/releases/latest/download/SHA512SUMS) (both for the latest release).
Each release also has the tagged source (`ost-<version>-source.tar.gz`),
the complete source of the libraries the AppImage bundles
(`ost-<version>-bundled-libraries-source.tar`), software bills of
materials, an OpenVEX document (`ost-<version>.openvex.json`) and
post-quantum signatures (see [Verifying downloads](#verifying-downloads)).

Each one has the desktop app `ost-desktop` (menu entry **OST**) and the
terminal client `teams-cli`. The .deb and .rpm packages put `teams-cli` in
its own package. Before you install a download, verify it (see
[Verifying downloads](#verifying-downloads)).

## Verifying downloads

From 0.3.0 on, every file on a release (the AppImage, the tarball, the
.deb, .rpm and .flatpak packages, and `SHA256SUMS`) has a GitHub
build-provenance attestation, signed through Sigstore. It proves that the
file was built by the repository's release workflow
(`.github/workflows/release.yml`) on GitHub's runners from the tagged
commit, and that it hasn't changed since. Check a file with the
[GitHub CLI](https://cli.github.com/) (2.49 or newer), in the folder you
downloaded it to:

```bash
gh attestation verify OST-0.6.1-x86_64.AppImage -R RandyNorthrup/ost
```

To also require the release workflow and the release's tag:

```bash
gh attestation verify OST-0.6.1-x86_64.AppImage -R RandyNorthrup/ost \
  --signer-workflow RandyNorthrup/ost/.github/workflows/release.yml \
  --source-ref refs/tags/v0.6.1 --deny-self-hosted-runners
```

Use the file name and tag of the release you downloaded.

The checksums in `SHA256SUMS` check the files you downloaded against it:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

On its own this only shows that the files weren't damaged on the way,
since anyone who can change a file can change its checksum too. It proves
that the files are the released ones once `SHA256SUMS` itself has passed
`gh attestation verify`. Releases before 0.3.0 have checksums only.

### Post-quantum signatures

From 0.5.0 on, `SHA512SUMS` and the CBOM (`ost-<version>.cbom.cdx.json`)
also carry ML-DSA-87 (FIPS 204) signatures (`*.mldsa87.sig`), made with
the release key [`ost-release-mldsa87.pub.pem`](https://github.com/RandyNorthrup/ost/releases/latest/download/ost-release-mldsa87.pub.pem). Its SHA-256 fingerprint is
`dec8d6e10c462bd18e7ad2dc7c0d0c4dd1fc56a41af4c9d377ff8a5b9aa36088`.
[`tools/verify-release.sh`](https://github.com/RandyNorthrup/ost/blob/main/tools/verify-release.sh)
checks that the key is OST's release key, that the signatures verify with
it, and that every file in the download folder is listed in `SHA512SUMS`
and matches it. It needs OpenSSL 3.5 or later. Download the key and the
`.mldsa87.sig` files with the release's other files, then run:

```bash
sh verify-release.sh .
```

The attestations above are checked separately, with `gh attestation
verify`. The details are in [release signing](https://github.com/RandyNorthrup/ost/blob/main/docs/security/release-signing.md).

Each release from 0.5.0 on also has CycloneDX SBOMs
(`ost-desktop-<version>.cdx.json`, `teams-cli-<version>.cdx.json`,
`ost-<version>-bundled-libraries.cdx.json`) and the signed attestation
bundles for offline checks (`ost-<version>.intoto.jsonl`). From 0.6.0 on,
`ost-<version>.openvex.json` says, for each known vulnerability in a
bundled library, whether it affects OST (see
[SECURITY.md](https://github.com/RandyNorthrup/ost/blob/main/SECURITY.md#vulnerability-exploitability-vex)). The Ubuntu
.debs, the AppImage and the tarball are reproducible: see
[reproducible builds](https://github.com/RandyNorthrup/ost/blob/main/docs/security/reproducible-builds.md)
to check a release against your own build.

The AUR packages (once published) are built from the same release files: `ost-bin` checks
the AppImage against the SHA-256 recorded when the release was published,
and `ost` builds the tagged source. How the releases are built is in
[SECURITY.md](https://github.com/RandyNorthrup/ost/blob/main/SECURITY.md#how-the-releases-are-built).

## Supported systems

- 64-bit x86 (x86-64) Linux on Wayland or X11. Tested on Ubuntu 26.04 (KDE
  Plasma) and Arch Linux (Hyprland). The Debian, Ubuntu 26.10, Fedora and
  openSUSE packages are tested in containers of those distributions.
- Your system provides:
  - the graphics drivers (Mesa or your GPU vendor's);
  - **PipeWire** for audio (with WirePlumber), as current desktops have;
  - a **Secret Service keyring** (GNOME Keyring or KWallet) for your sign-in;
  - **xdg-desktop-portal** with your desktop's backend
    (`xdg-desktop-portal-kde`, `-gnome`, `-hyprland`, `-wlr`…) for screen
    sharing.
  The .deb and .rpm packages recommend these, so apt, dnf and zypper add
  them where your desktop doesn't already have them.
- A Microsoft work or school account with Teams, or a personal Microsoft
  account (Teams for personal use; new in 0.4.0, see
  [[Personal accounts|Personal-accounts]]).
- On other systems or processors, [[build from source|Building-from-source]].

## Ubuntu and Debian (.deb)

Download the files for your system: `….ubuntu26.04_amd64.deb` for Ubuntu
26.04, `….ubuntu26.10_amd64.deb` for Ubuntu 26.10 (from 0.4.1 on),
`….debian.forky_amd64.deb` for Debian testing (forky). Each is built
against that release's own Qt, so a .deb for another release doesn't
install (apt reports `qt6-declarative-private-abi` as not installable).
Not sure which Ubuntu you have? `grep VERSION_ID /etc/os-release` prints
it. For example, on Ubuntu 26.04 (set `v` to the
[latest release](https://github.com/RandyNorthrup/ost/releases/latest)'s number):

```bash
v=0.6.1
wget https://github.com/RandyNorthrup/ost/releases/download/v$v/ost-desktop_$v-1.ubuntu26.04_amd64.deb \
     https://github.com/RandyNorthrup/ost/releases/download/v$v/teams-cli_$v-1.ubuntu26.04_amd64.deb
sudo apt install ./ost-desktop_$v-1.ubuntu26.04_amd64.deb ./teams-cli_$v-1.ubuntu26.04_amd64.deb
```

On Ubuntu 26.10, use `ubuntu26.10` in place of `ubuntu26.04`; on Debian
testing, `debian.forky`.

(`teams-cli` is optional.) apt installs Qt 6, QtWebEngine, FFmpeg and the
rest from your distribution. Start **OST** from your app menu, or run
`ost-desktop`.

| File | What |
| --- | --- |
| `/usr/bin/ost-desktop`, `/usr/bin/teams-cli` | The apps |
| `/usr/share/applications/io.github.RandyNorthrup.ost.desktop` | The menu entry |
| `/usr/share/icons/hicolor/*/apps/io.github.RandyNorthrup.ost.*` | The icon |
| `/usr/share/metainfo/io.github.RandyNorthrup.ost.metainfo.xml` | The app's description for software centers |
| `/usr/share/ost-desktop/` | The Bluetooth headset setup |

A Debian testing package is built against testing on the day of the
release. When testing moves on to newer libraries, install the next
release's package, or [[build from source|Building-from-source]].

## Fedora 45 and openSUSE Tumbleweed (.rpm)

For example (set `v` to the
[latest release](https://github.com/RandyNorthrup/ost/releases/latest)'s number):

```bash
v=0.6.1
wget https://github.com/RandyNorthrup/ost/releases/download/v$v/ost-desktop-$v-1.fc45.x86_64.rpm https://github.com/RandyNorthrup/ost/releases/download/v$v/teams-cli-$v-1.fc45.x86_64.rpm            # Fedora
wget https://github.com/RandyNorthrup/ost/releases/download/v$v/ost-desktop-$v-1.suse.tw.x86_64.rpm https://github.com/RandyNorthrup/ost/releases/download/v$v/teams-cli-$v-1.suse.tw.x86_64.rpm      # openSUSE
sudo dnf install ./ost-desktop-*.fc45.x86_64.rpm ./teams-cli-*.fc45.x86_64.rpm                              # Fedora
sudo zypper install --allow-unsigned-rpm ./ost-desktop-*.suse.tw.x86_64.rpm ./teams-cli-*.suse.tw.x86_64.rpm  # openSUSE
```

The packages aren't signed with an RPM key, so zypper needs
`--allow-unsigned-rpm`; verify them first (see
[Verifying downloads](#verifying-downloads)). The files are the same as
for the .deb. Fedora's and openSUSE's own FFmpeg leave out some patented
codecs. If a video clip or a video background doesn't play, install the
full FFmpeg from [RPM Fusion](https://rpmfusion.org/Howto/Multimedia) (Fedora) or Packman
(openSUSE). Calls and meetings don't need it.

## Flatpak

> **Warning: the Flatpak lacks a fix for a flaw that attackers are using.**
> Google reports CVE-2026-125350 (in XML handling) as exploited in the
> wild. The Flatpak takes its web engine from Flathub
> (`io.qt.qtwebengine.BaseApp` 6.11: 6.11.3 plus the fixes Flathub
> backports), and that doesn't have the fix yet. It is
> [proposed to Flathub](https://github.com/flathub/io.qt.qtwebengine.BaseApp/pull/413), and the Flatpak is rebuilt once Flathub
> publishes it. Until then, use one of these instead:
>
> - the **AppImage** or the **tarball**: they have had the fix since 0.6.1
>   (QtWebEngine 6.140.0). On Fedora 45 and Ubuntu 26.10 they need OpenSSL 3
>   first (see [AppImage](#appimage));
> - the **.deb or .rpm**, on a system with its updates installed: they use
>   your distribution's QtWebEngine. On 2026-12-22 Fedora 45 had 6.140.1,
>   and Debian testing and openSUSE Tumbleweed had 6.140.0, all with the
>   fix. **Ubuntu 26.04's own (6.10.2) doesn't have it, so on Ubuntu 26.04
>   use the AppImage.** Ubuntu 26.10's (6.11.2) hasn't been checked;
> - AUR **`ost-bin`** (the AppImage, unpacked), once it's published.

Each release has `OST-<version>-x86_64.flatpak`, a bundle for any
distribution with Flatpak. It runs sandboxed on the KDE runtime, which
`flatpak install` fetches from Flathub, so set up the Flathub remote once:

```bash
flatpak remote-add --if-not-exists --user flathub https://dl.flathub.org/repo/flathub.flatpakrepo
v=0.6.1   # the latest release's number
wget https://github.com/RandyNorthrup/ost/releases/download/v$v/OST-$v-x86_64.flatpak
flatpak install --user ./OST-$v-x86_64.flatpak
flatpak run io.github.RandyNorthrup.ost
```

The sandbox has its own settings and sign-in
(`~/.var/app/io.github.RandyNorthrup.ost`), so you sign in there once more.
Screen sharing, opening links and picking files go through your desktop's
portals. The bundle doesn't update
itself: install the next release's bundle the same way. OST isn't on
Flathub, because Flathub's policy doesn't accept AI-generated manifests or
submissions.

The Flatpak has access to the GPU only, not to other devices. Cameras
come through the desktop's camera portal (`xdg-desktop-portal`), which
asks you once and then shows OST only the cameras PipeWire offers; a
v4l2loopback device that PipeWire doesn't offer isn't seen. Each of the
Flatpak's permissions is listed in
[Privacy and data](Privacy-and-data#flatpak-permissions).

In the Flatpak:

- USB headsets' call buttons, lights and ring aren't available: they need
  access to all devices, which the Flatpak doesn't have. Use the .deb,
  .rpm or AppImage for them.
- The Bluetooth headset answer and hang-up setup isn't available, because
  it needs a system D-Bus name the sandbox can't own. Mute works.
- **Start with the computer** isn't available yet.

## Arch Linux (AUR), not published yet

The AUR packages are ready, but the AUR has closed new account
registration, so they can't be published yet. There will be two, and only
one of them can be installed:

- `ost` builds the release's source against Arch's own Qt 6, FFmpeg and
  WebRTC audio processing. The C++ parts take a while to compile. With
  little memory, set `MAKEFLAGS` or `CARGO_BUILD_JOBS` low.
- `ost-bin` is the release's AppImage, unpacked to `/usr/lib/ost` with the
  Qt, QtWebEngine and FFmpeg it was built with. Nothing to compile.

```bash
yay -S ost-bin        # or: yay -S ost (any AUR helper, or git clone https://aur.archlinux.org/ost-bin.git && cd ost-bin && makepkg -si)
```

Until then, use the AppImage below or
[[build from source|Building-from-source]].

## AppImage

The AppImage is one file with Qt, QtWebEngine, FFmpeg and the WebRTC audio
processing library inside. It needs **glibc 2.43 or newer**. Download
`OST-<version>-x86_64.AppImage` and run it:

```bash
v=0.6.1   # the latest release's number
wget https://github.com/RandyNorthrup/ost/releases/download/v$v/OST-$v-x86_64.AppImage
chmod +x OST-*-x86_64.AppImage
./OST-*-x86_64.AppImage
```

The AppImage mounts itself with FUSE 3 (`fusermount3`, from the `fuse3`
package, which current desktops have); it doesn't need the old `libfuse2`.
Without FUSE, run it with `--appimage-extract-and-run`.

On Fedora 45 and Ubuntu 26.10, take the .rpm or .deb. Those systems moved
to OpenSSL 4, and the AppImage and tarball need OpenSSL 3: to use them
there, first run `sudo dnf install openssl3-libs` (Fedora) or
`sudo apt install libssl3t64` (Ubuntu 26.10).

### With a menu entry

The release's `ost-<version>-linux-x86_64.tar.gz` holds the same AppImage
with the install scripts:

```bash
v=0.6.1   # the latest release's number
wget https://github.com/RandyNorthrup/ost/releases/download/v$v/ost-$v-linux-x86_64.tar.gz
tar xf ost-*-linux-x86_64.tar.gz
cd ost-*-linux-x86_64
sh packaging/install-user.sh ./OST-*-x86_64.AppImage
```

This installs, for your user only:

| File | Where |
| --- | --- |
| The app (the AppImage) | `~/.local/bin/ost-desktop` |
| The menu entry | `~/.local/share/applications/io.github.RandyNorthrup.ost.desktop` |
| The icon | `~/.local/share/icons/hicolor/256x256/apps/io.github.RandyNorthrup.ost.png` |
| The app's description | `~/.local/share/metainfo/io.github.RandyNorthrup.ost.metainfo.xml` |

(Before 0.2.1 the menu entry and icon were named `ost-desktop`; the script
removes those.) Make sure `~/.local/bin` is on your `PATH`. Then start
**OST** from your app launcher, or run `ost-desktop`.

The AppImage also runs `teams-cli`:

```bash
./OST-*-x86_64.AppImage teams-cli tui
ln -s ~/.local/bin/ost-desktop ~/.local/bin/teams-cli   # then just: teams-cli tui
```

See [[Terminal client|Terminal-client]].

Continue with [[First sign-in|First-sign-in]].

## Optional: Bluetooth headset buttons

Answering and ending calls from a Bluetooth headset's button needs a
one-time setup of PipeWire (mute works without it):

```bash
sh /usr/share/ost-desktop/install-hfp-calls.sh   # .deb and .rpm
sh packaging/install-hfp-calls.sh                # from the tarball's folder
```

The script lists every change and asks before it makes any;
`--dry-run` only lists them. It isn't available in the Flatpak. See
[[Bluetooth headsets|Bluetooth-headsets]].

## Optional: Teams-style banners on Wayland

On KDE Plasma, Hyprland, sway and other wlroots desktops, OST draws Teams'
notification banners through LayerShellQt. The AppImage and Flatpak include
it; the .deb and .rpm packages recommend it (`layer-shell-qt`). On GNOME's
Wayland, OST uses the desktop's notifications. See [[Notifications]].

## Updating

**Settings ▸ About OST** checks for a newer release on GitHub, soon after
OST starts and then daily. When one is out, it shows **Update now**, which
opens the release page. Install the new package the same way, or replace
the AppImage. Your settings and sign-in are kept. Users of 0.2.0's AppImage
can update by running a newer release's `install-user.sh`, which also replaces the old
`ost-desktop` menu entry and icon.

## Uninstalling

First, if you set up the Bluetooth headset buttons, undo that (it changed
files for your user and in `/etc`):

```bash
sh /usr/share/ost-desktop/install-hfp-calls.sh --uninstall   # or packaging/install-hfp-calls.sh --uninstall
```

Then remove OST:

```bash
sudo apt remove ost-desktop teams-cli      # .deb
sudo dnf remove ost-desktop teams-cli      # Fedora
sudo zypper remove ost-desktop teams-cli   # openSUSE
flatpak uninstall io.github.RandyNorthrup.ost
rm ~/.local/bin/ost-desktop ~/.local/share/applications/io.github.RandyNorthrup.ost.desktop \
   ~/.local/share/icons/hicolor/256x256/apps/io.github.RandyNorthrup.ost.png \
   ~/.local/share/metainfo/io.github.RandyNorthrup.ost.metainfo.xml   # AppImage with install-user.sh
```

To remove your settings and caches as well: `~/.config/ost`,
`~/.config/teams-cli`, `~/.local/state/ost`, `~/.cache/ost`,
`~/.local/share/ost`, and the web profiles in `~/.local/share/OST` and
`~/.cache/OST` (for the Flatpak, `~/.var/app/io.github.RandyNorthrup.ost`).
Your sign-in tokens are in the keyring under the service name `ost`.
