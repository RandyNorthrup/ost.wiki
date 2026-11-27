# Calls and voicemail

OST makes and receives Teams calls with its own media engine: audio
(Opus, with noise suppression and voice isolation), video (H.264) and
screen sharing, encrypted (SRTP) as Teams' are. For meetings, see
[Meetings](Meetings).

## The Calls app

**Calls** in the app bar:

- **History**: your calls with **All**, **Missed**, **Incoming** and
  **Outgoing** filters; each with **Call** and **Chat**.
- **Speed dial**: people you call often (**Add people to speed dial for
  quick access**, **Remove from speed dial**), and **View contacts**.
- **Dial pad**: type a name or a phone number and **Call**. Calling phone
  numbers needs Teams Phone in your organization.
- **More calls options (···)**: **Pick up a parked call** (**Enter park
  code**, **Pick up**).

![The Calls app](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls.png)

![Pick up a parked call](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-unpark.png)

## 1:1 and group calls

- **Start a call**: **Video call** or **Audio call** in a chat's header
  (Alt+Shift+A for audio), the profile card, the Calls app, or
  `teams-cli call-test`. In a group chat, **Meet now** or **Audio call**
  rings everyone in it (up to 20 people).
- **Outgoing**: OST shows Teams' calling screen ("Calling…") until the
  other person answers.
- **Incoming**: Teams' call toast, "*Name* is calling you", with **Accept
  with video** (Ctrl+Shift+A), **Accept with audio** (Ctrl+Shift+S) and
  **Decline call** (Ctrl+Shift+D), ringing with your Teams ringtone.
  **Settings ▸ Calls ▸ Viewing incoming calls ▸ Small window** shows the
  compact banner instead.
- **The call window**: the other person's video (or picture) with your
  self view, and Teams' call controls: **Chat**, **People**, **React**,
  **View**, **More**, **Camera**, **Mic**, **Share** and **Leave** (see
  [Meeting controls](Meeting-controls)).
- **Minimized**: when you minimize the call or meeting window, a compact
  call view floats at the bottom right of the screen, on top of other
  windows, with the video tiles and **Mute mic**, **Turn camera on**,
  **Share**, **Raise**, **React**, **People**, **Leave**, and the title bar's
  **Minimize** (puts it away until the call window shows again) and
  **Maximize meeting window**. Drag it by its title bar. It works on
  Wayland (KWin, Hyprland and other desktops with a layer shell; an
  ordinary window on GNOME) and on X11. A covered call window that isn't
  minimized gets no compact view, as in Teams.

![The calling screen](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-outgoing.png)

![The incoming call toast](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-incoming.png)

![A 1:1 call with video](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-1to1.png)

![A group call started from a group chat (three people)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-group.png)

![The compact incoming call banner (Size Compact / Small window)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/notif-call-compact.png)

![The compact call view of a minimized meeting window](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-compact.png)

## Hold, transfer, park, consult and merge

In a 1:1 call, from **More (···)**:

- **Hold** puts the other person on hold; they hear Teams' hold music.
  **Resume** brings them back.
- **Transfer**: pick someone and the call goes to them.
- **Consult then transfer**: puts the caller on hold and calls (or chats
  with) the person first; then **Transfer** or **Resume**. **Merge calls**
  joins the held call and the consult call into one group call.
- **Park**: parks the call and shows a park code; anyone in your
  organization can pick it up with **Pick up a parked call**.
- **Dial pad**: sends tones, for menus that ask you to press a number.
- **Add people**: invite someone to the call; it becomes a group call.

![A call on hold](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-hold.png)

![Consult then transfer: the held call and the consult call with Transfer / Resume](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-consult.png)

![The dial pad open in a call](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-dialpad.png)

![Merge calls offered with a held and an active call](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-merge.png)

![A parked call's park code dialog](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-park.png)

![Transfer picker in a 1:1 call](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-transfer.png)

## End-to-end encryption

With **Settings ▸ Privacy ▸ End-to-end encrypted calls** on for both
people (where your organization lets you choose), a 1:1 call is end-to-end
encrypted. The call window shows the encryption shield; select it for the
verification numbers, the same ones Teams shows, to compare with the other
person. Recording and transcription aren't available in these calls.

![End-to-end encrypted 1:1 call with the shield and verification numbers open](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-e2ee.png)

## Voicemail

- **New voicemail** shows in [Activity](Activity) with the voicemail icon;
  select it for the message. OST's Calls app doesn't list voicemails in
  its history yet.
- **Record a custom greeting** (Settings ▸ Calls ▸ Voicemail) calls your own
  voicemail, as Teams does; the call window shows only **Mic**, the **Dial
  pad**, **More** and **Leave**, and the voicemail system guides you.
- **Write a custom greeting** sets a text-to-speech greeting instead.
- **Choose what happens when the call is redirected to voicemail**: the
  rules that transfer the caller ask whom to transfer to (a person or an
  external number).

See [Settings ▸ Calls](Settings#calls) for call forwarding, call groups,
delegates and ringtones.

![Record a greeting call window (Mic, dial pad, More, Leave) to own voicemail](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-greeting.png)

![Voicemail answer rule with the transfer target picker (Type a name or number)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-vm-transfer.png)

## Intelligent call delegation

Where your organization licenses it, **Settings ▸ Calls ▸ Intelligent call
delegation** sets up an AI delegate that answers, routes and filters calls
for you:

- **Call handling**: **Choose how external calls are handled** and
  **internal calls** (**Automatically answer calls** or **Let calls ring me
  first**), and **VIPs** whose calls always come straight to you.
- **Personalization**: **Voice and greeting** (the default language and
  **Customize greeting message**), and **Custom instructions** for calls,
  conversations, follow-ups and spam, from your own text or a prompt, with
  @mentions of people to transfer to.
- **Skills**: **Follow-ups** (**Enable scheduling follow-ups**, how long,
  how soon and how far ahead, **Define available hours** with work hours or
  custom hours), **Prevent suspected spam calls from disturbing you**, and
  **Save transcriptions and recordings for all screened calls**.
- **Notifications**: **Display banner for answered calls**.
- **Make a test call** tries the delegate.

![Settings ▸ Calls › Intelligent call delegation main page](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-delegation.png)

![Intelligent call delegation › Follow-ups with Use custom hours](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-delegation-followups.png)

![Intelligent call delegation › Custom instructions with an @mention pill](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-delegation-instructions.png)

![Intelligent call delegation › Voice and greeting](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-delegation-voice.png)

## Test call

**Settings ▸ Devices ▸ Make a test call** calls Teams' echo service: record
a short message, hear it played back, and see the report (microphone,
speaker, camera and network, each **Connected** or not), with **Show Device
Settings** to change devices on the spot.

![Test call report after the echo call (Show Device Settings)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-test-call.png)

## Call quality survey

With **Settings ▸ Privacy ▸ Ask me about call quality after calls** on,
OST sometimes asks "How was the call quality?" after a call. See
[Help and feedback](Help-and-feedback#feedback-from-other-places).

![How was the call quality? survey after a call, Had issues page with reasons](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/feedback-call-quality.png)
