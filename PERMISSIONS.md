# What Star Armory does on your PC

Written for version 12.26. If you see it do something that isn't here, please open an [issue](https://github.com/excluesiive-cell/Star-Armory/issues).

It runs as a normal user and doesn't start with Windows. It never reads or changes the game's memory and never sends key presses to the game.

## On your PC

| | |
|---|---|
| **Its own files** | `%LOCALAPPDATA%\Star Armory` (settings, saved data, logs) and `%LOCALAPPDATA%\Programs\Star Armory`, or the folder you pick. |
| **Windows** | Start Menu and Desktop shortcuts, and an entry in Settings > Apps so you can uninstall it. |
| **Administrator rights** | Never asked for, with one exception: if the game's folder is protected, switching on a feature that writes there shows one Windows prompt. |
| **Screen** | Text recognition on your own PC: for a scan or refinery picture, while a refinery kiosk is open, and for your position on the map. With panels over the game switched on, it also looks at the screen for about ten seconds to find the edge of a ship's dash (only that outline is kept), keeps checking for that outline so the panels go away in the outside view, and keeps one picture of each cockpit you arrange, on your PC. After you ask for a hangar, it looks at the game's window a few times a second for your hangar's sign, until you've landed, switch the line off, or ten minutes have passed without finding it. Never the rest of your desktop. Those pictures stay in memory and aren't kept, unless you press "Save what it just saw": then the last few go into a folder on your PC. |
| **Clipboard** | While the map or crew sharing is in use, it looks for a position copied with `/showlocation`. It also picks up a snip you take from the app. |
| **Over the game** | A see-through window on top of the game. The panels are **off** until you switch them on. The line to your hangar is **on**: when the game's log says you were given a hangar, it shows the way, until you switch it off in Cockpit › While you play › Over the game. It also shows a landing spot when you ask for one. Mouse and keys go to the game, except while you arrange the panels. Recordings and streams show the panels, unless you tick "Keep them out of recordings". |
| **Keyboard and mouse** | Its own shortcuts, left clicks while a refinery kiosk is open, and whether you hold the look-around key or your talk button. It doesn't record what you type. |
| **Microphone** | Only for voice commands, while you hold the talk button, or while "Find my mic" runs. The speech is recognised on your PC by sherpa-onnx, an open-source listener, or by Windows until that's there. No sound is saved or sent. |
| **Game files it reads** | `Game.log` and its backups, your key settings, and names and models from `Data.p4k`. |
| **Game files it changes** | Only when you press the button for it: Star Lens (`global.ini` and one line in `user.cfg`), the position text (one line in `user.cfg`), and a control profile you save. |
| **Game telemetry** | The game's own local telemetry service, if you connect it. It stays in memory on your PC and is never sent to us, your crew or anyone else. |
| **Ship buttons** | Sent through the game's own service for apps: one press or spoken phrase, one action. One exception: saying "flight ready" also switches on thrusters, shields and weapons if they're still off. |

## On the internet

| Address | Why |
|---|---|
| `api.github.com`, `github.com` | Updates. With voice commands on, also the voice listener and its English model, once (24 MB, from the makers' page `k2-fsa/sherpa-onnx`). They are checked against fixed fingerprints. |
| `bbqlvdyvunhozlzpyjea.supabase.co` | Star Feed, crew and orgs: your account, what you post, and your online status. While you're signed in it also saves a copy of your app data to your account once a day, and shares the prices of your own trades with other pilots without showing your name. Price sharing is **on** until you switch it off under the price list in Star Hauling. The daily copy is **on** until you switch it off in Star Feed under Edit profile, where you can also delete the saved copy or your whole account. A crew you join sees your name, ship and the place you picked, and your live position and gear only if you switch that on. |
| `api.star-citizen.wiki`, `starcitizen.tools` | Item, ship and blueprint details |
| `api.uexcorp.space` | Trade and shop prices |
| `status.robertsspaceindustries.com` | Whether the game's servers are up |
| `cdn.jsdelivr.net` | Tesseract, an open-source text reader, if Windows' own can't be used. The download is checked against a fixed fingerprint. |
| Twitch, YouTube, Kick, Spotify, SoundCloud, GIPHY, Tenor | Streams, music and GIFs shown in the app |

Links you click open in your own browser.

## On your home network

Star Cockpit for phones and tablets is **off** until you turn it on. Then it opens port 47832 to your own network only. A device must be paired with a one-time code, messages are encrypted, and a device can't press buttons until you allow it. The rest of the app only answers your own PC (`127.0.0.1`).
