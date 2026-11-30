# Meetings

OST joins Teams meetings with its own media engine, with Teams' pre-join
screen, lobby, meeting window and controls. For the toolbar and its menus
see [Meeting controls](Meeting-controls); for calls see
[Calls and voicemail](Calls-and-voicemail).

![A meeting with video and a raised hand](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting.png)

## Joining

- Select **Join** on a meeting in [Calendar](Calendar) (its card, or the
  Meeting started bar), in the meeting's chat, or on its "meeting started"
  banner. A channel meeting's post has **Join** too.
- **Join with an ID** (Calendar ▸ Meet now ▾) joins with a **Meeting ID**
  and **Meeting passcode**. A meeting that holds you in the lobby works
  too: you wait there, and once you're let in the meeting's chat and title
  appear, as in Teams.
- Open a meeting link: a link in a chat, `ost-desktop '<link>'` or an
  `msteams:` link opens its pre-join screen in OST (see
  [Meeting links](Meeting-links)).

### The pre-join screen

Teams' pre-join screen ("Meeting join | *title*") shows your camera
preview and lets you set up before **Join now**:

- **Camera** on or off, and **Effects and avatars** (the quick picker of
  backgrounds, filters and avatars; see
  [Video effects and clips](Video-effects-and-clips)). With the camera on,
  **Join now** hands the preview's camera to the call, so it stays on
  without "Device or resource busy". The cameras listed are those in
  [Devices](Devices#video).
- **Microphone** on or off. The device rows under the preview open Teams'
  pickers: the **camera** (**Open video options**), the **microphone**
  and the **speaker** (each a flyout of your devices with the one in use
  checked, "Default microphone" / "Default speaker" first). When the
  device you saved isn't connected, the row names the one OST uses
  instead.
- **Need help?** ▸ **Test mic and speaker** opens Teams' **Test Speakers
  and Microphones**: it plays Teams' test sound on each speaker ("Do you
  hear the test sound?" **Yes, I can hear it** / **No, try next
  speaker**), then records you and plays it back on each microphone
  ("Speak and pause. Do you hear the playback?"), and ends with a summary
  ("Your audio is ready for the meeting", or what didn't work with **Test
  speakers again** / **Test mics again**).
- The audio choice: **Computer audio**, **Phone audio** ("We'll give you a
  number to call after you join, or we can call you."), **Room audio**
  (rooms in your organization, rooms **Nearby** over Bluetooth, and
  connected room devices; see [Room mode](Room-mode#using-a-room-from-ost))
  or **Don't use audio**.
- Organizers and presenters of events get **Join as Organizer**, **Join as
  Presenter** and **Preview as Attendee** in **More join options**.

![The pre-join screen](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/prejoin.png)

![The pre-join screen with its device rows and Test mic and speaker](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-prejoin.png)

![The microphone picker](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-prejoin-mic.png)

![The speaker picker](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-prejoin-speaker.png)

![The camera picker](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-prejoin-camera.png)

![Test Speakers and Microphones: the speaker step](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-audio-test-speaker.png)

![Test Speakers and Microphones: the microphone step](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-audio-test-mic.png)

![Test Speakers and Microphones: the summary](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-audio-test-summary.png)

**Phone audio**: after you join, the **Meeting audio** dialog offers **Call
me** (enter your number and OST has the meeting call your phone) or **Dial
in manually** with the meeting's numbers (Toll and Toll-Free, **Get local
numbers**) and the conference ID. Your organization needs Audio
Conferencing for this.

![Meeting audio dialog (Call me / Dial in manually) after joining with Phone audio](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-phone-audio.png)

## The lobby

- If the organizer holds you in the lobby, OST waits there ("Hi, *name*.
  Someone will let you in shortly.") until someone lets you in.
- **Lobby chat**: people waiting can chat with the organizers ("Only
  organizers and people in the lobby can view these messages.").
- Organizers see the **Waiting in the lobby** toast with **Admit**,
  **Deny** and **View Lobby**; People lists **Waiting in lobby** with
  **Admit all**. **Mute these notifications** silences lobby toasts for
  the rest of the meeting. Organizers can **Send message to lobby
  participants**: the meeting chat's **Lobby** tab ("2 waiting") is a chat
  only organizers and the people waiting see. People waiting get the
  messages sent while they wait in a **Lobby** pane beside the waiting
  screen (**Lobby chat** reopens it), from "Meeting Organizer"; they can
  read them but not reply, as in Teams.
- An external bot that the join shield flags shows as **Unverified** under
  **Suspected threats**; **Admit** asks **Admit this unverified bot?**
  ("External bots might record or transcribe your meeting…"), with **This
  isn't a bot**.

![OST Test 2 waiting in the lobby of ost-test1's meeting ("Someone will let you in shortly")](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-lobby.png)

![Organizer's Waiting in the lobby toast with Admit / Deny / View Lobby](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-lobby-toast.png)

![The organizer's meeting chat on its Lobby tab, with a message sent to the two people waiting](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-lobby-organizer.png)

![The waiting screen with the organizer's message in the Lobby pane](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-lobby-chat.png)

### Meet now

**Meet now** (Calendar, a channel or a group chat) starts a meeting with
only you in it. Its pre-join offers **Phone audio** too, from the meeting's
dial-in. Once you're in alone, the stage says "Invite people to join you"
and Teams' dialog of the same name opens: **Copy meeting link**, **Add
participants** and **Share via default email**.

![Meet now: Invite people to join you](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-meetnow-invite.png)

## In the meeting

- **The stage**: a gallery of video tiles (names, mute state, raised
  hands, speaking outline) with your self view, or a speaker or content
  layout (see [Meeting controls ▸ View](Meeting-controls#view)).
- **Chat**: the meeting chat beside the stage, headed **Meeting chat**,
  with the meeting's tabs (**Q&A** where the organizer added it,
  **Breakout Rooms**, **Meeting Whiteboard**, apps). The chat pane always
  opens on this meeting's own chat. Its header has:
  - **Add a chat as a tab**: pick someone in the meeting (**Select a
    participant**) and your private 1:1 or group chat with them opens as
    a tab beside the meeting chat ("Only people in this chat can see the
    messages").
  - **Open in new window**: the meeting chat in its own window.
  - **More meeting chat options**: **Allow chat tabs** (organizers: lets
    people open private chats as tabs; "Private meeting chats turned
    on/off"), **Close this tab** and **Close all tabs**.
  - For organizers with people waiting, a **Lobby** tab (see
    [The lobby](#the-lobby)).
- **Meeting info** (More ▸ Meeting info): the join link (**Copy join
  info**), dial-in numbers and conference ID.
- **Alerts** in the call window: someone joined or left, the recording
  started, you're the only one here, and others, as Teams shows them.
- **"You've been muted"**: when an organizer mutes you (**Mute
  participant**, or **Mute all**), a callout says so, with **Unmute**. If
  you join while **Mute all** is in force, you join muted with the same
  callout.
- **Q&A**: in any meeting with Q&A turned on (Meeting options), the bar
  shows **Q&A** after **Chat**, also for people let in from the lobby. It
  opens Teams' Q&A (Viva Engage) in the side pane: ask a question or
  start a discussion, upvote and reply; organizers can mark a best answer.
- **"You're muted"**: when OST hears you speaking while your mic is off
  (Settings ▸ Accessibility ▸ Muted notification).

![The meeting chat during a meeting](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-chat-pane.png)

![Meeting info pane (join link, dial-in)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-info.png)

![An in-call alert in the call window (someone joined, recording started)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-alert.png)

!["You're muted" notice in a meeting while speaking with the mic off](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/a11y-muted.png)

!["You've been muted" callout after the organizer muted OST Test 3](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-muted-by.png)

![The Q&A side pane in a meeting](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-qna.png)

![The meeting chat pane: Meeting chat with Add a chat as a tab, Open in new window and More meeting chat options](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-chat-header.png)

![More meeting chat options: Allow chat tabs](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-chat-options.png)

![Add a chat as a tab: Select a participant](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-chat-as-tab.png)

## Leaving

- **Leave** (Ctrl+Shift+H) leaves the meeting. Its **▾** has **Leave on all
  my devices** and, for organizers, **End meeting** (ends it for everyone,
  after asking).
- If you're denied entry, not let in in time, or removed, OST shows Teams'
  call-ended screen ("Sorry, but you were denied access to the meeting.",
  "Sorry, no one has responded to your request to join.", "Removed from
  the meeting") with **Rejoin** or **Dismiss**.

![Leave ▾](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-leave.png)

![A call-ended screen (denied / not admitted in time / removed) with Rejoin](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/meeting-ended.png)

## Related pages

- [Meeting controls](Meeting-controls): the toolbar, People, View, More,
  organizer controls, timer, call health.
- [Sharing and presenting](Sharing-and-presenting)
- [Captions and transcripts](Captions-and-transcripts)
- [Breakout rooms](Breakout-rooms)
- [Town halls and webinars](Town-halls-and-webinars)
- [Meeting recaps](Meeting-recaps)
- [Video effects and clips](Video-effects-and-clips)
- [Loop, Notes and Whiteboard](Loop-Notes-and-Whiteboard#meeting-notes)
