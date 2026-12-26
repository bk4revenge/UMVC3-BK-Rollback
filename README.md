# UMVC3 BK - Rollback

Rollback netcode, online lobbies and ranked for **Ultimate Marvel vs. Capcom 3** on Steam. Unofficial fan mod, not
affiliated with Capcom or Marvel. You need the game on Steam. This page has the downloads only; the mod is closed source.

💬 **[Join the BK4RB Discord](https://discord.gg/VCeH7QbWf9)** to find matches, get news and help, and report bugs.

## No Capcom code - written with AI
This mod contains **no code, data, art, sound or other files owned by Capcom**, in any form. **The mod was written with AI**
(Claude, by Anthropic), directed and tested by us. It is not a recompiled, decompiled, translated or modified copy of the
game: it works on **your own copy** from Steam, checks that umvc3.exe is the unmodified Steam file, and reads what it needs
from your installed game while it runs, on your PC. Anything it makes from the game (the online pages' art, a speed-up
cache) stays on your PC and is never shared. Third-party parts: GGPO (MIT), capstone (BSD), Ultimate ASI
Loader (MIT, ASI-Loader zip only), Exo 2 and Bangers fonts (SIL OFL) - licences in `BK4RB\licenses`.

## Features
The full list for 1.2.3 is in **[FEATURES.md](FEATURES.md)**.

- ⚡ **[Netcode and performance](FEATURES.md#-netcode-and-performance):** Rollback netcode, connection, performance and picture
- 🎮 **[Play online](FEATURES.md#-play-online):** Quick Match, ranked, lobbies, online training
- 🃏 **[Game modes](FEATURES.md#-game-modes):** Scramble (online 2 v 2), Doomsday, Ratio, Heroes and Heralds
- 🧩 **[Community Edition and Super UMvC3](FEATURES.md#-community-edition-and-super-umvc3):** 89 extra characters, and a Super version of all 50 originals
- 🥋 **[Training](FEATURES.md#-training):** What you see, the dummy, incoming, states and recording, gauges and options
- 🎬 **[Watch and learn](FEATURES.md#-watch-and-learn):** Spectating, replays
- 🚀 **[Setup and support](FEATURES.md#-setup-and-support):** Profile, menus and controls, launcher and install, help and bug reports

## Download ([latest release](../../releases/latest))

| Download | How |
|---|---|
| **BK-Setup.msi** (recommended) | Windows Installer package. Installs the mod and its launcher. Brings over your profile, buttons and replays from an older BK4RB.exe install, then moves the old exe to the Recycle Bin. Updates itself. |
| **UMVC3-BK-1.2.3-Launcher.zip** | Unzip into the game folder (next to umvc3.exe), start `BK4RB\BK-Launcher.exe`. Updates itself. |
| **UMVC3-BK-1.2.3-ASI-Loader.zip** | Unzip into the game folder, start the game from Steam. Uses Ultimate ASI Loader (dinput8.dll). No self-update. |
| **BK-Setup-SteamDeck.sh** | Steam Deck / SteamOS / Linux: run it in Desktop Mode, then paste the line it shows into the game's Steam launch options. Updates itself. |

Full steps for each (update, uninstall) are in the [release notes](../../releases/latest).

Logs for bug reports: `logs\BK4RB.log` in the mod's folder (launcher: SETTINGS > LOGS).
