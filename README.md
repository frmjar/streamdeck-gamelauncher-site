# Game Launcher for Stream Deck

**Website:** <https://frmjar.github.io/streamdeck-gamelauncher-site/>

This repository hosts the plugin's public issue tracker and the published support and privacy
pages. The plugin source code is private; only the website is served from here.

Windows plugin that **detects the games installed on your PC** and fills a Stream Deck profile with them, one game per key. It works with any keypad layout and includes a **Games** profile for every hardware model: Mini, Stream Deck / MK.2, XL, +, Neo, Studio, + XL and Galleon 100 SD.

![Launcher panel](docs/panel.png)

*Property inspector with sample data.*

![Keys with game artwork](docs/teclas.png)

*Each game gets its own key; the executable icon is used when available, with the Steam cover as fallback.*

## Features

- Detects games from **Steam** (including libraries on other drives), **Epic Games**, **GOG**, **Ubisoft Connect**, **EA App**, **Battle.net**, **Riot Games** and **Xbox / Game Pass**.
- The **Games** profile fills itself: each game takes a key, with automatic pagination when there are more games than keys.
- Keeps each game in a stable position. New games take the next free key.
- **Pin** a game to a key; the rest stay automatic.
- **Search**, store filters and **manual games** (`.exe`, `.lnk`, `.url`, `.bat`, `.cmd`).
- **Open** a game from the panel to test it.
- Optional **profile and page switch** after launching a game: one shared in-game profile for many games.
- Runs locally: no account, no API key and no telemetry. Steam covers are downloaded and cached.

## Requirements

- Windows 10 or 11.
- Stream Deck **7.1 or later**. A Galleon 100 SD must be in **Stream Deck mode**.
- Node.js 24 only to build the plugin. The plugin runs on the Node.js 24 bundled with Stream Deck.
- PowerShell 5.1 (included with Windows) to read the registry and open the file picker.

## Install

Install the plugin from Marketplace or double-click the `.streamDeckPlugin` file, then:

1. Open the Stream Deck app.
2. Choose the **Games** profile in the profile selector.
3. The keys fill themselves. Press a game key to launch it.

If the profile does not appear, import the one for your device from
`com.frmjar.gamelauncher.sdPlugin\profiles\`: `Games` (Galleon),
`Games-StreamDeck`, `Games-Mini`, `Games-XL`, `Games-Plus`, `Games-Neo`,
`Games-Studio` or `Games-PlusXL`.

The **Launch game** action is also in the actions panel if you want to add a
manual key or use the plugin in another profile.

## Using the property inspector

- **Automatic key N**: the key shows slot N and the library assigns the game.
- **Assign / pin**: click a game to pin it to the key. It shows as `PINNED`.
- **Back to automatic**: removes the pinned game and returns the key to its slot.
- **Search / Filters**: filter by name or by store.
- **Open**: launches the game now to test it.
- **Rescan games**: scans every store again (↻ next to “Library” or the button at the bottom).
- **Add .exe or shortcut**: adds a game the scanner did not find and pins it.
- **After launch**: optional profile and page to activate when the game launches. See below.

### Switch to another profile after launching

Useful when most games share one in-game profile (with its own dials). The setting
is per key: choose the same profile on every game key if they share it.

- Choose the profile in **After launch**. **Page** selects the page, or **Last used** keeps it.
- The list shows the profiles of the same device. Profiles linked to another plugin cannot be selected.
- The first time, the plugin links the profile to Game Launcher so Stream Deck allows the switch. If it does not switch, restart Stream Deck once.
- A linked **Smart Profile** stops switching automatically with its app; **Unlink** restores it.

The switch only happens when the game is launched from the Stream Deck.

### More games than keys

- **Page 1**: every key except the bottom-right one, plus **More games**.
- **Last page**: games plus **Back** on the bottom-left.
- **More pages**: **Back** and **More games** on the bottom corners.
- Pinning a game to a navigation key stops that key navigating; **Back to automatic** restores it.

## Stores and launch methods

| Store | Detection | Launch |
| --- | --- | --- |
| Steam | `libraryfolders.vdf` and `appmanifest_*.acf` | `steam://rungameid/<appid>` |
| Epic Games | `.item` manifests and `LauncherInstalled.dat` | Epic protocol |
| GOG | GOG Galaxy registry keys | Game executable |
| Ubisoft Connect | `Ubisoft\Launcher\Installs` keys | `uplay://launch/...` |
| EA App | `Electronic Arts\EA Games` keys | Executable by heuristic |
| Battle.net | `Blizzard Entertainment` keys | Executable or `battlenet://` |
| Riot Games | `RiotClientInstalls.json` | Riot Client |
| Xbox / Game Pass | `XboxGames` and Appx packages | `shell:AppsFolder\...` |
| Manual | File picker | Executable or shortcut |

EA App and Ubisoft Connect are the most variable. If a game does not launch,
test it with **Open** and add it manually if needed.

## Data

Most of the plugin's data is in `%LOCALAPPDATA%\GameLauncherSD\`:

- `library-cache.json`, `manual-games.json`, `slot-map.json`, `page.json`,
  `config.json`, `artwork\`.

The game and **After launch** settings of each key are stored in the Stream Deck
profile itself. Linking a profile writes `InstalledByPluginUUID` in its
`manifest.json` under `%APPDATA%\Elgato\StreamDeck\ProfilesV3`; **Unlink** removes
it.

To reserve a key for a fixed action (for example Home), add its 0-based slot to
`config.json` and restart the plugin:

```json
{ "reservedSlots": [10] }
```

Slots depend on the device layout. On a 3 × 4 device, `10` is the bottom-middle
key (the 11th); on other models, count by columns and rows.

## Troubleshooting

- **Plugin does not appear**: restart Stream Deck.
- **Panel is blank**: check `%APPDATA%\Elgato\StreamDeck\Plugins\com.frmjar.gamelauncher.sdPlugin\logs\`.
- **A game is missing**: press ↻. Disconnected drives are not scanned. Add it with **+ Add**.
- **A game does not launch**: try **Open**; some games need their launcher. Add the shortcut manually.
- **Icon or cover missing**: delete `%LOCALAPPDATA%\GameLauncherSD\artwork` and reopen the profile.
- **Page navigation missing**: it only appears when there are more games than keys.
- **Profile does not switch**: pick it again in **After launch**, restart Stream Deck once and test. If it still fails, try another profile.
- **PowerShell blocked**: a GPO can block the registry scan and the file picker; Steam, Epic and Riot keep working.

## Notes

- The plugin does not modify games or launchers: it reads their manifests and
  registry and runs the launch command.
- The plugin does not change the dials: the target profile uses whatever dial
  actions you configured there.
- Uninstalling the plugin does not delete the linked profiles. Use **Unlink** if
  you want to remove the mark from a profile.
- Profiles cover every hardware keypad model. Stream Deck Mobile, Virtual Stream
  Deck and Pedal use variable or non-key layouts; add the **Launch game** action
  manually.
- Tested with Stream Deck 7.6.1 and the Galleon 100 SD; profiles for the rest of
  the keypad models are included.

## Privacy

Game Launcher does not collect personal data. See [PRIVACY.md](PRIVACY.md) or
<https://frmjar.github.io/streamdeck-gamelauncher-site/privacy.html>.

## Support

See [SUPPORT.md](SUPPORT.md) or
<https://frmjar.github.io/streamdeck-gamelauncher-site/support.html>.

Bugs and feature requests go to the issue tracker:
<https://github.com/frmjar/streamdeck-gamelauncher-site/issues>.

## License

MIT — see [LICENSE](LICENSE).
