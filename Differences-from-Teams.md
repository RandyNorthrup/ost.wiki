# Differences from Teams

OST aims to look and behave exactly like the Teams desktop app for Windows.
This page lists everything that is knowingly different, and why. Anything
else that differs is a bug: please
[report it](https://github.com/RandyNorthrup/ost/issues/new?template=report-a-problem.yml).

## Name, look and project

| What | In OST |
| --- | --- |
| Name and logo | OST uses its own name and its own purple OST logo, never Teams' name or logo. It does reuse Teams' illustrations, glyphs, sounds and pictures where they're needed to look and sound the same. |
| App name in menus | Teams says "Quit Teams" and "About Teams"; OST says "Quit OST" and "About OST". |
| Fonts and icons | Teams uses Segoe UI, which OST can't ship. OST uses Segoe UI when your computer has it and the open Selawik font otherwise, Cascadia Mono for code (as Teams does), Fluent UI System Icons, and Teams' own glyphs where Fluent lacks them. |
| Help | Teams' Help window shows Microsoft's help; OST's shows OST's own help articles (built in, offline). |
| Feedback | Teams sends Report a problem, compliments and ideas to Microsoft. OST opens a **public** issue on OST's GitHub with only your text and contact answer, which you review and submit yourself; the version, system and any log lines go to a local details file for you to review and attach. It never posts anything or adds your e-mail address. |
| Telemetry | Teams sends telemetry to Microsoft; OST sends none. The few calls OST makes on its own (the update check, Report a problem, suggested-reply feedback) are listed in Settings ▸ Privacy ▸ View Diagnostic Data. |
| Updates | Teams updates through Microsoft. OST checks OST's GitHub releases; **Update now** opens the release page. |
| Translations | OST's repository holds none of Microsoft's translations; they're downloaded from Microsoft's CDN on first use of a language. See [Translations](Translations). |
| Web views | OST embeds a web page only where Teams itself does (Whiteboard, Shifts, Events, Clipchamp, meeting Notes, Loop, Planner, OneNote, Workflows, Microsoft 365 Copilot, app sign-in windows, third-party tabs and others). Everything else is native Qt Quick. |

## Linux instead of Windows

| What | In OST |
| --- | --- |
| Sign-in | Teams on Windows signs in through Windows' account broker, which Linux doesn't have. OST signs in as Teams on the web does: Microsoft's sign-in page in OST's window, then silent renewal. See [First sign-in](First-sign-in). |
| Several accounts | Teams keeps several accounts in one window. OST runs each account as its own profile in its own window; the profile menu lists the others, and **Add another account** starts a new profile's sign-in. As in Teams, one of them can be a personal account ([Personal accounts](Personal-accounts)). |
| Screen share picker | Teams has its own share tray picker; OST uses your desktop's screen-cast picker (xdg-desktop-portal). |
| Controlling a shared window | Viewers can take control when you share a whole screen. On Wayland OST can't find where a single window is on screen, so for a shared window it answers that control isn't allowed, as Teams does when control is turned off. |
| Notification banners | OST draws Teams' banners on X11 and on Wayland desktops with a layer shell (KDE Plasma, Hyprland, sway and other wlroots desktops; needs LayerShellQt). On GNOME's Wayland, or without LayerShellQt, it uses the desktop's own notifications. |
| Taskbar badge | OST draws the unread count or presence into its window icon and sends the count as a launcher badge (KDE, GNOME docks). Outside a package, OST writes its own desktop entry for you so KDE Plasma's task manager shows the count. Taskbars that support neither (waybar, for example) show nothing. |
| Windows-only settings | "Register Teams as the chat app for Office", the taskbar-flashing note and the location-permission banner are Windows features with no Linux counterpart, so they're left out. |
| Opening Office files | Teams can open files in desktop Office. OST opens them in Office for the web inside OST (Settings ▸ Files and links ▸ Teams, the default) or, with the desktop app choice, opens a downloaded copy in your desktop's app for that file type. |
| Camera and mic on screen lock | Teams follows Windows' lock state; OST follows the Linux session lock (logind). |
| Support files | Teams' Collect support files zips its app and web logs; OST writes a folder with its own log and version to your Desktop. |
| Downloads list | Teams shows WebView2's downloads hub; OST draws the same flyout over its own download history, and Open containing folder uses your file manager. |
| Bluetooth headset buttons | On Windows they work with no setup. On Linux, answer and hang-up need a one-time setup; mute works without it. See [Bluetooth headsets](Bluetooth-headsets). |
| Super resolution | Teams can upscale incoming video on capable hardware. OST's CPU-only version is too slow, so OST behaves as an incapable device and hides the option. |
| Voice isolation | Teams' voice isolation model runs only on Windows. OST uses an open speaker model (downloaded on first use, hash-pinned) with the same voice profile and the same settings. |
| Network strength | Teams desktop rates network strength in its native media stack; OST follows Teams' web calling stack's rating. |
| Efficiency mode | Teams' automatic efficiency mode uses its own low-end-device rule, which isn't public. OST treats a computer with fewer than 4 processors or under about 7.5 GB of memory as low-end. |

## Decided differently

| What | In OST |
| --- | --- |
| Call quality survey | Teams sends its post-call survey to Microsoft. OST's survey is off by default; turned on, **Had issues** opens a pre-filled issue on OST's GitHub that you submit. |
| Network feedback prompt | Teams' network-strength popover sometimes asks "Was this accurate?" and sends the answer to Microsoft. OST asks under the same rule, only with your call-quality survey opt-in on; **This was not accurate** opens OST's Report a problem instead, and nothing goes to Microsoft. |
| Snapchat and Maybelline filters | Teams offers these third-party video filter apps; OST doesn't. |
| Breakout rooms | Teams moves its own participants into rooms with a server invite. OST receives the room assignment and shows Teams' "We'll move you" alerts itself. |
| Teams Premium license request | Teams embeds Microsoft 365's license-request app in its Premium dialog; OST opens the same app in your browser. |
| Personal-account people from a work account | When a work user types a personal address Microsoft's search doesn't find, Teams invites that person to the organization as a guest. OST only starts chats with people the search finds and never creates guests. |
| Run of Show | Teams' Run of Show for town halls and webinars is only switched on in Microsoft's internal builds, so OST, which matches released Teams, leaves it out. |

## Depends on your organization or licenses

Some features exist in OST but only show when your organization or license
turns them on, exactly as in Teams:

- **Teams Premium** features (live-translated captions, watermarking,
  advanced meeting protection, Queues analytics) need a Teams Premium
  license. Recap AI summaries and Interpreter come with a Copilot license.
- **Copilot** everywhere needs a Microsoft 365 Copilot license.
- **Reply drafts roaming** between devices and **@Nearby** mentions follow
  Microsoft-side feature flags for your tenant (draft roaming can be forced
  on with `OST_ROAM_DRAFTS=1`).
- **Personal accounts** follow their plan, as in Teams for personal use:
  the free plan's meetings are for up to 100 people and 60 minutes,
  recording needs Microsoft 365, and calls between personal and work
  accounts aren't possible. The parts of Teams for personal use OST doesn't
  have yet are listed in [Personal accounts](Personal-accounts#not-in-ost-yet).
- **Buildings** in work location and Stationary device location come from
  your organization's Microsoft Places setup.

## Known limits

These are blocked by things outside OST's control:

| What | Why |
| --- | --- |
| AUR packages | The `ost` and `ost-bin` packages are ready, but the AUR has closed new account registration. See [Installation](Installation). |
| Calls to phone numbers | The dial pad's call reaches Microsoft. Our test account's phone number is waiting on Microsoft's identity check, so no call to a phone number has connected in testing. Dialing a number into a call from its People pane isn't built yet. |
| Recording with a personal account | **Record** opens Plans and upgrades even with Microsoft 365. Seeing what Teams does for a subscriber needs a subscribed test account. |
| Personal accounts: 20-person call limit, subscriber features | Not checked against Teams: the limit takes 21 accounts, and there's no subscribed test account. OST follows Teams' code. |
| Personal accounts found by email | Starting a chat from a work account with a personal account by email depends on Microsoft's people search. That search doesn't return our test accounts, so this isn't checked end to end. |
| Standout and Reporter in Teams desktop | Teams desktop draws an OST presenter's camera with a black box where the background was cut out. It cuts out only cameras sent in Teams' native media format, and Microsoft's media servers don't forward that format from OST. OST viewers see the camera cut out. |

### Known issues in 0.6.2

These are OST's own, and will be fixed:

- OST doesn't follow Teams' "hide attendee names" meeting setting. The
  next feature release does.
- If you quit OST while a chat is open, its quote, Urgent flag and
  schedule aren't kept, only its text and pictures. After a restart, check
  them before you press Send.
- Files attached together with a recorded clip aren't sent; send them
  separately.
- A scheduled message with a recorded clip and attached files is sent right
  away; schedule it without the files.
- A repeating meeting made on a calendar other than your default one can
  land a day early and move by an hour when the clocks change. Make it on
  your default calendar until 0.6.3.
- A message sent with /chat in the title bar is lost without a notice if
  it can't be sent. Check that it's in the chat.
- If an edited message, or a message with files attached, can't be sent,
  its text is lost and only a short error shows. Copy long text before you
  send it.
- A one-to-one video call with Teams on the desktop can end by itself
  after a few minutes while your camera is on. Call again if it does. 0.6.3
  is being prepared with a fix.
