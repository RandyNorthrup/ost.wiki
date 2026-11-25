# Devices

OST uses PipeWire for audio and V4L2 for cameras. Pick devices in
**Settings ▸ Devices** (see [Settings](Settings#devices)), on the pre-join
screen, or during a call.

![Settings ▸ Devices](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/settings-devices.png)

## Audio

- **Speaker** and **Microphone**: every PipeWire output and input, with
  **Default** following your desktop's choice. Each has a live meter, and
  **Make a test call** tries them (see
  [Calls and voicemail](Calls-and-voicemail#test-call)).
- **During a call**: **Mic ▾** in the toolbar, or **More ▸ Settings ▸ Audio
  settings**, switches the speaker and microphone without leaving the
  call.
- **Noise suppression**: OST's audio pipeline does echo cancellation, noise
  suppression and gain control, as Teams' does. **Background noise only**
  removes background noise; **Voice isolation** (with a voice profile, see
  [Settings ▸ Recognition](Settings#recognition)) also fades other voices,
  so only yours is heard. OST uses an open speaker model in place of Teams'
  Windows-only one, downloaded on first use and checked against a pinned
  hash. In a meeting with others nearby (a room), Teams turns voice
  isolation off, and so does OST. The in-call Audio settings also have
  **Enable echo cancellation** and **High fidelity music mode**.
- **Spatial audio**: with stereo output and two or more others in a
  meeting, each voice comes from the person's tile on your screen, even
  when several talk at once. It's off by default, not for Bluetooth or 1:1
  calls, and switches on or off mid-meeting.
- `OST_MIC_DEVICE` and `OST_SPEAKER_DEVICE` pick this instance's devices
  from the environment (see [Configuration](Configuration#environment-variables)).

![Settings ▸ Devices with Spatial audio enabled (stereo output)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/devices-spatial.png)

## Video

- **Camera** with its **Preview**. A camera another app holds can't be
  opened; close the other app. `OST_CAMERA_DEVICE=/dev/videoN` picks this
  instance's camera.
- **Automatically adjust camera controls** drives the camera's own
  automatic exposure, white balance, focus and gain (V4L2). Turned off,
  **Open camera settings** opens OST's **Camera settings** dialog: sliders
  and **Auto** boxes for the controls the camera offers, and **Restore
  defaults**.

## Headsets and phones

- **USB headset buttons**: OST reads the headset's telephony buttons and
  lights as Teams does. Known headsets answer (off-hook), hang up
  (on-hook), reject and mute; unknown vendors get mute, or full call
  control when the headset says it's a headset. **Settings ▸ Devices ▸
  Audio device button controls ▸ Sync audio device buttons when in use on
  this app** keeps them working while OST is in use.
- **Transfer controls to this app**: when another app (or another OST
  window) has the headset's buttons, this takes them over.
- **Bluetooth headsets**: see [Bluetooth headsets](Bluetooth-headsets).
- **Better Together**: a Teams phone (desk phone) nearby can pair with OST.
  The phone's request shows Teams' "Connection request"; once paired it
  shows in **Settings ▸ Devices ▸ Manage devices** with **Disconnect**.

## Room devices

A USB speakerphone or room audio system plugged in shows on the pre-join
screen under **Room audio ▸ Connected room devices** ("We've detected a
room device."); picking it switches the speaker, microphone and its camera.
In the call OST shows "Connected to a room device". With **Automatically
activate meeting room mode when in a meeting** on, a room display gets a
shared display window with only the meeting content ("Your gallery appears
on the display. Controls and private data stay on this device."). See
[Room mode](Room-mode#using-a-room-from-ost).
