# Terminal client (teams-cli)

`teams-cli` is OST's original terminal client: a full-screen terminal
interface (TUI) for teams, channels and chats, plus commands for scripts.
It shares the engine, the account profiles and the sign-in storage with
the desktop app.

![The terminal client in tmux](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/tui.png)

## Getting it

The OST AppImage includes it: `./OST-<version>-x86_64.AppImage teams-cli <command>`,
or link the AppImage as `teams-cli` (`ln -s ~/.local/bin/ost-desktop ~/.local/bin/teams-cli`).
Or build it (see the end of this page).

## Sign in

```bash
teams-cli login            # Microsoft's device-code sign-in: open the address it shows, enter the code
teams-cli login --force    # sign in again even with a saved sign-in
teams-cli status           # token expiry
teams-cli whoami           # check the sign-in works
teams-cli logout
```

`teams-cli login` signs in with a device code. If the profile signs in
through OST desktop's browser sign-in (which the desktop's embedded apps
need), login doesn't switch it: it says so and exits with an error. Run
`ost-desktop` to sign in again, or run `teams-cli login --device-code` to
switch the profile to a device-code sign-in. `teams-cli logout` signs the
account out but keeps the profile's sign-in method.

If the desktop app is already signed in with the same profile, `teams-cli`
uses that sign-in. `OST_PROFILE=<name>` picks another account, as in the
desktop app.

## The TUI

```bash
teams-cli tui
```

Three panes: **teams and chats** on the left, **messages** on the right and
the **compose** box below. Messages arrive live over Teams' push service.
Each person gets their own color, and your own messages are right-aligned.

| Keys | What they do |
| --- | --- |
| Up / Down, j / k | Move |
| Left / Right, Tab, Shift+Tab | Switch panes |
| 1 / 2 / 3 | Teams and chats / Messages / Compose |
| Enter | Open a chat, expand a team, show or hide a thread |
| Ctrl+K | Search (Up / Down to choose, Enter to open, Esc to close) |
| Enter (compose) | Send |
| Ctrl+Enter | New line |
| Ctrl+U | Clear the compose box |
| Esc | Back from compose to messages |
| Ctrl+D | Show or hide the debug log (PgUp / PgDn scroll it) |
| ? | Show or hide help |
| q | Quit (outside compose) |

## Commands

```bash
teams-cli chats [--limit N]                 # recent chats with their ids
teams-cli read <chat-id> [--limit N]        # a chat's messages
teams-cli send --to <chat-id> "Hello"       # send a message
teams-cli teams                             # your teams and their channels
teams-cli presence                          # your presence
teams-cli presence --set busy               # available, busy, dnd, away, offline
teams-cli trouter                           # watch push notifications
teams-cli call-test --echo --duration 20    # test call with Teams' echo bot
teams-cli mic-test                          # record 3 s and play back (audio builds)
```

`-v` / `--verbose` turns on debug logging for any command.
`teams-cli --help` and `teams-cli <command> --help` list every option.

## Building it

```bash
cargo build --release --bin teams-cli                    # target/release/teams-cli
cargo build --release --bin teams-cli --features audio   # with microphone and speaker (PipeWire)
```

The `video-capture` feature adds `cam-test` and an SDL2 video window for
`call-test` (needs SDL2's development files).
