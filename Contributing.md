# Contributing

Contributions are welcome: bug reports, fixes, help articles and
measurements of how Teams behaves.

## Report problems and ideas

- **In OST:** Settings and more (···) ▸ Feedback ▸ **Report a problem**
  (Ctrl+Alt+Shift+R), **Give a compliment** or **Suggest a feature**.
- **On GitHub:** [issues](https://github.com/RandyNorthrup/ost/issues),
  [Q&A](https://github.com/RandyNorthrup/ost/discussions/categories/q-a) and
  [Ideas](https://github.com/RandyNorthrup/ost/discussions/categories/ideas).

When OST looks or behaves differently from Teams, say what Teams does
(a screenshot of Teams helps) and what OST does. Never post screenshots,
logs or IDs that show other people's names, messages or e-mail addresses.

## The goal

OST is a one-to-one clone of the Teams desktop app for Windows: the same
layout, measurements, wording, menus, behavior and service calls. Only the
name and logo differ. So a change is right when it makes OST match Teams
more closely, and the reference is always the current Teams desktop app.
Things that knowingly differ are listed on
[[Differences from Teams|Differences-from-Teams]].

## Code layout

| Folder | What |
| --- | --- |
| `src/` | The engine (`teams-cli` crate): `auth/` sign-in, `api/` Teams, Graph and other services, `trouter/` push, `calling/` signalling and media, `tui/` the terminal client |
| `desktop/src/` | The desktop backend (Rust, CXX-Qt) and its C++ helpers |
| `desktop/qml/` | The Qt Quick interface |
| `desktop/assets/` | Icons, fonts, sounds and pictures, with their licenses in `desktop/assets/NOTICE.md` |
| `desktop/i18n/` | String ids keyed to Teams' strings (no translations; see [Translations](Translations)) |
| `vfx/` | Video effects |
| `docs/spec/` | Measured specifications of Teams' surfaces that OST follows |
| `docs/help/` | The built-in Help articles |
| `backlog/` | The project's task list ([Backlog.md](https://github.com/MrLesk/Backlog.md)) |

## Pull requests

1. Fork the repository and branch from `main`.
2. Build and test: `cargo test --workspace` and `just check` (rustfmt,
   clippy). Runs of the desktop test harness need a
   `cargo build -p ost-desktop --features test-harness` build. See
   [[Building from source|Building-from-source]]. CI also audits the
   dependencies on every push and pull request (`cargo deny` and
   `cargo audit`: RustSec advisories, licenses, sources); a new dependency
   must come from crates.io under a permissive license.
3. For interface changes, compare with Teams side by side at the same
   window size and scale, and include before and after pictures taken with
   a test account.
4. Keep commits focused, and describe what Teams does and how you checked
   it.

Don't commit Microsoft's translated strings, tokens or other secrets, or
large binaries. OST is MIT licensed; contributions are accepted under the
same license.

## Help articles

The articles Help (F1) shows are Markdown files in
[docs/help](https://github.com/RandyNorthrup/ost/tree/main/docs/help): one
folder per category, each article with a `title` and `description` header.
Edit them and open a pull request.
