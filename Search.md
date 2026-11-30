# Search

The search box in the middle of the title bar (Ctrl+E) searches
people, chats, channels, messages and files, as Teams does. With a Copilot
license it reads **Search or ask Copilot (Ctrl+E)** and can also send your
question to Copilot.

## The search box

The search box works as Teams desktop's, with Teams' own suggestions
service:

- **Select the box** (nothing typed yet): a flyout with **People** you
  work with most and **Suggestions**, and the footer "Tip: Go right to a
  chat or channel (Ctrl+G)".
- **As you type**: **Top hits**, **Recent messages** (five, with **See
  more messages**), **People**, **Files**, **Channels**, **Teams**, **Group
  chats**, **Meetings**, **Recent images** and **Communities** (where your
  organization uses Viva Engage), with the typed words in bold. A row
  opens what it names (a chat, a channel, a meeting in the calendar, a
  file, a person's card); **"*person* in all results"** opens the results
  page filtered to that person. People who use personal accounts are shown
  by name.
- **Scope pills** under the box (**Messages**, **Files**, **People**,
  **Channels**, **Group chats**, **Meetings**, **Images** and others) ask
  the service for that kind only. The pill row scrolls when it doesn't
  fit.
- **Filters**: after a scope pill, further pills add filters as tokens in
  the box, colored like Teams': **Messages** offers **From:**, **In:**,
  **@Mentions** and **Has attachments**; **Files** offers **From:**,
  **In:** and **File type** (Word, Excel, PowerPoint, PDF, Loop, Text
  file). **From:** and **In:** open pickers (the first row picked; Up and
  Down move, Enter takes it). Typing a person's name without a scope offers
  a **from:*person*** pill. **Tab** accepts the grayed completion, and
  **Clear query** empties the box.
- **Row actions**: point at a row for its own actions, such as **Open in
  new window**, **Show Contact Card**, **All results from** *person*,
  **Copy link**, **Chat with participants**, **Join Meeting** and
  **Meeting Recap**.
- **Enter** opens the full results with the filters you picked ("Press
  Enter to view all messages"). The flyout ends with **Send feedback**.
- With the **Messages** pill, when the suggestions return fewer than ten
  messages, OST also asks the search service, as Teams does, and adds the
  messages it finds.

![The search box selected with nothing typed: People and Suggestions](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/search-empty-focus.png)

![The Messages scope with its filter pills](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/search-scope-messages.png)

![The from: picker](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/search-from-picker.png)

### Go-to mode (Ctrl+G)

**Ctrl+G** puts the box in go-to mode (a **/goto** chip, "Type a chat or
channel"): type part of a chat, channel or person's name and jump straight
there. The list ranks chats and channels as Teams does (how well the name
matches, how recently you read them and who you work with most), shows two
top people first and more after every three conversations, and gives
unnamed and named group chats their member line. Hidden chats and meeting
chats are included. **Esc** or **Clear command** leaves go-to mode.

![Search suggestions as you type: Top hits, People, Recent messages](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/search-suggest.png)

![Go-to mode (Ctrl+G)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/search-goto.png)

## The results page

Results open in place of the conversation, with tabs: **All**, **Messages**,
**Files**, **People**, **Channels**, **Group chats**, **Meetings**,
**Images** and, where your organization uses Viva Engage, **Communities**.
Tabs that don't fit fold into "+N".

![Search results, All tab](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/search-all.png)

- **All** shows **Top results** and the best few of each kind, with **More
  messages**, **More people**, **More files** and so on.
- **Messages**: each result shows the sender, where it was sent and when.
  Select one for a **preview pane** with the message in its conversation,
  **Go to chat** or **Go to channel**, **Open in new window**, **Copy
  link** and **Mark as unread**.
- **Filters** on Messages: **From** (a person), **In** (**Filter by Group
  chats, Teams and Channels**), **Date** (Today, Yesterday, This week, This
  month, or **Select a date**), **Has attachment** and **@mentions me**;
  **Clear all** removes them.
- **Files**: **Grid view** or **List view**; each file shows who shared it
  and where (*team* › *channel*, or the chat), with **Download**, **Copy
  link**, **Open in Browser** and **Share** (**Share this file**: send it to
  people, chats or channels with a message and link settings, or **Share
  outside Teams**). The **File Type** filter narrows by kind.
- **People**: open a profile card, chat, or **Shows all results related to
  a person**.
- **Send feedback** at the end of the results: **This was helpful** or
  **Didn't help** opens a public issue on OST's GitHub for you to submit.

![Search results, Messages tab](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/search-messages.png)

![A message result's preview pane](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/search-preview.png)

![Message search filters](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/search-filters.png)

![File results in Grid view](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/search-files.png)

![Search results, Communities tab](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/search-communities.png)

![Share this file dialog opened from a file result](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/search-share-file.png)

## Find in chat

**Find in chat** (Ctrl+F, or the magnifier in a chat's header) opens a pane
on the right: **Enter a search keyword...** to find messages, files and
links shared in that chat.

- Tabs **Messages**, **Files** and **Mentions**.
- Filters: **Date** (Today, Yesterday, This week, This month, Last month,
  Older, or a date range), **From** (**Filter by person**), and on Files
  **File Type** (Word, Excel, PowerPoint, PDF, OneNote, Loop, Images, Text
  file).
- Select a result to jump to the message; Escape goes back to the results.
- Channels have **Find in channel**; a post opened on its own (or in its own
  window) has **Find in post** in its **···**.

![Find in chat pane open (Ctrl+F) with a keyword, results and the Date filter open](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/search-find.png)

![Find in post in a post/thread window](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/search-find-post.png)
