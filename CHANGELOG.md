# Changelog

## 1.3.3

- The project moved to `VladDerKing/RobloxKeeper`. Links and the auto-updater now point there.

## 1.3.2

- **No more antivirus false alarms from updating.** The updater used to install new versions with a
  hidden batch script, which some antivirus programs took for a trojan. It now checks the download
  against the checksum published with the release and swaps it in without any script.
- The exe now says what it is in *Properties > Details*: name, version, author and licence.

## 1.3.1

- **Join private servers from a link.** Paste the link a private server's owner shared into the
  Accounts window - the current `roblox.com/share?code=...` kind or the older
  `privateServerLinkCode` kind - and the ticked accounts go straight into that server. An account
  that's already playing is moved there. You can also save a private server link as an account's
  own game with Edit, so Play always takes it there.

## 1.3

- **Choose where accounts join.** Emptiest or busiest servers, all in one server, a friend's
  server, or a server link pasted from a Discord alert. *Keep following* moves them after that
  friend whenever they change servers.
- **No more freezing.** Clients started by RobloxKeeper could freeze for several seconds at a
  time. Launches now look exactly like the website's, and clients always get every CPU core.
- **Every client shows the right account name**, however it was started.
- **Drag things into order.** Accounts, macros, macro steps, rules and watchers all have a handle
  to drag, and a right-click menu to move or copy them.
- **The Accounts window got nicer.** Launching no longer freezes it, it shows who's playing, and
  it remembers what you had ticked.
- **Dark mode** in the account browser, plus a Friends button.
- **The memory limit is a real limit now**, instead of emptying clients over and over. Performance
  settings are checked every half minute and put back if something else changed them.
- **Back to your own desktop** after a nudge or a macro, when your games are on another virtual
  desktop.
- Scrolling over a dropdown or number box no longer changes it by accident.
- Disconnect protection is gone. The long-session disconnects it was built for were most likely
  just the internet, and it was one more thing touching Roblox.
