# Contributing to RobloxKeeper

Thanks for helping. Bug reports, ideas and pull requests are all welcome.

## Reporting a bug

Use the [bug report form](https://github.com/VladDerKing/RobloxKeeper/issues/new/choose) and paste the output
of **Copy log** - it names the version, Windows build, settings and why each client closed, which is usually
enough to find the cause. Check the [FAQ](README.md#faq) first: most "my clients keep closing" reports are
Roblox's own updater or a second launcher.

Never paste a `.ROBLOSECURITY` cookie or a Discord webhook link anywhere public. Security problems go through
[SECURITY.md](SECURITY.md).

## The one hard rule

RobloxKeeper stays **outside** Roblox. A change will not be merged if it:

- injects anything into a Roblox process,
- opens a Roblox process to read or write its memory,
- edits, patches or replaces Roblox's files,
- fills in a login form, reads a password, or works around a CAPTCHA or 2FA.

Everything it does goes through Windows (input, window pictures, a named mutex) or through Roblox's own
website launch. That is what keeps it clear of the anti-cheat and keeps users' accounts safe.

## Building and testing

No SDK or IDE needed - it compiles with the `csc.exe` that ships with Windows:

```bat
build.bat
test.bat
```

`test.bat` compiles the real sources with `tests\` into a console runner. CI runs both on every push and pull
request, and a failing test fails the build.

## Pull requests

- Keep each PR to one change, and say what it does and why.
- Add or update a test in `tests\` for any logic you change. Tests are plain C#, one file per unit, run by
  `tests\Harness.cs` - no framework.
- UI is hand-placed, not laid out by an engine. Adding a row to a card means growing that card, moving the cards
  below it, and growing `FULL_HEIGHT` by the same amount - see the notes under
  [Project layout](README.md#project-layout). Check UI changes by eye on a running build.
- Secrets never reach the log, a tooltip or an error message.
- Add a line for any user-visible change under a new version heading in [CHANGELOG.md](CHANGELOG.md).

Releases are cut by the maintainer with `release.bat`; you don't need to bump the version.
