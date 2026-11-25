# Bluetooth headsets

A Bluetooth headset works in OST like any other audio device: pick it in
**Settings ▸ Devices** (or in a call, **More ▸ Settings ▸ Audio
settings**). Its **mute** button works with no setup.

Teams on Windows also answers, rejects and ends calls from the headset's
call button. Windows' Bluetooth service hands the headset's answer and
hang-up commands to the call coordinator Teams reports its calls to. On
Linux the Bluetooth audio gateway is PipeWire's, and stock PipeWire passes
those commands only to a phone modem service (ModemManager) on the system
bus. OST offers its calls as such a modem, so PipeWire can ring your headset
for an OST call and hand its buttons to OST. That needs a one-time setup.

## Set it up (stock PipeWire and WirePlumber)

From `/usr/share/ost-desktop/` with the .deb or .rpm packages, the tarball's
`packaging/` folder, or `desktop/packaging/` in a checkout (the Flatpak can't
do this: the sandbox can't own the system D-Bus name it needs):

```bash
sh install-hfp-calls.sh          # asks before changing ModemManager
sh install-hfp-calls.sh --yes    # no questions
```

What it does:

1. Installs `~/.config/wireplumber/wireplumber.conf.d/ost-hfp-calls.conf`,
   which tells PipeWire's Bluetooth gateway to look for OST's modem (and
   only OST's), then restarts WirePlumber.
2. Installs `/etc/dbus-1/system.d/ost-hfp-calls.conf` with `sudo`, which
   lets your user own ModemManager's name on the system bus.
3. If ModemManager runs **without** a modem, it is stopped and disabled
   (it holds that name otherwise). If you have a real modem, it is left
   alone and the call buttons stay unavailable; mute still works. See
   "Patched PipeWire" below for that case.

OST holds the name only while it runs and has the headset's buttons
(**Settings ▸ Devices**, Teams' "Transfer controls to this app"). Only your
user's PipeWire gateway can see OST's calls or answer and end them;
NetworkManager, GeoClue and other services see a ModemManager without
modems.

## In a call

With the setup done, the headset rings for an incoming OST call. Its call
button answers, rejects while ringing (where the headset has that
gesture) and ends the call; mute and unmute work from the headset and from
OST alike, each following the other. Only your own user's
PipeWire can see or end OST's calls; other users and services can't.

## Undo it

```bash
sh install-hfp-calls.sh --uninstall
```

This removes both files, restarts WirePlumber, and enables ModemManager
again if the script had disabled it.

## Patched PipeWire (the other way)

[contrib/pipewire](https://github.com/RandyNorthrup/ost/tree/main/contrib/pipewire)
has a small PipeWire patch that lets the gateway look for the modem on the
**session** bus instead. It needs no system bus policy and leaves
ModemManager alone (so it also works on machines with a real modem), but you
need a rebuilt `libspa-bluez5` until the change is in PipeWire. Copy
`ost-hfp-modem.conf` to `~/.config/wireplumber/wireplumber.conf.d/` and
restart WirePlumber.

## Without either

OST notices that PipeWire's gateway can't see its calls, logs why (no
policy, ModemManager holding the name, or WirePlumber not looking) and
shows nothing, as Teams shows nothing where the platform has no call
control. The headset's call button then does nothing in OST calls. Mute
keeps working either way: the headset's microphone gain going to 0 and back
mutes and unmutes the call, and OST's own mute sets that gain to 0.
