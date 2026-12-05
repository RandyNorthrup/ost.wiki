# Personal accounts

OST signs in with a **personal Microsoft account** (outlook.com,
hotmail.com, live.com and other Microsoft account addresses), the account
Teams for personal use (Teams free) signs in with, as well as with work or
school accounts. A personal account gets Teams for personal use's own app,
in its own window, next to your work accounts.

> Personal accounts are new in OST 0.4.0.

![A personal account's chat with another personal account, with the Chat, Files and Photos tabs (OST's test accounts)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/personal-chat.png)

## Adding a personal account

1. If OST isn't signed in yet, sign in with the personal account as in
   [First sign-in](First-sign-in). Otherwise select your picture ▸ **Add
   another account**.
2. On Microsoft's sign-in page, enter your personal address. Microsoft hands
   it over to the personal account's sign-in, and OST continues there with
   the same address: your password, and the code Microsoft sends you if it
   asks for one.
3. The account opens in its own window, titled with **Personal** and your
   address once you have more than one account.

You can have **one personal account** in OST on this computer, next to any
number of work or school accounts, as in Teams. A second personal account is
refused after its sign-in with Teams' dialog: "Multiple personal accounts
aren't supported in Teams yet." with **Open Teams on the web** and
**Cancel**, and OST removes what that sign-in stored.

OST keeps the personal account signed in as it does a work account (its
tokens in your keyring, renewed by itself; see
[Sign-in storage](Privacy-and-data#sign-in-storage)). If Microsoft stops
accepting the renewal, OST shows the sign-in page again.

### Switching and signing out

- Your picture's menu in the personal window has **Personal**, **My
  Microsoft account**, your status and status message, the other accounts
  (**Switch to account** brings that account's window forward) and **Sign
  out**. It has no Pause notifications or work location, as in Teams.
- **Activity in other accounts and orgs** at the bottom of the app bar
  shows the other accounts' unread activity. In the personal window it's
  Teams for personal use's simpler flyout: each other account with
  **Switch** and a pin, then the kinds of activity waiting.
- **Sign out** signs out of that account only: its window closes and its
  sign-in, settings and web data are removed. Your other accounts stay
  signed in.
- **Settings ▸ Accounts and orgs** lists every account; the personal one
  shows "Personal" under its address.

![A personal account's profile menu: Personal, Sign out, My Microsoft account, status and status message](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/personal-menu.png)

### The terminal client

`teams-cli login --personal` signs a personal account in with a device code,
as Teams' own app for personal accounts does. Use its own profile
(`OST_PROFILE=<name>`): OST keeps personal and work profiles apart. See
[[Terminal client|Terminal-client]].

## What a personal account has

The app bar is Teams for personal use's: **Chat**, **Meet**, **People**,
**Copilot**, **Communities**, **Calendar** and **Activity**, with
**Upgrade** (the diamond) above the other-accounts button. It has no app
menus, Store or View more apps. Work features (teams and channels, Files,
the Calls app, the Apps store, Teams Premium) don't show, as in Teams.

### Chat

- Teams for personal use's chat list, with the **Unread**, **Meeting chats**
  and **Unmuted** filters, and **Requests** above Favorites.
- Reading, sending, editing, deleting and reactions in 1:1 and group
  chats.
- **New chat** finds people by name, email address or phone number, and
  makes the chat as Teams does (the person is added to your contacts).
- **Requests**: chats from people who aren't your contacts yet, listed as
  Teams for personal use lists them (a request shows under Chats too only
  once you accepted it). Open one to preview the messages, then **Accept**
  or **Block**. In a window narrower than 1,024 pixels the Requests pane
  takes the list's place. Empty views show Teams for personal use's
  pictures.
- A new chat the service refuses keeps your message with "Failed to send."
  and **Retry** or **Delete**. Link previews fit their bubble, also in
  your own notes chat.
- Work users in a chat show their address under the name and Teams' banner
  that they're part of an external organization.
- Polls, tasks, location sharing and SMS, which Microsoft retired for
  personal accounts, aren't shown.
- Messages, typing, Seen and reactions arrive as they happen, with Teams'
  banners for new messages.

### Files and photos

- **Attach files** uploads to your OneDrive's *Microsoft Teams Chat Files*
  folder and shares it with a link anyone can edit, as Teams for personal
  use does ("Anyone with the link can edit" on the file in the box). Attach
  cloud files picks from your OneDrive (My files, Recent, Photos, Shared).
- **Attach media** sends pictures, shown in the chat as pictures.
- A received file is a chip: click it to open it in the browser, or ···
  for **Open in Browser**, **Download** and **Copy link**. Pictures open in
  the picture viewer.
- A video shows OneDrive's player, as in Teams for personal use: its poster
  with play in the middle and **Open in browser**; play opens it in OST's
  media player.
- When you attach a file whose name is already in your *Microsoft Teams
  Chat Files*, a yellow banner offers **Reshare older file instead** (point
  at "in a Teams chat." for the older file's last change); otherwise OST
  uploads a copy.
- Each chat has **Chat**, **Files** and **Photos** tabs: Files lists every
  file shared there, Photos the pictures by day. The Files tab's
  **Upload** offers **Attach cloud files** and **Upload from this device**;
  each file goes as its own message, and a name that's taken asks "This
  file already exists" with **Upload a copy** or **Replace**.
- When your OneDrive is full, the compose box says "Attachment storage is
  full", with **Manage** and **Get more storage**.

![Attach cloud files: the OneDrive picker at My files ▸ Microsoft Teams Chat Files](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/personal-files.png)

### People and contacts

- **People** lists your contacts (**All contacts**, **Active now**) with
  their presence, **Chat**, **Call** and ··· (**Block**, **Delete**), and
  **Find a contact**.
- **Invite to Teams** copies your invitation link.
- **Settings ▸ People ▸ Blocked users** lists who you've blocked, with
  **Unblock** and **Delete**.
- Profile cards of personal-account people show their picture, presence and
  the contact details they share ("… contact details are hidden in Teams."
  otherwise), with **Block contact** and **Report a concern** (pick a
  reason and **Send**; Microsoft's thank-you follows). A work user's card
  shows **External**, that the account is managed by their organization,
  and "Status unknown".
- **People ▸ Your profile ▸ ···**: **Edit name** (Teams for personal use's
  dialog, which sends you to your Microsoft account's profile page) and
  **Change profile picture** (**Upload** a PNG or JPEG up to 4 MB, or
  **Remove**); your new picture shows everywhere in OST at once.
- Contacts who aren't on Teams (synced from your phone or Outlook) are
  listed without presence, with **Invite**.
- **Settings ▸ People ▸ Synced contacts**: **From your mobile device** (a QR
  code and **Copy Link** to sync your phone's contacts, with when it
  expires and **Refresh**), **Outlook accounts** (**Sync**, or **Already
  synced** with **Remove**), and notes on exporting and on Google and Skype
  contacts.

![The People app of a personal account: All contacts with presence, Chat, Call and ···, and Invite to Teams](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/personal-people.png)

### Presence and status

Set your status and status message from your picture, as with a work
account (the message is plain text, up to 280 characters). Your contacts
see them, and their presence shows in the chat list, chat headers, profile
cards and People.

### Meet and calendar

- **Meet** lists your meeting links, each with **Join** and **Share link**,
  and has **Create a meeting link**, **Join with a meeting ID** and
  **Schedule a meeting**. **Calls** is Teams for personal use's *Recent
  calls*: your 1:1 calls, newest first, each with the person, whether you
  called or they did and for how long (or "Missed call"), the time or date,
  **Call**, and ··· (**Chat**, **Block user**, **Remove from view**). Group
  calls and meetings aren't listed, as in Teams.
- **Calendar** shows your Outlook.com calendar (meetings you're invited to
  arrive as Outlook.com puts them on it), with **Join with an ID**,
  **Meet now** and **New meeting**. The new meeting form says what your plan
  allows ("With your current Teams plan, you get up to 60 minutes per
  meeting with up to 100 participants."). It has no Show as, Category,
  optional attendees or Online meeting switch, as in Teams.
- **Meeting options** on the new meeting form makes the meeting and opens
  its options, as Teams for personal use does: **Who can bypass the
  lobby?** and **Who can present**. The options that need Microsoft 365
  (meeting chat, microphones, cameras and reactions) carry a diamond and
  can't be changed, under an **Unlock all meeting options** banner.
  **Save** books the meeting the options were set on.
- **A meeting's card and page** are Teams for personal use's: the card has
  **My calendar**, **Join** and **Edit**; the page a read view with
  **Edit** (then **Save**, and **Meeting options**), **Share meeting
  invite**, **Cancel meeting** and **Participants**.
- **Invitations**: an invitee's card has **RSVP ▾** (**Accept**,
  **Tentative**, **Decline**), the location and the meeting link with
  **Copy link**, **Open meeting chat** and the organizer; the card stays
  open after Accept or Tentative and shows your answer, and **Decline**
  takes the meeting off your calendar. The page has **Join**, **RSVP**,
  **Open meeting chat** and **Share**. A canceled meeting is struck
  through, with **Remove from calendar**. Your answer goes through Teams
  for personal use's service, as Teams sends it.
- Opening a meeting link in a personal window shows the pre-join with your
  account's card and **Change**.
- `https://teams.live.com/meet/…` links open in OST. In a work account's
  window they go to the personal account's window; see
  [Meeting links](Meeting-links#what-each-link-opens).

![The Meet app: Create a meeting link, Join with a meeting ID, Schedule a meeting and Calls](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/personal-meet.png)

### Calls and meetings

- Audio and video calls from a 1:1 chat, from **Call** in People or in
  Meet ▸ Calls; incoming calls ring as with a work account.
- In a group chat, **Audio call** calls everyone in it, and **Meet now**
  starts a meeting in the chat. A group call has the meeting bar (Raise and
  React). When the service refuses a group chat's call (it does so in Teams
  for personal use too, for example for every later call in a two-person
  group chat), OST shows Teams' "Sorry, we couldn't connect you." with
  **Try again** and **Dismiss**.
- Meetings: Meet now, meeting links and scheduled meetings, with the lobby,
  and guests who join from a link.
- The call bar is Teams for personal use's: **Record** (with the diamond),
  Chat, People, Raise, React, View and More, the camera, microphone and
  Share, and Leave (a 1:1 call has no Raise or React). Recording needs
  Microsoft 365: **Record** opens **Settings ▸ Plans and upgrades** with
  the Microsoft 365 offer. Features
  Teams doesn't offer personal accounts (breakout rooms, Whiteboard,
  avatars, meeting apps, Rooms) aren't there.

See [Meetings](Meetings) and [Meeting controls](Meeting-controls) for the
meeting window itself.

### Activity

Activity shows Teams for personal use's feed (reactions to your messages,
missed calls and the rest), live, with its badge.

### Settings, Copilot and plans

- **Settings** has Teams for personal use's pages: General, Appearance,
  Chats, Notifications and activity, Accounts and orgs, Privacy,
  Accessibility, Devices, People, Files and links, Plans and upgrades and
  Teams Insider. What Teams keeps for your account is saved there, so it
  matches Teams on your other devices.
- **Privacy** has the personal options: who can add you to group chats,
  who can call you, how people can find you (by name or email), what your
  profile card shows, and experiences that analyze your content.
- **Plans and upgrades** (also **Upgrade** on the app bar) shows your plan
  and the Microsoft 365 plans; buying opens Microsoft's page in your
  browser. **Verify subscription** reads your plan again.
- **Copilot** shows Teams' Copilot page (without a Microsoft 365 plan, its
  offer). **Communities**
  shows Microsoft's notice that Communities is retiring; creating a
  community starts a group chat instead, as in Teams.

![Settings ▸ Plans and upgrades for a free account: the Microsoft 365 plan next to your free benefits](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/personal-plans.png)

## Work accounts and personal-account people

In a work account, chats with people who use personal accounts work as in
Teams, when your organization allows chat with them:

- Their name and picture, with **External**, the "outside your org" banner,
  and "Replying to external participants." in the compose box.
- Their chat requests: "… wants to chat with you", with a preview,
  **Accept** and **Block**.
- New chat finds them by email when Microsoft's search returns their address
  (it depends on their privacy setting); OST then starts the chat as Teams
  does. If the address isn't found, OST doesn't invite them as a guest,
  where Teams does (see [Differences from Teams](Differences-from-Teams)).
- Calls, screen sharing and attachments are off in these chats, as in Teams.

![A work account's chat with a personal-account person: External, the outside-your-org banner and Replying to external participants](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-external-personal.png)

## Limits

- **One personal account** in OST on this computer, as in Teams.
- **No calls between personal and work accounts**, as in Teams: in a chat
  between them (from either side) the call buttons say "Calling isn't
  available in this chat." Calls are also off in chats with more than 20
  people. In a chat with work users, a personal account can share files
  only in chats it started.
- **The free plan's limits**: meetings for up to 100 people and 60 minutes
  (OST shows this on the new meeting form; in our tests Teams didn't end a
  free meeting at 60 minutes, and OST doesn't either), recording only with
  a Microsoft 365 subscription (**Record** opens Plans and upgrades), the
  premium meeting options locked, and 5 GB of
  OneDrive storage for what you share. OST reads the meeting limits from
  your account's plan, so a Microsoft 365 Personal or Family plan shows its
  own.

### Not in OST yet

These parts of Teams for personal use are still missing or different:

- Recording: **Record** always opens Plans and upgrades, even with a
  Microsoft 365 subscription. Building it needs a subscribed test account.
- Not checked against Teams, because the test accounts can't show them:
  - the limit on calls from chats with more than 20 people (it takes 21
    accounts);
  - what Microsoft 365 subscribers get. OST follows Teams' code for both.
- From a work account, starting a chat with a personal account by email
  hasn't been checked end to end. Microsoft's search doesn't return our
  personal test accounts' addresses.

Anything else that differs from Teams for personal use is a bug: please
[report it](https://github.com/RandyNorthrup/ost/issues/new?template=report-a-problem.yml).
