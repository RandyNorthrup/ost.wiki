# Files

OST shows your files the way Teams does: the **OneDrive** app, the files
shared in chats and channels, the cloud file picker, and Teams' file
viewer.

## OneDrive

**OneDrive** in the app bar is Teams' OneDrive app. The left pane has
**Home**, **My files**, **Shared**, **Favorites**, **Libraries** and
**Recycle bin**, then **Browse files by** **People**, **Meetings** and
**Media**, and **Quick access**.

![OneDrive Home: For you cards above the Recent list with its filter pills](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-home.png)

- **Home**: **For you** cards, then **Recent**, scrolling as one page.
  - **For you**: files OneDrive suggests (you open them often, someone
    shared one with you in a chat, you edited it, a meeting was recorded),
    each with the reason, when, and a button: **Open**, **Go to comment**,
    **Summarize** or **Recap**.
  - **Summarize** (and **Recap**) opens OneDrive's Copilot pane at the
    right and asks Copilot to summarize that file, as Teams' OneDrive does
    (needs a Microsoft 365 Copilot license).
  - **Recent**: the pills **All**, **Word**, **Excel**, **PowerPoint**,
    **PDF** and **More ▾** (OneNote, Lists, Videos, Loop, Whiteboard, Power
    BI, Markdown, HTML), and **Filter by name or person**. The list has
    **Name** with the file's place under it (select the place to open that
    folder), **Opened**, **Owner** and **Activity**. The place reads as
    OneDrive writes it: **My Files**, **My Whiteboards** or **My Lists**
    for yours, "*Owner*'s Files" for someone else's, a site's title, or a
    mail attachment's subject.
- **My files**: your OneDrive. Each row has a selection circle, the file's
  icon and name, **Share**, **Show more actions for this item (···)**, a
  favorite star, **Modified**, **Modified By**, **File size**, **Sharing**
  and **Activity**. Your shortcuts to shared folders and channel folders
  are listed with your folders (the row is the shortcut: **Delete** removes
  only the shortcut, opening it goes to the folder, and **Sharing** reads
  "Owner: {team}"), and the **Shortcuts** folder holds the ones added
  there.
- **Shared**: the **With you** and **By you** tabs. **With you** has the
  pills **All**, **Folders**, **Word**, **Excel**, **PowerPoint**, **PDF**
  and **More ▾** (Photos, Agent, Hidden), the filter box, and the columns
  **Name**, **Date shared**, **Shared by** and **Activity**. **Name ▾**,
  **Date shared ▾** and **Shared by ▾** open sort menus (A to Z / Z to A,
  Older to newer / Newer to older); the default is Date shared, newest
  first. **By you** lists the files you shared, with **Modified by**.
- **Favorites**: the files and folders you starred, as OneDrive keeps
  them (they show in Teams' OneDrive too, and under **Favorites** in the
  Move to and Copy to pickers). Any file or folder can be a favorite
  except a shortcut or a web link; a favorite keeps its filled star in the
  list.
- Shared folders and shortcuts carry OneDrive's people mark in the
  folder's color; shortcuts also its shortcut badge, and "Owner: …" in
  **Sharing**.
- **Libraries**: your teams' SharePoint document libraries; **Quick
  access** lists the libraries you opened, and **Pin to Quick access**
  keeps one there.
- **Recycle bin**: deleted files with **Date deleted**, **Deleted by** and
  **Original location**; **Restore** or **Delete permanently**.
- **Browse files by**: **People** (files from a person), **Meetings**
  (files and recordings from your meetings) and **Media** (your photos and
  videos).

![My files: Copilot ▾ in the header, a shared folder and a shortcut with OneDrive's marks](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-myfiles.png)

![A favorite folder keeps its filled star](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-favorite-folder.png)

![Favorites with a folder](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-favorites.png)

**Home**'s recent files, **Shared ▸ Shared with you** and **People** come
from OneDrive's own services (SharePoint's recent files, shared-with-you
and collaborator lists on your OneDrive's site), the ones Teams' OneDrive
app and file picker read, with OneDrive's own rules for which items to
leave out. So they list the same items in the same order as Teams.
Microsoft Graph's recent and shared-with-me lists, which OST used before,
stop returning data after November 2026.

- **Shared with you** leaves out hidden files and files you shared
  yourself, and sorts by **Date shared**; each row has **Date shared**,
  **Shared by** and **Activity**.
- **People** groups files by who shared them (you're left out), in the
  order of your collaborators: a row per person with their files as chips
  (each with its activity, and "+n" for the rest) and **Filter by
  person**. A person's page also lists the files that
  person owns, with their **Date shared** and **Shared by**.
- The cloud file picker's **Shared with you** and **People**, and the
  **Move to** and **Copy to** dialogs' shared places (folders only), use
  the same lists.

![OneDrive's My files](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/onedrive.png)

![Shared ▸ With you with its pills and columns](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-shared.png)

![The Shared by ▾ column menu](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-shared-column-menu.png)

![Shared ▸ By you](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-shared-by-you.png)

![Browse files by People: a row per person with file chips](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-people.png)

![Summarize on a For you card: OneDrive's Copilot pane with the summary](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-summarize.png)

![Libraries](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-libraries.png)

![Recycle bin](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-recycle.png)

![Browse files by Media](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-media.png)

### The command bar

- **Create or upload**: **Create a folder**, Word, Excel and PowerPoint
  documents and other new files, **Upload files** and **Files upload**
  (folders).
- **Sort ▾**: by name, modified, file size and more, **Ascending** or
  **Descending**.
- **Switch view options**: **List**, **Compact List** or **Tiles**.
- **Details** (Open the details pane).

![OneDrive Create or upload menu open](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-create.png)

![OneDrive My files with the Sort ▾ menu open (and the view switch visible)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-sort.png)

### Columns and filters

- A column header's menu sorts (**A to Z**, **Newer to older**, **Smaller to
  larger** and back), opens **Filter by** and **Column settings** (**Widen
  column**, **Narrow column**). Drag a header's edge to resize it.
- **Filter by** on **Modified** (Today, Last 7 days, Last 30 days, Last 3
  months, In the last year) and **Modified By** (people, with search);
  **Clear all** removes the filter.

![A column header's menu with Column settings (Widen column, Narrow column) open](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-columns.png)

![Filter by Modified By pane open on My files](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-filter-by.png)

### Selecting files

Select a row's circle (or Ctrl-click rows) for the **selection bar**:
**Share**, **Copy link**, **Download**, **Delete**, **Move to**, **Copy
to**, **Rename** and more for one item, fewer for several; "*N*
selected" and **Clear selection**. Several items, or a folder, download as
one zip file.

![Two files selected in My files with the selection bar](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-selection.png)

## Item actions

A file's **···** (or right-click):

- **Open ▸** **Open in browser**, **Open in app** (your desktop's app for
  the file type) or in OST, and **Preview**
- **Share** and **Copy link**, **Manage access**
- **Download**, **Delete**, **Rename**, **Move to**, **Copy to**,
  **Duplicate**
- **Add to favorites** / **Remove from favorites**
- **Add shortcut ▸** (to My files, for shared folders and library items)
- **Version history**, **Details**
- Folders: **Request files** and **Folder color**
- Videos and audio: **Add to playlist**

![A file's ··· menu in My files](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-item-menu.png)

- **Share** opens Teams' sharing dialog: add names, groups or e-mail
  addresses with **Can view** or **Can edit**, **Add a message**, **Send**
  or **Copy link**. **Link settings** pick who the link works for
  (**Anyone**, **People in** your organization, **People with existing
  access**, **People you choose**), whether they can edit, an expiration
  date and a password where allowed. **Manage access** lists the links and
  people with access (**Stop sharing**, **Remove link**).
- **Rename** with Copilot (where licensed) shows **Suggested names** for
  the file; **Get new suggestions** asks again.
- **Move to** and **Copy to** open a folder picker: **My files**, **Quick
  access**, **Shared libraries**, **More places...**, search, a person
  filter, **New folder**, **Pin to Quick access**, then **Move here** or
  **Copy here**. Progress and results show as notices.
- **Request files** asks people to upload files to a folder: name the
  request, then copy the upload link or send it by e-mail.
- **Add to playlist** adds a video to a Stream playlist (**New playlist**,
  **Recent lists**, **My lists**).

![Teams' sharing dialog](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-share.png)

![Move to picker (places, search, New folder, person filter) for a test file](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-move.png)

![A folder's Request files dialog, or its Folder color submenu](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-request.png)

![Add to playlist picker for a test video](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-playlist.png)

## Viewing files

- **Preview** opens Teams' file viewer for pictures, PDFs, video, audio,
  text and Office files: **Previous** / **Next**, **Show comments**,
  **Share ▾** (Share, Copy link, Manage access, Embed), **Download**,
  **Favorite**, **Open ▾**, **Info** and **More**.
- **Version history**: every version with its date and author; **Restore**
  or **Delete Version**, and open an older one.
- **Details**: the file's type, size, path, created and modified dates,
  **Has access** with **Manage access**, **Activity** (all activity or
  comments) and **Comments**: add, **Edit comment**, **Reply**, like,
  @mention people, **Delete comment**. The bell turns notifications for
  the item's activity on or off.
- File cards in chats and channels open the same viewer.
- Word, Excel and PowerPoint files open in Office for the web inside OST
  by default (Settings ▸ Files and links ▸ **Teams**), or in your browser or
  desktop app as you choose there.

![The file viewer showing a text file](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-preview.png)

![Version history](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-versions.png)

![The Details pane](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-details.png)

![A Word test document opened in Office for the web inside OST](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-office.png)

![A PDF or picture from a chat message's file card opened in OST's viewer](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-viewer.png)

## Files in chats and channels

- A chat's **Shared** tab lists every file and link shared in it.
- A channel's **Shared** tab is the channel's folder in the team's
  SharePoint library: breadcrumb, **Share**, **Copy link**, **Add shortcut
  to OneDrive ▾**, **Create or upload**, open and delete. **Add shortcut to
  OneDrive ▾** has Teams' two places, **Shortcuts** and **My files**; OST
  says "Added 1 shortcut to My files in OneDrive", or that you already
  have a shortcut to this folder.

![A channel's Shared tab with Add shortcut to OneDrive ▾ open](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-shortcut-menu.png)

![My files with the channel folder's shortcut (OST Test Team - General, Owner: OST Test Team)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-shortcuts.png)
- **Settings ▸ Files and links ▸ File previews** turns file preview cards in
  chats and channels on or off.

## The cloud file picker

**Attach files** under the message box shows recent cloud files, a search,
**Attach cloud files**, **Browse Teams and Channels** and **Upload from this
device**.

**Attach cloud files** opens Teams' cloud file picker: **Home**, **My
files**, **Shared**, **Favorites**, **People**, **Meetings**, **Media**,
**Quick access** and **Shared libraries**, with search, **New folder**, the
**View as** menu (List, Compact List, Tiles) and **Attach**. Media has
Teams' **Timeline** and **Waterfall** layouts with zoom. Picked files are
attached as links with **Link settings** (who can open them).

![The cloud file picker](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/file-picker.png)

**Browse Teams and Channels** lists your teams and channels and opens a
channel's files to attach from.

![Attach ▸ Browse Teams and Channels with a channel's files listed](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-picker-channels.png)

![Cloud file picker on Media in the Timeline or Waterfall layout](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-picker-media.png)

## Files in meetings

Sharing a file in a meeting's chat asks **Share with all participants?**:
everyone invited to the meeting gets access ("People invited to this
meeting can edit").

![Share with all participants? dialog when sharing a file into a meeting chat](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-meeting-share.png)

## Copilot in OneDrive

With a Microsoft 365 Copilot license:

- **Copilot ▾** in My files' header (and in a My files folder's bar) has
  **Ask a question**: OneDrive's Copilot pane opens at the right, over a
  light veil that closes it when clicked, with OneDrive's suggested
  prompts. **Summarize** and **Recap** on For you cards open the same pane
  about that file.
- Where your OneDrive has Copilot's **knowledge agent** turned on, Copilot
  can work through your files to answer: it writes a small plan, and OST
  runs it as Teams does, in a sandbox (`ost-desktop --ka-sandbox`, a
  separate process with no files, no network and no environment) that can
  only read your own OneDrive (find and read files, the current folder,
  the date). Nothing in your OneDrive is changed.

![My files ▸ Copilot ▸ Ask a question: OneDrive's Copilot pane](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/files-copilot-ask.png)

