# Changelog

## Unreleased

- On an upright phone the title is readable: the picture behind it, a sign in the same colours, is covered more.
- On arcade, the page announces how far a visit got (ballot cast, each day finished, the fair finished). No change to play or saves.

## 0.2.1

No change to the game.

- CI and the release build run through the shared game workflows.
- The vendored Strata and arcade hall files are pinned and checked for drift.

## 0.2.0

- Each release has a download, `second-helping-<version>-web.zip`, with a `.sha256` checksum (see `docs/RELEASING.md`).
- The arcade deploy reports its version from `package.json`.
- Saves written by 0.1.0 are kept as fixtures and checked to still load.

## 0.1.0

First release: a walkable 3D harvest fair that teaches ranked choice voting.

- Five days: The Count, The Spoiler, The Doors, The Short Ballot and The Paradox.
- Desktop and touch controls, saved progress, and any day playable from the title screen.
- Skip day during play.
