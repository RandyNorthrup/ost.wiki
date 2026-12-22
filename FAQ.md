# FAQ

### What is OST?

A native Linux client for Microsoft Teams that looks and works like the
Teams desktop app for Windows, written in Rust with a Qt Quick interface.
Only the name and logo differ. It also includes the original terminal
client, `teams-cli`. The name comes from the original project: *ost* means
cheese in Danish.

### Is it made by Microsoft?

No. OST is an independent open-source project, not affiliated with,
endorsed by or supported by Microsoft. Microsoft Teams, Microsoft 365,
OneDrive, Outlook and Copilot are Microsoft's trademarks.

### Is it a web wrapper like the Teams PWA?

No. The app is native Qt Quick, drawn to Teams' measurements. It embeds a
web view only where Teams itself embeds one: Whiteboard, Loop pages, meeting
Notes, Planner, OneNote, Events, Microsoft 365 Copilot, third-party app
tabs and sign-in windows. Calls and meetings use OST's own media engine
(SRTP, Opus, H.264), not a browser.

### Which accounts work?

Microsoft work or school accounts with Teams (Microsoft 365 / Entra ID),
and personal Microsoft accounts (outlook.com, hotmail.com, live.com) with
Teams for personal use (from release 0.4.0). What you see
depends on your organization's policies and your licenses, or your personal
plan, exactly as in Teams. See [[Personal accounts|Personal-accounts]].

### Is it allowed by my organization?

OST talks to the same services Teams does, as your signed-in account. Some
organizations restrict sign-in to managed devices or approved apps;
Microsoft's sign-in page then says so. Ask your IT admin if in doubt.

### Does OST collect data?

No. It has no telemetry or analytics and sends nothing to the OST project.
Feedback opens a public GitHub issue that you submit yourself. See
[PRIVACY.md](https://github.com/RandyNorthrup/ost/blob/main/PRIVACY.md).

### Which Linux desktops does it run on?

Any desktop with Qt 6.9 or newer, on Wayland or X11. KDE Plasma, GNOME and
Hyprland are used during development. Screen sharing needs
xdg-desktop-portal with your desktop's backend; Teams-style banners on
Wayland need a layer-shell desktop (see [[Notifications]]).

### Is there a Flatpak, AppImage or distribution package?

Yes. Every release has .deb packages for Ubuntu 26.04, Ubuntu 26.10 and
Debian testing and .rpm packages for Fedora 45 and openSUSE Tumbleweed, all
built against the distribution's own libraries. It also has a Flatpak
bundle and an AppImage for other current distributions. AUR packages for
Arch Linux are ready, but can't be published while the AUR has closed new
account registration; on Arch, use the AppImage. OST isn't on Flathub, because Flathub doesn't accept
AI-generated submissions. See [[Installation]], or
[[build from source|Building-from-source]].

### Does it support video calls, screen sharing and meetings?

Yes: 1:1 and group calls with audio and video, meetings with Teams'
meeting controls, screen and window sharing, live captions, breakout rooms,
recordings and recaps, raise hand, reactions and more. See
[[Calls and voicemail|Calls-and-voicemail]] and [[Meetings]].

### Can I use Teams Premium, Copilot or Teams Phone features?

Yes, when your account has the license, exactly as in Teams: OST shows
Copilot everywhere Teams does with a Microsoft 365 Copilot license, Teams
Premium features (such as translated captions) with Teams Premium, and
phone numbers, call forwarding to numbers, call groups and delegates with
Teams Phone. Without the license they don't show. See [[Copilot]] and
[[Differences from Teams|Differences-from-Teams]].

### Can I run two accounts at once?

Yes. Select your picture ▸ **Add another account**; each account runs as
its own profile in its own window, side by side, and **Activity in other
accounts and orgs** shows the other accounts' activity. See
[Configuration](Configuration#several-accounts).

### Can I use my personal Microsoft account?

Yes, one personal account next to your work accounts, as in Teams: its own
window with Teams for personal use's chats, Meet, People, calendar, calls
and meetings. A personal account can't call a work account, and the free
plan's limits apply. See [[Personal accounts|Personal-accounts]].

### Why does OST show English after I picked another language?

Teams' translations are downloaded on first use, not shipped. See
[[Translations]].

### What's different from Teams?

See [[Differences from Teams|Differences-from-Teams]].

### How do I update?

Settings ▸ About OST checks GitHub for a newer release and shows
**Update now**, which opens the release page. Download it and install it
as before.

### Where do I report a bug or ask for a feature?

In OST: Settings and more ▸ Feedback. Or on GitHub:
[issues](https://github.com/RandyNorthrup/ost/issues) and
[Ideas](https://github.com/RandyNorthrup/ost/discussions/categories/ideas).
