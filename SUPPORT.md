# Support

## Requirements

- Windows 10 or 11.
- Stream Deck 7.1 or later.
- PowerShell 5.1 (included with Windows).

A Galleon 100 SD must be in **Stream Deck mode**. The plugin includes a profile
for every hardware keypad model; the matching one installs automatically. If it
does not appear, import the matching `Games*.streamDeckProfile` from the plugin's
`profiles` folder.

## Quick start

1. Install the plugin.
2. Choose the **Games** profile in Stream Deck.
3. The keys fill themselves with the detected games.

On devices with a dial screen (Galleon 100 SD, Stream Deck + and + XL), the
**Games** profile also shows one game at a time on the dial screen. Rotate a
dial to browse and press or tap to launch.

## Common issues

- **No games found**: press **Rescan games**. Games on a disconnected drive are
  not detected.
- **A game does not launch**: use **Open** to test it. Some games need their
  launcher; add the shortcut manually.
- **A game is missing**: add it with **+ Add .exe or shortcut**. If there are
  more games than keys, it may be on another page behind **More games**.
- **A key never gets a game**: the key holds another action (Home, Multi Action,
  folder, other plugin) and is reserved automatically. Game Launcher does not
  replace it.
- **More games than keys**: use the **More games** key to change pages.
- **The dial screen shows no game**: import the updated **Games** profile or drag
  **Game dial** onto each dial.
- **An icon or cover is missing**: delete `%LOCALAPPDATA%\GameLauncherSD\artwork`
  and reopen the profile. New Steam releases use the local Steam library cache
  until Steam publishes the artwork.
- **The profile does not switch**: choose it again in **After launch**, restart
  Stream Deck once and test. If it still fails, try another profile.
- **The panel is blank**: restart Stream Deck and check the plugin log at
  `%APPDATA%\Elgato\StreamDeck\Plugins\com.frmjar.gamelauncher.sdPlugin\logs\`.
- **PowerShell is blocked**: a GPO can stop the registry scan and the file
  picker; Steam, Epic and Riot Games keep working.
- **The plugin does not appear**: restart Stream Deck.

## Report a problem

Include the Stream Deck version, device model, Windows version, the plugin log
and the store the game comes from.

Open an issue at
<https://github.com/frmjar/streamdeck-gamelauncher-site/issues> or email
frmjar@gmail.com.

Do not include game saves or personal files; the log is enough.
