# Star Armory

A fan-made companion app for **Star Citizen**: blueprints, missions, mining, hauling, ships and a community feed in one place.

**[⬇ Download the latest version](https://github.com/excluesiive-cell/Star-Armory/releases/latest/download/Star-Armory.exe)** · **[See the website](https://excluesiive-cell.github.io/Star-Armory/)** · [All releases](https://github.com/excluesiive-cell/Star-Armory/releases)

---

## What's inside

| | |
|---|---|
| **Star Blueprints** | Every crafting blueprint with its recipe, materials and quality. Track the ones you own and queue what you want to craft. |
| **Star Missions** | Missions from every faction with standing, reputation, rewards, blueprint drops and the full briefing. Filter by legal or illegal. |
| **Star Mining** | Where every ore spawns and how often, RS signatures, a rock breaker for your laser and modules, and mining missions split into hand, ROC and ship mining, with the best picks and a route from where you are. |
| **Star Refinery** | Refining yields by station and by ore, plus your refining orders with a reminder when they're done. |
| **Star Hauling** | Hauling missions with pay, reputation and cargo size, a mission route planner, best-mission picks and commodity trading. |
| **Salvage** | Who pays the most for what's in your hold, which ship you need, and how to take a wreck apart step by step. |
| **Star Port** | Ships, components and loadouts, with where to buy each part. |
| **Items** | What you have stored at each station, worked out from your own game log. |
| **Split pay** | Who gets how much after a run, plus what you earn and where your money went. |
| **Star Feed** | A small social space for pilots: news feed, groups for trading, mining, hauling, combat and more, friends, messages and notifications. |

## Install (Windows 10 / 11)

1. Download **Star-Armory.exe** from the link above.
2. Double-click it and choose **Yes** to install. It adds Start Menu and Desktop shortcuts.
3. If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**. The app has no paid Windows certificate yet, so Windows doesn't recognise it at first. You can [check your download](#check-your-download) before you open it.

You can remove it any time from **Settings → Apps → Installed apps → Star Armory**.

## Security & Privacy

**What it accesses**

- **Your PC:** it runs as a normal user and reads the game's log, your key settings and, for some features, the screen or clipboard. The microphone is only used for voice commands while you hold the talk button, or while you use "Find my mic".
- **The game:** it never reads the game's memory or sends key presses. It only changes game files when you press the button for it.
- **Game telemetry** stays on your PC. It's never sent to anyone.
- **No ads and no usage tracking.** Error logs stay on your PC unless you post a bug report.

**What leaves your PC**

- **Without an account:** requests for updates, prices, game data, server status and any media you open. Like any website, those services see your IP address.
- **Signed in to Star Feed:** your email, profile, posts and online status, plus a daily copy of your app data so a new PC can load it back. The prices of your own trades are shared without showing your name. Both are on by default: switch the copy off in Edit profile and price sharing off in Star Hauling.
- **Leaving:** you can delete your account and everything in it yourself, in Edit profile.
- **In a crew:** your crew sees your name, ship and the place you picked. They only see your live position and gear if you switch that on.

**How updates work**

- It checks GitHub when it starts and every 5 minutes. **Nothing installs until you click Update now**, and with **Not now** you can keep using the version you have. (Before 12.15 the update window had no Not now button.)
- An update is refused unless it comes from this repository, carries the developer's signature, and matches the signed size and SHA-256. The signing key is not on GitHub.

The full list of files, permissions and addresses is in [PERMISSIONS.md](PERMISSIONS.md).

## Check your download

Compare your file with `SHA256SUMS.txt` on the [release page](https://github.com/excluesiive-cell/Star-Armory/releases/latest). In PowerShell:

```powershell
Get-FileHash .\Star-Armory.exe -Algorithm SHA256
```

Versions after 12.13 are built by GitHub, not uploaded from a PC. The [build runs](https://github.com/excluesiive-cell/Star-Armory/actions/workflows/build.yml) are public, and GitHub keeps a proof for each file. With the [GitHub CLI](https://cli.github.com):

```powershell
gh attestation verify .\Star-Armory.exe -R excluesiive-cell/Star-Armory
```

The source code is private. The proof shows that GitHub built the file and nobody swapped it afterwards. It doesn't show what the code does: for that, see [what the app does on your PC](PERMISSIONS.md).

## On your phone

There's also a phone and tablet version that works on iPhone, Android and foldables. Ask in Star Feed for the link.

## Found a bug?

Post it on the **Patch notes & bugs** board in Star Feed. The full list of changes in every version is on the same page.

---

*Star Armory is an unofficial fan project and isn't affiliated with or endorsed by Cloud Imperium Games or Roberts Space Industries. Star Citizen® is a trademark of Cloud Imperium Rights LLC. Game data comes from the game files, the Star Citizen Wiki and community sources like UEX, and can change between patches.*
