# Security policy

## Supported versions

Only the [latest release](https://github.com/VladDerKing/RobloxKeeper/releases/latest) gets fixes. RobloxKeeper
offers each new version on start, so staying current is one click.

## Reporting a vulnerability

Please **don't open a public issue**. Report it privately through
[GitHub's private vulnerability reporting](https://github.com/VladDerKing/RobloxKeeper/security/advisories/new).
Include what you did, what happened, and the version. Credit in the release notes is yours if you want it.

Most useful to hear about:

- a way to get a saved session out of `accounts.dat` or the webhook link out of `watchers.dat` other than as the
  Windows user who saved them (both are DPAPI-encrypted at CurrentUser scope),
- a cookie, session or webhook link reaching the log, **Copy log**, a tooltip, an error message or the network
  anywhere other than roblox.com and Discord,
- a way to make the updater install something other than the exe published by this repository's release
  workflow (it checks the download against the published SHA-256 before swapping it in),
- anything that lets another program or web page drive RobloxKeeper.

A Roblox account being moderated for running several clients or automation is not a vulnerability - that is the
Roblox Terms of Use risk the README states.

## Verifying a release

Every release is built by GitHub Actions from the tagged source and carries a signed build-provenance
attestation. See [Verifying a download](README.md#verifying-a-download).
