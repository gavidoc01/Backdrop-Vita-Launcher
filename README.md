
![Backdrop: your library, their art, your Vita's screen](pictures/banner.jpg)

# Backdrop-Vita-Launcher

A console-style game launcher for the PS Vita. It puts your Vita games, ports, PSP and PS1 bubbles, RetroArch ROMs and homebrew in one place, with a full-screen picture behind the game you pick.

Version 2.02, by Gavidoc01. Tested on a PS Vita 1000 and a PS Vita 2000.

## Pictures

<img width="432" alt="Ratchet &amp; Clank Collection on the Home tab" src="pictures/ratchet-and-clank.png" />
<img width="432" alt="Muramasa Rebirth on the Home tab" src="pictures/muramasa-rebirth.png" />
<img width="432" alt="Sly Cooper: Thieves in Time on the Home tab" src="pictures/sly-cooper.png" />
<img width="432" alt="Lumines Electronic Symphony on the Vita tab" src="pictures/lumines.png" />
<img width="432" alt="The options menu" src="pictures/options-menu.png" />
<img width="432" alt="The options menu offering an update" src="pictures/update-menu.png" />

These and the banner were made on a computer from Backdrop's own screens. Game covers and art belong to their owners and don't come with Backdrop.

On a real PS Vita:

<img width="432" height="324" alt="IMG_4951" src="https://github.com/user-attachments/assets/b7e0921a-5629-4eae-b7ca-18082e2fe8e0" />
<img width="432" height="324" alt="IMG_4954" src="https://github.com/user-attachments/assets/491d2473-0ba8-4e67-abd0-a9627d25dfcb" />
<img width="432" height="324" alt="IMG_4953" src="https://github.com/user-attachments/assets/ceae4fa5-6457-4f30-bc66-025c9bcbedd6" />
<img width="432" height="324" alt="IMG_4956" src="https://github.com/user-attachments/assets/b14d50ce-733c-42c7-b121-b224b3cee302" />
<img width="432" height="324" alt="IMG_4955" src="https://github.com/user-attachments/assets/34d02371-6217-40a4-b481-d66df1b243ba" />

## What it does

- Finds your games and sorts them into tabs, with favorites and recently played first
- Downloads covers, backgrounds, descriptions and release years over Wi-Fi
- Shows play time if you use the TrackPlug or BetterTrackPlug plugin
- Plays its own music while you browse, or yours, with different music for each tab if you like
- Shows the time, battery and Wi-Fi strength
- Can draw its home screen icon from your own games
- Can open by itself when the Vita starts, or after you close a game
- Finds and installs its own updates
- Works with buttons or touch, and needs no computer after it's installed

Backdrop comes with no games, ROMs, game art or API keys.

## Install

1. Back up your memory card.
2. In HENkaku Settings, turn on **Enable Unsafe Homebrew**. Backdrop needs it to list and start your games.
3. Copy `Backdrop.vpk` to your Vita and install it with VitaShell. Accept the extended permissions warning.
4. Open Backdrop.

## Updates

Each time it starts, once your games are on screen, Backdrop asks GitHub if there is a newer version. If there is, press Triangle and choose **Update to**. Backdrop downloads it, checks it, replaces only the files that changed and opens again. If it doesn't come back by itself, open it. If the new version can't start, Backdrop goes back to the one you had.

Your art, keys and favorites are in `ux0:data/Backdrop`, which an update leaves alone. A `config.lua` you've changed and an icon made from your own games stay too.

To turn that off, set `check_updates = false`. **Check for updates** in the Triangle menu still works.

2.01 can't update itself. If you have it, delete its bubble and install this VPK once. Your art, keys and favorites stay.

If an update ever goes wrong, delete the Backdrop bubble and install the newest `Backdrop.vpk` with VitaShell. Look in `ux0:data/Backdrop/update_log.txt` for the reason.

## Buttons

| Button | What it does |
|---|---|
| Left / Right | Browse |
| L / R | Change tab |
| X | Play |
| Square | Add to or remove from favorites |
| Triangle | Options: rename, move to another tab, hide, download art, website keys, open automatically, check for updates |
| Select | Download missing art and descriptions |
| Start | Look for new or removed games, and show hidden ones again |
| Up / Down | Music on or off / next track |

By touch, tap a game to pick it and tap again to play. Hold a game for its options. Swipe below the games to change tabs.

## Where games come from

| Kind | How Backdrop finds it |
|---|---|
| Vita games, ports, homebrew | Everything installed in `ux0:app` |
| PSP and PS1 | Games with an Adrenaline bubble |
| ROMs | Needs RetroArch. Put them in `ux0:data/Backdrop/roms/<system>` or `uma0:data/Backdrop/roms/<system>` |

The systems are `nes`, `snes`, `gb`, `gbc`, `gba`, `genesis`, `sms`, `gg`, `pce`, `arcade` and `ps1`. Press Start after you add games.

## Downloading art

Connect to Wi-Fi and press Select. Art you added yourself is never replaced.

- **Vita, PSP and PS1 covers** are found by title ID.
- **ROM covers** are found by file name, so names like `Super Metroid (USA).sfc` work best. Arcade ROMs aren't supported.
- **Backgrounds** come from the game itself, then SteamGridDB, then the Steam store.
- **Descriptions** come from Wikipedia, TheGamesDB, Steam, DuckDuckGo and Wikidata. The source is shown on screen.

If a game gets the wrong art, rename it with Triangle and choose **Redownload art & info**. If something goes wrong, look in `ux0:data/Backdrop/download_log.txt`. Keys are never written in it.

If downloads are slow, press Triangle and choose **Speed check**. Some memory cards take many seconds to make each new file, and that shows it.

### Free website keys (optional)

SteamGridDB finds many more backgrounds, and TheGamesDB finds more descriptions. Each needs your own free key.

1. For SteamGridDB, sign in at steamgriddb.com and create a key under Preferences > API. For TheGamesDB, request one on their site.
2. In Backdrop, press Triangle, choose **Website keys**, and type it in. Backdrop tests it right away.

On a computer, it's easier to save each key by itself in a text file:

- `ux0:data/Backdrop/steamgriddb_key.txt`
- `ux0:data/Backdrop/thegamesdb_key.txt`

Keep your keys private.

### Safe connections

Backdrop checks that each secure website is genuine before it sends or downloads anything. That needs the right date and time on your Vita. If every site is refused, check those first.

Backdrop contacts only the sites it gets art and descriptions from, and GitHub to look for updates. GitHub is told only which version of Backdrop is asking. The other sites get the names or title IDs of the games it's looking up, and your key if the site needs one. It doesn't collect anything about you.

## Your own art and music

Save pictures as PNG, named after the title ID or the ROM's file name:

- Covers: `ux0:data/Backdrop/covers/TITLEID.png` or `covers/snes/ROM NAME.png`
- Backgrounds: the same names in `ux0:data/Backdrop/backgrounds/`. 960x544 is the best size.
- Music (mp3, ogg, opus or wav): `ux0:data/Backdrop/music/`. For music in one tab only, use a folder inside it such as `music/vita`, `music/psp` or `music/home`.

## Opening Backdrop automatically

The first time it starts, Backdrop asks if you'd like it to open when the Vita starts, after you close a game, or both. To change that later, press Triangle and choose **Open automatically**.

This uses [Return to Launcher](https://github.com/jimbob4000/Vita-Return-to-Launcher) 1.3.0 by jimbob4000, a separate plugin that comes with Backdrop. Its author has only tested it on firmware 3.65. Backdrop's part has been tested on a real Vita. Read the way back below first. If you say yes, Backdrop:

1. Saves a copy of your plugin list as `config_backdrop_backup.txt`, next to the list itself (`ux0:tai/config.txt` if you have one, otherwise `ur0:tai/config.txt`)
2. Copies the plugin to `ur0:tai/` and adds one line to the list
3. Checks the list, and puts the old one back if anything else changed

If you already use Return to Launcher, only its settings change. If you have another plugin that opens a launcher, Backdrop leaves everything alone, because two at once can freeze the home screen.

Plugins only load after HENkaku or taiHEN is running. If you have to start HENkaku yourself after each restart, Backdrop can't open before then.

- **To skip it once,** hold Up on the D-pad while the Vita starts.
- **If the home screen doesn't start properly,** turn the Vita off and hold L while you turn it on. That is meant to skip all plugins. Then, in VitaShell, make an empty folder called `off` in `ux0:data/ReturnToLauncher`, or take the `return-to-launcher.suprx` line out of the plugin list.

## Settings

Edit `ux0:app/BKDP00001/config.lua` in VitaShell, then restart Backdrop. Each setting has a note next to it. Installing an update puts the original settings back. To keep yours, put them in `ux0:data/Backdrop/settings.lua` instead, like this:

```lua
return { clock24 = true, music_volume = 40 }
```

## Remove

If Backdrop opens automatically, turn that off first: press Triangle, choose **Open automatically**, then **Remove the plugin** or **Never**. Then delete the bubble in the usual way. To remove your art, keys, favorites and ROMs too, delete `ux0:data/Backdrop`.

## License and credits

Copyright (C) 2026 Gavidoc01. Backdrop is free software under the GNU General Public License, version 3 (GPL-3.0). It comes with no warranty.

Backdrop was made with Claude, Anthropic's AI assistant. Claude wrote the code and made the music and the rest of the artwork. The start page background was made with ChatGPT. The author decided how it should work and tested it on real Vitas.

Backdrop runs on a changed version of [lpp-vita](https://github.com/Rinnegatamante/lpp-vita) by Rinnegatamante, based on [jimbob4000's fork](https://github.com/jimbob4000/lpp-vita) for RetroFlow. It also uses code by cy33hc and xerpi. Everything it includes is listed in `licenses/THIRD-PARTY.txt`, and the full source is in `Backdrop-2.02-source.zip`.

Covers come from the HexFlow covers archive kept by jimbob4000 and from libretro's thumbnail server. Other art and text come from SteamGridDB, Steam, Wikipedia, Wikidata, DuckDuckGo and TheGamesDB. These services aren't partners of Backdrop, and the art belongs to its owners.

Backdrop is a fan-made project. It isn't made or approved by Sony. PlayStation, PS Vita and PSP are trademarks of Sony Interactive Entertainment.

