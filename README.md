# Mayhemology

**An ARAM Mayhem second screen and guide for League of Legends** (Windows 10/11).

A normal window on any monitor that follows your League client by itself: lobby → ready check → champ select →
game → end of game. It keeps a log of every game you play, shows builds and augment advice, and marks what changed
this patch.

## Download
**[Latest version → Releases](https://github.com/WobblySausage/mayhemology-releases/releases/latest)**: download
`Mayhemology_x.y.z_x64-setup.exe` and run it. It installs for your Windows user only (no admin).

The installer isn't code-signed, so the first time Windows shows **"Windows protected your PC"**: click
**More info → Run anyway**. After that, Mayhemology updates itself; every update is signed and the app refuses
anything that isn't.

## What it does and doesn't do
- Talks only to the League client on your own PC. Never reads game memory, never injects anything.
- One click = one action (accept, pick, swap, item set). Nothing happens on its own.
- No augment win rates (Riot's rule). Pick rates and editors' notes only.
- Your games and settings stay on your PC. Nothing about you is uploaded.
- It checks this page once a minute for new versions and its settings (`channel.json` in the
  [channel](https://github.com/WobblySausage/mayhemology-releases/releases/tag/channel) release), so GitHub sees your
  internet address, as with any download.

## Data
Builds, tiers and augment pairings: [arammayhem.com](https://arammayhem.com/) (its public data; data files under
CC BY 4.0). Game data: your League client.

---
Mayhemology isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially
involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or
registered trademarks of Riot Games, Inc.
