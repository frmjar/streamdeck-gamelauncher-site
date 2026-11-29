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

## Common issues

- **No games found**: press **Rescan games**. Games on a disconnected drive are
  not detected.
- **A game does not launch**: use **Open** to test it. Some games need their
  launcher; add the shortcut manually.
- **A game is missing**: add it with **+ Add .exe or shortcut**.
- **More games than keys**: use the **More games** key to change pages.
- **The profile does not switch**: choose it again in **After launch**, restart
  Stream Deck once and test. If it still fails, try another profile.
- **The panel is blank**: restart Stream Deck and check the plugin log at
  `%APPDATA%\Elgato\StreamDeck\Plugins\com.frmjar.gamelauncher.sdPlugin\logs\`.
- **The plugin does not appear**: restart Stream Deck.

## Report a problem

Include the Stream Deck version, device model, Windows version, the plugin log
and the store the game comes from.

Open an issue at
<https://github.com/frmjar/streamdeck-gamelauncher-site/issues> or email
frmanzanares@hotmail.com.

Do not include game saves or personal files; the log is enough.
