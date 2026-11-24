# Room mode

OST can run as a **Teams Rooms** device: a computer in a meeting room with
a screen, a camera and a speakerphone, signed in as the room's resource
account.

![The room's home screen (its QR code blurred here)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/room.png)

## Turning it on

Room mode is on when the signed-in account has a Teams Rooms license. To
run it with any account (for example to try it out):

```bash
ost-desktop --room
# or
OST_ROOM=1 ost-desktop
```

Use a separate profile for the room account (`OST_PROFILE=room`), see
[[Configuration]].

## What it does

- **The front-of-room home screen:** the date and time, the room's name,
  today's meetings from the room's calendar with **Join**, and a QR code
  that adds the room to a meeting from a phone.
- **Joining:** meetings join straight from the calendar, without a pre-join
  screen, as Teams Rooms does; the room joins as a room device.
- **Proximity:** the room advertises a Bluetooth beacon, so people nearby
  can add it to their meeting with Room audio ("Nearby" in their pre-join
  screen), and it accepts those invitations automatically.
- **Incoming calls** ring on the home screen.
- When a meeting ends, the room returns to the home screen on its own.
- **Cast** from a laptop running OST or Teams (Settings and more ▸ Cast)
  shows the laptop's screen or a PowerPoint Live presentation on the room.
  The room accepts nearby casts by itself and leaves a few minutes after the
  caster does, as Teams Rooms does; OST's Cast and Teams' were checked side
  by side.
- **Control Room System:** a laptop in the same meeting can control the
  room from the room's ··· menu (People or its video tile): a Room Remote
  panel with Video, Mic, Captions, Layout, volume and Disconnect room. OST
  works on both ends: as the room, and as the laptop controlling a Teams
  Room.

## Settings

| Variable | Effect |
| --- | --- |
| `OST_ROOM_AUTO_ACCEPT=disabled\|intenant\|all` | Which proximity invitations the room accepts by itself (Teams Rooms' setting; default `intenant`, people in your organization) |
| `OST_ROOM_VIDEO=0` | Join without the camera |
| `OST_BT_ADAPTER=hciN` | The Bluetooth adapter the beacon uses (default: the first) |

## Using a room from OST

On a personal computer, OST's pre-join screen offers **Room audio**: your
organization's rooms, the rooms heard nearby over Bluetooth, and USB room
devices (a speakerphone plugged in), as Teams does. **Settings ▸ Devices ▸
Manage devices** lists connected room devices and paired Teams phones
(Better Together).
