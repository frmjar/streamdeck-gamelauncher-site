# Privacy Policy

**Game Launcher for Stream Deck**  
Effective date: December 4, 2026

Game Launcher does not collect, store, transmit, or sell personal data. There is
no account, no sign-in, no analytics, and no telemetry.

## What the plugin accesses

To detect and launch games, the plugin reads local information on your computer:

- Game library manifests (Steam, Epic Games, GOG, Ubisoft Connect, EA App,
  Battle.net, Riot Games, Xbox / Game Pass).
- Windows registry keys used by those stores.
- Executable and shortcut paths you select manually.

This information stays on your device. The plugin's own data is stored only in:

```text
%LOCALAPPDATA%\GameLauncherSD\
```

## Stream Deck profile switching

If you choose a Stream Deck profile in the **After launch** setting, the plugin
writes `InstalledByPluginUUID` to that profile's `manifest.json` under
`%APPDATA%\Elgato\StreamDeck\ProfilesV3`. Stream Deck requires this mark before
a plugin is allowed to activate a profile. The plugin only reads the profile
metadata needed to list and switch (name, pages, device and ownership); it does
not read your keys, icons or settings, and nothing is sent off the device. Use
**Unlink** in the property inspector to remove the mark.

## Network requests

The plugin downloads game cover images from the public Steam CDN
(`cdn.cloudflare.steamstatic.com`). For games from other stores that do not
include a cover, it searches the public Steam catalog by game name
(`store.steampowered.com`) to find one. Those requests contain the game name, as
any web search request would. No cookies, identifiers, or personal data are
sent, and no other servers are contacted.

## Data deletion

Delete the folder below to remove the plugin's own files:

```text
%LOCALAPPDATA%\GameLauncherSD\
```

The plugin will rebuild its cache the next time it scans.

The profile mark described above is not inside that folder. Remove it with
**Unlink** in the property inspector before deleting the folder if you want to
undo every trace.

## Changes

If this policy changes, the updated version will be published at this URL with
a new effective date.

## Contact

Questions about this policy: frmjar@gmail.com
