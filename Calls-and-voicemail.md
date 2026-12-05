# Calls and voicemail

OST makes and receives Teams calls with its own media engine: audio
(Opus, with noise suppression and voice isolation), video (H.264) and
screen sharing, encrypted (SRTP) as Teams' are. For meetings, see
[Meetings](Meetings).

## The Calls app

**Calls** in the app bar is Teams' Calls app: the dial pad and its
controls on the left, your call history on the right, and speed dial.

### Dial pad

- **Type a name or number** finds people as you type; pick one, or type a
  phone number, and **Call**. The 12-key keypad types too (hold **0** for
  **+**); with the keypad focused, the arrow keys move between keys and
  Enter or Spacebar presses one. A typed number is dialed as your
  organization's dial plan normalizes it. Calling phone numbers needs
  Teams Phone; without it the box finds people only ("Type a name").
  Calls to phone numbers haven't been proven in OST yet. The dial-out
  reaches Microsoft, but our test account's phone number is still waiting
  on Microsoft's identity check. Dialing a number into a call from its
  **People** pane isn't built yet.
- **Forwarding ▾** (under the keypad) is Teams' quick forwarding menu:
  **Don't forward**, **Forward to voicemail**, your call group or
  delegates, the numbers and people you forward to most, and **More
  Settings** (Settings ▸ Calls). It says what's set now ("Forward to
  …"). It is hidden while intelligent call delegation answers your
  calls, and absent where your organization doesn't allow forwarding.
- **Audio device ▾**: your computer's audio devices as Teams lists them
  (the built-in one is **PC Mic and Speakers**, and each headset or
  speakerphone with both a microphone and a speaker), **Custom Setup**
  (different devices for each), and **Device settings** (Settings ▸
  Devices).
- **Parked calls** (where your organization allows call park): **Enter
  park code** and **Pick up** a call someone parked.

![The Calls app: dial pad, history and speed dial](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-app.png)

![A number typed on the dial pad, Call enabled](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-dialpad-typed.png)

![The Forwarding quick menu under the dial pad](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-forwarding-menu.png)

![The audio device menu: PC Mic and Speakers, Custom Setup, Device settings](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-audio-devices.png)

![Parked calls: Pick up a parked call](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-parked.png)

### Intelligent call delegation

Where your organization offers it (a Microsoft 365 Copilot license and the
calling policy), a banner above the history shows **Intelligent call
delegation** with its state (**Active**, **Inactive** or **Requires
setup**). Selecting it opens Teams' setup pane: **Set up intelligent call
delegation** with what it does (handle calls and schedule follow-ups, know
who's calling and why, filter spam, a summary of every call) with **Get
started** or **Enable now**, then **Voice** (**What language should I speak?**), **Exemptions** (**Set up
VIPs to bypass intelligent call delegation**: people whose calls always
reach you) and **Review settings** (how external and internal calls are
handled: **Automatically answer calls** or **Let calls ring me first**,
**Follow-ups** with **Manage**, **Display banner for answered calls**),
and a summary with **Enable and make a test call** or **Enable and complete
setup**. Once it's on, the pane shows "Intelligent call delegation is
active", a switch to turn it off and **More settings** (Settings ▸ Calls ▸
Intelligent call delegation, see below).

![Set up intelligent call delegation, opened from the Calls app's banner](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-delegation-pane-setup.png)

![Intelligent call delegation setup: Voice](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-delegation-pane-voice.png)

![Intelligent call delegation setup: Exemptions (VIPs)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-delegation-pane-vips.png)

![Intelligent call delegation setup: Review settings](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-delegation-pane-review.png)

### History

- **History** lists your calls as Teams does: each row has the person (or a
  group call's chat name), the kind of call (**Incoming**, **Outgoing**,
  **Missed incoming**, **Transferred by …**, **Answered by you**), the date
  or time and how long it lasted. Missed calls you haven't seen are bold
  with a dot. Outgoing calls that reached nobody aren't listed, as in
  Teams.
- The type pill (**All ▾**) switches between **All**, **Missed**,
  **Incoming**, **Outgoing** and **Voicemail**. The funnel opens **Filter
  by name or number**, with the type as a chip you can remove.
- Point at a row for **Call** (or **Chat** for a group call) and **More
  actions (···)**: **Call back**, **Chat**, **Remove from view**, **Add to
  speed dial**, **Add contact** and **Report call**, as the call allows.
  **Remove from view** removes it in Teams too.
- Select a row for its **Details** pane: the person's picture, name and
  title with **Call**, **Video call**, **Chat** and **Send a quick
  message**, then each call with its time, kind and length, and **Total
  call time**.
- **Report call** opens Teams' **Report a concern** for that call.

![A history row's More actions menu](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-history-menu.png)

![A call's Details pane](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-history-details.png)

![History filtered by name, with the Missed type chip](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-history-filter.png)

![Report a concern for a call](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-report.png)

### Speed dial

**Speed dial** (the button at the top right) lists the people you added
(**Add people to speed dial for quick access**; empty, it shows Teams'
picture), each with **Call**, and **Remove from speed dial**. **View
contacts** opens the People app. People can also be added from the People
app and from a history row.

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
- **Add people**: invite someone to the call; it becomes a group call
  (see below).

![A call on hold](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-hold.png)

![Consult then transfer: the held call and the consult call with Transfer / Resume](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-consult.png)

![The dial pad open in a call](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-dialpad.png)

![Merge calls offered with a held and an active call](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-merge.png)

![A parked call's park code dialog](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-park.png)

![Transfer picker in a 1:1 call](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-transfer.png)

## Adding people to a call

**People** in any call opens Teams' people picker at the top of the pane,
**Invite someone or dial a number**: type a name and pick a suggestion, and
OST rings that person into the call, as Teams does.

- A 1:1 call becomes a group call: it goes on in the group chat with
  exactly those people (an existing unnamed one, or a new one), and the
  window takes the group call's name.
- In a group chat's call, someone who isn't in the chat is added to the
  chat at the same time, with the chat's history from that moment on
  (never in a channel or a meeting's own chat).
- While they're being rung, the person shows as **Calling...** in the
  pane and on the stage; once they answer they're in the call, and if they
  decline they move to **People added to the chat**. A group call lists
  the others under **Currently in this call**.

Dialing a phone number from the pane isn't in OST yet.

## End-to-end encryption

With **Settings ▸ Privacy ▸ End-to-end encrypted calls** on for both
people (where your organization lets you choose), a 1:1 call is end-to-end
encrypted. The call window shows the encryption shield; select it for the
verification numbers, the same ones Teams shows, to compare with the other
person. Recording and transcription aren't available in these calls.

![End-to-end encrypted 1:1 call with the shield and verification numbers open](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/calls-e2ee.png)

## Voicemail

- **New voicemail** shows in [Activity](Activity) with the voicemail icon;
  selecting it opens the Calls app's history on **Voicemail**.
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
