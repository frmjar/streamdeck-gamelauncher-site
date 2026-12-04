# Game Launcher for Stream Deck

**Website:** <https://frmjar.github.io/streamdeck-gamelauncher-site/>

Windows plugin that **detects the games installed on your PC** and fills a Stream Deck profile with them, one game per key. It works with any keypad layout and includes a **Games** profile for every hardware model: Mini, Stream Deck / MK.2, XL, +, Neo, Studio, + XL and Galleon 100 SD.

![Property inspector](docs/panel.png)

*The real property inspector, including the After launch setting.*

![Keys with game artwork](docs/teclas.png)

*Detected games on the Stream Deck keys; the executable icon is used when available, with the Steam cover as fallback.*

## Features

- Detects games from **Steam** (including libraries on other drives), **Epic Games**, **GOG**, **Ubisoft Connect**, **EA App**, **Battle.net**, **Riot Games** and **Xbox / Game Pass**.
- The **Games** profile fills itself: each game takes a key, with automatic pagination when there are more games than keys.
- Finds covers for games from other stores by searching Steam's public catalog by name; falls back to the game icon when there is no match. For very recent Steam releases with no cover on Steam's CDN yet, the artwork is taken from the local Steam library cache.
- Keeps each game in a stable position. New games take the next free key; keys used by other actions (Home, Multi Action, folders, other plugins) are reserved automatically, without configuration.
- **Pin** a game to a key; the rest stay automatic.
- **Search**, store filters and **manual games** (`.exe`, `.lnk`, `.url`, `.bat`, `.cmd`); remove a manually added game with its **×** button.
- **Open** a game from the panel to test it.
- Optional **profile and page switch** after launching a game: one shared in-game profile for many games.
- On devices with a dial screen (**Galleon 100 SD, Stream Deck + and + XL**), the whole screen shows one game at a time with its **cover or main image**, spanning every segment: rotate a dial to browse and press or tap to launch.
- Runs locally: no account, no API key and no telemetry. Cover art is looked up in Steam's public catalog and cached.

## Requirements

- Windows 10 or 11.
- Stream Deck **7.1 or later**. A Galleon 100 SD must be in **Stream Deck mode**.
- PowerShell 5.1 (included with Windows).

## Install

Install the plugin from Marketplace or double-click the `.streamDeckPlugin` file, then:

1. Open the Stream Deck app.
2. Choose the **Games** profile in the profile selector.
3. The keys fill themselves. Press a game key to launch it.

If the profile does not appear, import the matching file from the plugin's
`profiles` folder: `Games` (Galleon), `Games-StreamDeck`, `Games-Mini`,
`Games-XL`, `Games-Plus`, `Games-Neo`, `Games-Studio` or `Games-PlusXL`.

The **Launch game** and **Game dial** actions are also in the actions panel if
you want to add a manual key or use the plugin in another profile.

## Using the property inspector

- **Automatic key N**: the key shows slot N and the library assigns the game.
- **Assign / pin**: click a game to pin it to the key. It shows as `PINNED`.
- **Back to automatic**: removes the pinned game and returns the key to its slot.
- **Search / Filters**: filter by name or by store.
- **Open**: launches the game now to test it.
- **Rescan games**: scans every store again.
- **Add .exe or shortcut**: adds a game the scanner did not find and pins it.
- **Remove a manual game**: each manually added game has an **×** in the list;
  click it and confirm to remove it from the library.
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
- Games are assigned only to keys that exist on the device; anything that does not fit continues on the next pages.
- Keys that already hold another action (Home, Multi Action, folders, other plugins) are detected and left untouched automatically. You do not need to reserve them by hand.

### Dial screen (Galleon 100 SD, Stream Deck + and + XL)

The **Games** profile for devices with dials shows one game at a time on the
whole dial screen, using the game's **cover or main image** (not the icon with
the name). The image is drawn once and split across the segments, so the
Galleon's four quadrants and the Stream Deck + / + XL strip form a single
picture.

- **Rotate** any dial to show the next or previous game.
- **Press** a dial or **tap** the screen to launch the game shown.
- The screen also advances to the next game automatically every 8 seconds;
  rotating resets the timer. The interval can be changed with
  `dialSlideSeconds` in `config.json` (between 2 and 120 seconds).

The dial screen has its own game, so browsing with the dials does not change
the keypad page.

If you already had the **Games** profile installed, import the new profile from
`profiles/` (or drag **Game dial** onto each dial) so the dials get the action.

## Troubleshooting

- **Plugin does not appear**: restart Stream Deck.
- **Panel is blank**: restart Stream Deck; if it persists, check the plugin log.
- **A game is missing**: press ↻. Disconnected drives are not scanned. Add it with **+ Add**. If there are more games than keys, it may be on another page behind **More games**.
- **A key never gets a game**: the key holds another action (Home, Multi Action, folder, other plugin) and is reserved automatically.
- **A game does not launch**: try **Open**; some games need their launcher. Add the shortcut manually.
- **Icon or cover missing**: delete `%LOCALAPPDATA%\GameLauncherSD\artwork` and reopen the profile. New Steam releases take their art from the local Steam library cache until Steam publishes it.
- **Page navigation missing**: it only appears when there are more games than keys.
- **Dial screen shows no game**: import the updated **Games** profile or drag **Game dial** onto each dial.
- **Profile does not switch**: pick it again in **After launch**, restart Stream Deck once and test. If it still fails, try another profile.
- **PowerShell blocked**: a GPO can block the registry scan and the file picker; Steam, Epic and Riot keep working.

## Notes

- The plugin only launches games; it does not modify them.
- After a profile switch, Game Launcher does not change the dials of the target profile: it uses whatever dial actions you configured there.
- Uninstalling the plugin does not delete the linked profiles. Use **Unlink** if you want to remove the mark from a profile.
- Profiles cover every hardware keypad model. Stream Deck Mobile, Virtual Stream Deck and Pedal use variable or non-key layouts; add the **Launch game** action manually.
- Tested with Stream Deck 7.6.1 and the Galleon 100 SD; profiles for the rest of the keypad models are included.

## Privacy

See the [privacy policy](privacy.html).

## Support

See [support](support.html) or open an issue at
<https://github.com/frmjar/streamdeck-gamelauncher-site/issues>.

## License

MIT — see [LICENSE](LICENSE).
