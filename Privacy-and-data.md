# Privacy and data

OST is a Microsoft Teams client. It talks to the same services Teams does,
for your signed-in account only, and only to do what you ask. Your
organization's Microsoft 365 policies apply as they do in Teams. The full
statement is in
[PRIVACY.md](https://github.com/RandyNorthrup/ost/blob/main/PRIVACY.md).

## What OST sends

- **No telemetry, no analytics.** OST sends nothing to the OST project or
  to anyone else on its own.
- **Microsoft's services**: Microsoft Teams, Microsoft 365 and Microsoft
  Graph, Substrate search, and the services Teams uses for calls,
  meetings, files, Loop, Copilot and the other features you use.
- **Optional connected experiences** (Settings ▸ Privacy): Giphy for GIFs
  and stickers, link previews and other cloud-backed extras, as in Teams.
  Turn it off and OST doesn't call them.
- **Update check**: Settings ▸ About OST asks OST's GitHub releases whether
  a newer version exists (no account details are sent).
- **Translations and models**: the first time you use a language, OST
  downloads Teams' string files from Microsoft's content delivery network,
  as Teams on the web does; large models (voice isolation) are downloaded
  the first time they're needed and checked against a pinned SHA-256 hash.
  See [Translations](Translations).
- **View Diagnostic Data** (Settings ▸ Privacy ▸ Manage): the Diagnostic
  data viewer lists the few calls OST makes on its own (the update check,
  Report a problem, suggested-reply feedback), as Teams' viewer lists its
  telemetry.

![The Diagnostic data viewer](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/settings-ddv.png)

## What OST keeps

- **Tokens** in your system keyring (GNOME Keyring, KWallet or another
  Secret Service), one entry per profile. Without a keyring, or with
  `OST_NO_KEYRING=1`, they go to `config.toml`, readable by you only
  (0600).
- **Local files**: unsent drafts, the outbox of messages waiting to be
  sent, cached pictures, language catalogs, backgrounds and models, the
  download history, and OST's log. The log keeps to shapes and states, not
  message text or tokens. See [Configuration](Configuration#files-ost-keeps)
  for every path.
- **Research variables** such as `OST_TROUTER_DUMP_DIR` and `OST_DUMP_RTP`
  write message contents or call data to disk; they're for protocol
  research on test accounts only (see
  [Configuration](Configuration#research-and-test-variables)).

## Feedback

Report a problem and Give a compliment open a **public** issue on OST's
GitHub, filled in for you; OST never posts anything itself. You review it
and decide whether to submit it under your own GitHub account. The issue
holds:

- What you wrote, and the files or screenshots you add on GitHub.
- OST's version, your operating system, and where in OST you sent it from.
- If you answer **Yes, share**: the most recent lines of OST's log, with
  names, e-mail addresses, phone numbers, chat and message text, and
  tokens masked first.
- Your answer to **May we contact you about your feedback?** Replies come
  on the issue. Your e-mail address is never added.

The **call quality survey** is off by default (Settings ▸ Privacy ▸
Surveys); when on, **Good** sends nothing and **Had issues** opens Report a
problem with the call's technical details (no one's name). See
[Help and feedback](Help-and-feedback).

## Encrypted calls

With **Settings ▸ Privacy ▸ End-to-end encrypted calls** on for both
people, 1:1 calls are end-to-end encrypted, with the same verification
numbers Teams shows. All calls are encrypted in transit (SRTP) either way.
See [Calls and voicemail](Calls-and-voicemail#end-to-end-encryption).
