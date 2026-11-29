# Presence and status

## Your profile flyout

Select your picture (top right) for the profile flyout: your name and
address, **View account**, your status, status message and work location,
**Pause notifications**, **Schedule out of office**, the other accounts on
this computer, **Add another account** and **Sign out**. In a
[personal account](Personal-accounts)'s window it says **Personal** and
**My Microsoft account**, without Pause notifications or work location.

![The profile flyout with the status submenu](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/status-menu.png)

### Status

- Pick **Available**, **Busy**, **Do not disturb**, **Be right back**,
  **Appear away** or **Appear offline**, then **Duration**: **30
  minutes**, **1 hour**, **2 hours**, **For today**, **This week** or
  **Custom** (a date and time). **Reset status** goes back to automatic.
- Automatic presence follows what you do, as in Teams: **Away** when you've
  been idle, **In a call**, **In a meeting**, **Presenting** while you
  share your screen (and **Do not disturb** then, if Settings ▸ Privacy says
  so), and **Out of office** while automatic replies are on.
- `teams-cli presence --set` sets the same status from a terminal.

### Status message

**Set status message** opens the status message editor: type a message
(**Type @ to mention someone in your status**), **Show when people message
me** (the message shows above their compose box when they write or
@mention you), and **Clear status message after** (**Never**, **Today**, 1
hour, 4 hours, **This week**, **Custom**). **Delete status message** clears
it.

![Set status message](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/status-message.png)

## Work location

Where your organization uses work location (Microsoft Places):

- **Set work location**: **Office** (a building, where offered) or
  **Remote**, until the end of the day; **Clear work location**. It shows
  on your profile card ("In the office", "Working remotely") and in Outlook.
- **Automatic work location**: with **Settings ▸ Privacy ▸ Manage my work
  location** on, OST checks you in to the office when your computer
  connects to the office Wi-Fi (or a registered office device), and checks
  you out when you leave. **Why set my work location automatically?**
  explains it (**Set my location automatically**, **Not now**).
- **Banners**: the first time you're on an office network, a banner offers
  to set your location automatically (**Tell me more**, **Set my location
  automatically**). If you're checked out from a computer that stays in one
  building, a check-out banner offers **Open settings** (to set a
  [Stationary device location](Settings#privacy)) or **Don't show again**.

![Profile flyout's Set work location submenu (Office / Remote, Clear work location)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/status-work-location.png)

![Why set my work location automatically? dialog](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/status-auto-location.png)

![The work location first-run banner (or check-out banner) at the top of the window](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/status-wl-banner.png)

## Out of office

**Schedule out of office** opens the out of office page (also Settings ▸
General ▸ Out of office ▸ **Schedule**): **Turn on automatic replies**, the
message, replies outside your organization and an optional time period.
See [Settings](Settings#general). While it's on your status shows **Out of
office**.

![The out of office page](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/settings-oof.png)

## Pause notifications

**Pause notifications** sets your status to **Do not disturb** and holds
banners and sounds until the time you pick (**Pause notifications until**;
**Edit pause duration**, **Resume notifications**). The flyout says
**Notifications paused** until then, and **Notifications settings** opens
Settings ▸ Notifications and activity.

![Pause notifications dialog (Pause notifications until)](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/status-pause.png)

## Accounts

Each account runs as its own profile in its own OST window. The flyout
lists the other accounts with their status (**Switch to account**);
**Add another account** starts a new profile's sign-in in a new window.
See [Configuration](Configuration#several-accounts).

![Two accounts side by side](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/status-accounts.png)

## The tray and taskbar

- OST's **tray icon** shows your presence. Its menu has your name (and
  organization; select it to show the window), your status with a submenu
  to set it, **Help ▸ Collect Support Files** and **Quit OST**. Clicking
  the icon shows or hides the window.
- **Close to tray**: with **Settings ▸ General ▸ On close, keep the
  application running** on, closing the window leaves OST running in the
  tray, so calls and notifications still reach you. **Quit OST** in the
  tray menu ends it.
- The unread count (or your presence) is drawn on the window icon, and the
  count is sent as a launcher badge (KDE task manager, GNOME docks), as
  Teams overlays its taskbar button. Docks show the badge only for an app
  with an installed desktop entry, so an OST started outside a package
  writes its own entry and icon for your user (only when none with its id
  is installed; never in Flatpak or Snap).

![The tray menu on KDE Plasma: name, status, Help, Quit OST](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/status-tray.png)

![The unread count on OST's KDE Plasma taskbar button](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/status-badge.png)
