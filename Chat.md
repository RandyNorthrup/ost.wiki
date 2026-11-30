# Chat

**Chat** in the app bar holds your 1:1 and group chats, meeting chats, your
own notes chat, and (in the combined view) your teams and channels, as in
Teams. The list is on the left and the open conversation on the right.

![A group chat with formatting, a file, reactions and a code block](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat.png)

This page covers the chat list, starting chats and the chat header. For
reading and writing messages see [Chat messages](Chat-messages); for
channels see [Teams and channels](Teams-and-channels).

## The chat list

At the top, the list's header has **New items ▾** (the pen; see [New
chat](#new-chat)), **Filter** (the funnel) and **More list options
(···)**. From the top of the list:

- **Copilot** (with a Microsoft 365 Copilot license): opens the Copilot
  app (see [Copilot](Copilot)). **Settings ▸ Chats and channels ▸ Copilot**
  hides it.
- **Quick views**, listed as Teams lists them (Drafts always; Saved,
  Followed threads and Reminders once they hold something; Mentions and
  Followed threads bold with a count while they have unread items):
  - **Mentions**: messages that @mention you, newest first.
  - **Followed threads**: the channel threads and posts you follow. Select
    one to read it beside the list, meeting posts included.
  - **Saved**: messages you saved.
  - **Drafts**: every chat and channel with an unsent draft (empty, it
    says so).
  - **Reminders**: the messages you asked to be reminded about (see
    [Remind me](Chat-messages#remind-me)), under **Due**, **Upcoming** and
    **Completed**, with a count of the ones due. Each row shows the chat or
    channel (for a channel reply, its post's subject), the sender and the
    message, with its state as a chip. Its **More options** has **Mark as
    completed**, **Edit reminder**, **Remove reminder**, **Save this
    message** / **Unsave this message**, **Go to conversation** and **Open
    in new window**.
  - **Discover**: posts from channels you're in that Teams suggests (see
    [Discover](#discover) below).
- **Requests** (when someone outside your contacts writes to you): see
  [Personal accounts](Personal-accounts#chat) and [Work accounts and
  personal-account people](Personal-accounts#work-accounts-and-personal-account-people).
- **Favorites**, with your own notes chat, "*Your name* (You)": a chat with
  yourself for notes, files and links.
- **Your own sections**, then **Chats** and **Teams and channels**.

![Quick views ▸ Mentions](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-mentions.png)

![Quick views ▸ Followed threads with a thread open](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-followed.png)

![Quick views ▸ Drafts](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-drafts.png)

![New items: New message, New channel, Join team and more](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-new-items.png)

![Chat ▸ Quick views ▸ Reminders (here with nothing due), with Due, Upcoming and Completed](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-reminders.png)

What each row shows:

- Profile photos for 1:1 chats and team pictures for teams. A group chat
  without a picture shows up to its first members in a split circle.
- A group chat without a name gets Teams' generated name: the first three
  other members by first name, then "+N" for the rest.
- Unread chats, channels and teams are bold, with a count for @mentions.
- OST lists the same chats Teams does, in the same order (most recent
  activity first): chats with no messages yet are listed, but empty 1:1
  chats, lobby chats and breakout room chats are not.

### Filters

- The filter pills **Unread**, **Channels**, **Chats** and **Meeting
  chats** (**More filters** shows them all; **Clear filters**, Ctrl+Alt+Z,
  removes them). Ctrl+Alt+U, Ctrl+Alt+C and Ctrl+Alt+A jump to Unread,
  Chats and Channels. **Settings ▸ Chats and channels ▸ Filters** hides the
  pills.
- **Filter** (Ctrl+Shift+F, or the funnel) opens Teams' filter box above
  the pills: **Filter by person, chat or channel name** (or by person or
  chat name, or channel name, as the pills narrow it). The list narrows
  as you type, with the matching words marked; **Clear filter text**
  empties it and the funnel closes it.
- **Jump to**: with teams and channels in the list, a **Jump to** bar
  above the chats takes you straight to **Teams and channels**.

![The chat list filtered by Unread, with the name filter open](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-filter.png)

![The filter box above the pills, with matches marked](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-filter-box.png)

### The list's ··· menu

**More list options (···)** at the top of the list:

- **Mark all as read** (Shift+Esc): asks first. In the combined list it is
  split into **All**, **All chats** and **All channels**.
- **Collapse all sections** (Alt+Q).
- **Customize view**: opens **Settings ▸ Chats and channels**.

![The chat list's More list options menu](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-list-menu.png)

The list is resizable: drag its right edge (280 to 400 pixels wide).

### A chat's ··· menu

Point at a chat and select **···**, or right-click it:

- **Open in new window**
- **Start reordering** (with single pointer controls on)
- **Mark as read** / **Mark as unread**
- **Manage notifications ▸** (group chats): **Select what content notifies
  you**: **All new messages** or **Mute**, and **Customize**. "Customized"
  shows when you changed its parts.
- **Move to section ▸**: Favorites, your sections, or **New section**.
- **Remove from section**
- **Mute** / **Unmute** (1:1 chats)
- **Notify when available** (1:1 chats): OST tells you when the person
  becomes available; **Turn off notifications** stops it.
- **Manage apps**, **Set workflows**, **Copy link**
- **Remove chat history** (1:1 and small chats), **Leave** (group chats of
  three or more), **Hide** / **Unhide**
- **Report a concern** (meeting chats)

![A chat's ··· menu](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-item-menu.png)

![Manage notifications for a group chat](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-notify.png)

**Hide** takes the chat out of the list until someone posts in it again.
**Leave** asks **Leave this chat?**: you can also **Remove chat history**,
which takes the chat out of your list and search (it affects only you).
The others see that you left.

![Leave this chat?](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-leave.png)

### Sections and order

- **Move to section ▸ New section** opens **Create a new section**. A
  section's own **···** has **Rename section**, **Remove section**, **Move
  Up** and **Move Down**. Sections are shared with Teams.
- Drag chats, sections, teams and channels to reorder them. With **Settings
  ▸ Accessibility ▸ Turn on single pointer controls**, a chat's menu has
  **Start reordering**, which moves it with the arrow keys instead.

![Create a new section](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-section.png)

![Reordering a chat with Start reordering](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-reorder.png)

![Chat ▸ Quick views ▸ Saved with a saved message](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-saved.png)

![Close-up of the chat list: group chats with split-circle member pictures, a generated name, photos, team…](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-list-avatars.png)

### Discover

**Quick views ▸ Discover** is Teams' feed of suggested posts from channels
you're in, each a channel post card with the reason Teams suggests it
("You engage with this channel", "This author is popular", "Trending" and
others), its replies and reactions:

- **Reply in thread** (with **Reply with quote**) answers the post from the
  feed; a reply you delete there leaves Teams' "This message has been
  deleted." with **Undo**.
- **Is this useful?** **Yes** or **No** (with **Tell us why**) rates a
  suggestion.
- A card's **···** has **Don't show this post**, **Don't show posts from**
  the author or the channel; the hidden card says so, with **Undo**. The
  **Settings** button lists who and what you hid (**Don't show post from**,
  **People** and **Channels**), with **Remove**.
- While Discover is open, Teams' **New updates** button appears when new
  posts arrive (checked every five minutes); it scrolls up and loads them.
- At the end: "You're all caught up". Pictures open in the picture viewer.

![Quick views ▸ Discover: suggested channel posts with Is this useful?](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-discover.png)

![A Discover card's ··· menu: Don't show this post, Don't show posts from the author or channel](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-discover-menu.png)

![Discover's New updates button](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-discover-new-updates.png)

![Discover's settings: Don't show post from](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-discover-settings.png)

## New chat

**New items ▾** (the pen at the top of the list) has **New message**
(Ctrl+N), **New message in new window**, **New channel** (Create a
channel, after picking the team), **New storyline post** (where your
organization uses Viva Engage), **Join team**, **New team**, **Join
communities** and **New section**, as your list shows them. **New message**
opens the new chat form in the conversation area: "You're starting a new
conversation".

- **To:** type names, e-mail addresses or tags; suggestions appear as you
  type. Add two or more people for a group chat, and expand the arrow to
  give it a **Group name**.
- Type the first message below and send. The compose box has the usual
  attach, formatting, emoji and delivery options (Important, Urgent).
- Adding people to an existing 1:1 starts a new group chat; adding to a
  group chat asks how much history to include (**Don't include chat
  history**, **Include history from the past number of days**, **Include
  all chat history**).

![The new chat form](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-new.png)

## The chat header

![A 1:1 chat header: Video call, tabs, Find, details](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-header.png)

- **Calls**: a 1:1 chat has **Video call** with **Audio call** in its
  split button. A group chat has **Meet now ▾** (start a meeting in the
  chat, or schedule one). While a call runs in a group chat, the header
  shows the people in it and **Join**.
- **People**: the roster count (**View and add participants**) opens the
  participants flyout: everyone in the chat, **Add people**, and **Remove**
  on others in a group chat.
- **Rename**: select the pencil next to a group chat's name (**Name group
  chat**).
- **Tabs**, as Teams lists them: a group chat has **Chat**, **Shared**,
  **Notes** and **Recap**; a 1:1 chat also has **Storyline**; your notes
  chat has Chat, Shared, Notes and Storyline; a meeting chat has Chat,
  Shared, Recap and its meeting tabs (see [Meetings](Meetings)). Apps you
  added follow, then **+** (**Add a tab**). When the header is narrow the
  tabs collapse into a dropdown ("+N"). Alt+1 to Alt+5 select tabs.
  - **Shared** lists the files and links shared in the chat (see
    [Files](Files#files-in-chats-and-channels)).
  - **Notes** is the chat's Loop page (see
    [Loop, Notes and Whiteboard](Loop-Notes-and-Whiteboard)).
  - **Recap** holds meeting recaps (see [Meeting recaps](Meeting-recaps)).
  - **Storyline** shows the person's Viva Engage storyline (yours in your
    notes chat), where your organization uses Viva Engage.
- **Find in chat** (Ctrl+F, see [Search](Search#find-in-chat)).
- **Open chat details** (Alt+P): the details pane with the people, files
  and settings of the chat.
- **Open Copilot** (Alt+C, with Copilot, see [Copilot](Copilot)).

![The participants flyout](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-participants.png)

![The Shared tab](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-shared.png)

![The details pane](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-details.png)

![The Storyline tab](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-storyline.png)

### More chat options

**More chat options (···)** at the right of the header. With Copilot,
**View Copilot history** comes first (the chat's Copilot pane with your
earlier questions; also in pop-out chats and the Chat app's own window).
What didn't fit in a narrow header follows (**Find in chat**, **In this
chat**, **Participants**, **Meeting details**), then:

- **Open in new window** (Ctrl+O)
- **Schedule meeting**, **Share screen** (Ctrl+Shift+E: calls the chat and
  shares once it connects)
- **Mark as unread**, **Move to section ▸**, **Remove from section**,
  **Mute** / **Unmute**, **Copy link**
- **Remove chat history**, or **Report a concern** in a meeting chat

![More chat options](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-more-menu.png)

![More chat options with View Copilot history first](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-more-options-copilot.png)

![View Copilot history: the chat's Copilot pane](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-copilot-history.png)

### Bots

A chat with a bot shows the bot's cards and suggested actions. When the
bot's app is on the app bar, its menu (right-click the icon) has **Block bot
conversation**, which stops the bot messaging you; **Unblock bot
conversation** undoes it (see [Apps](Apps#the-app-bar)).

![A group chat's header with the Meet now ▾ menu open and the rename pencil showing](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/chat-group-header.png)

![An app bar tile's right-click menu (Open in new window, About, Share app, Move up/down, Unpin, Customize…](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/apps-bar-menu.png)

## Pop-out chats

**Open in new window** moves a chat into its own window, with its own title
bar, header, messages and compose box, as Teams does. The main window
keeps working; close the pop-out when you're done.
