# GameNexumVita v1.1

An all-in-one suite and optional LiveArea replacement for the PS Vita, in the design of the GameNexum app.

> **Made with AI:** GameNexumVita was created entirely with AI (Claude by Anthropic). I (Paxrisen) only contributed the ideas and tested every build on a real PS Vita.

**Download:** see [Releases](../../releases) → `GameNexumVita_v1.1.vpk`
From v1.1 on the app updates itself: it checks this page at start-up (**Info → Settings → App update**).

## Features
- **Home dashboard:** last played game, recently played, quick start
- **Games:** all installed games and apps in 13 categories, launched directly (grid or list)
- **Arcade:** Doom running inside the app (needs your own doom.wad / doom2.wad / plutonia.wad / tnt.wad in `ux0:data/GameNexumVita/doom/`), Snake, Pong against the Vita and FreeCell (Microsoft deal numbers, undo)
- **Trophies:** all trophies stored on your Vita, with grades, icons and descriptions, sortable by name or date
- **Medals:** for Raptor Vita Port, C2-Vita and OpenRCT2Vita
- **Social Hub (experimental):** activity feed, friends and messages read from the data stored on your Vita
- **Media:** photo gallery (albums, slideshow, zoom), music player (MP3, OGG, FLAC, WAV, MIDI), video player (MP4 H.264, up to 1920×1088)
- **YouTube inside the app:** home feed, search with channels, channel pages, subscribe, subscriptions, history, Google login, 720p, comments (experimental), no ads
- **Notes**, **calendar** with public holidays for 10 countries, **weather** (Open-Meteo)
- **Files:** all partitions, multi-select, copy / move / delete, VPK install, USB mode, FTP server
- **PS button:** opens a controls window with Sleep / Restart / Power off (replaces the quick menu while the app runs)
- **Settings:** dark / light theme, seasonal designs, sidebar or top bar, German / English, startup sound, app update
- **Optional LiveArea replacement (GNXV Helper plugin + kernel module):**
  - boots straight into GameNexumVita, without LiveArea sounds, with the app picture and a loading bar
  - returns to the app after a game
  - **pause menu:** press PS in a game started from the app, hold △ to close the game and go straight back
  - hold **L** while the Vita boots to skip the helper

## What's new in v1.1
PS button controls window with power options · Pong and FreeCell · trophies sortable · L/R switches categories straight from the menu · hint bar removed for more space · LiveArea replacement without sounds, boot picture, pause menu to close games · new YouTube section (channels, channel search, subscribe, comments) · built-in auto updater · faster start-up · all Vita game icons load · fixes (VPK install dialog, Pong).

## Requirements
PS Vita or PS TV with HENkaku / Ensō (taiHEN). Enable *unsafe homebrew* in the HENkaku settings.

## Install
1. Copy `GameNexumVita_v1.1.vpk` to your Vita and install it with VitaShell (or update from inside v1.0 via the file manager).
2. Optional LiveArea replacement: in the app go to **Info → Settings** → enable **Autoboot**, then reboot.
   Coming from v1.0: switch Autoboot **off and on again** once (this adds the new kernel module), then reboot.
3. Optional: enable **Loading picture + pause menu** in the settings for the boot picture and the pause menu.

Media folders: photos `ux0:picture`, music `ux0:music`, videos `ux0:video` (or the `pictures`, `music`, `video` folders inside `ux0:data/GameNexumVita/`).

## Source code
GameNexumVita contains GPL-licensed components, so the complete corresponding source code of each release is attached to the release as `GameNexumVita_v1.x_source.zip`.

## License & credits
GameNexumVita as a whole is distributed under the **GNU GPL v3.0** (see `LICENSE`). Third-party parts and their licenses (full texts in `licenses/`):

| Component | License |
|---|---|
| ViTube by shorelight82 (YouTube backend), vita-hw-decoder, vita-https | GPL-3.0-only |
| FFmpeg n6.0 with the h264_vita backend from wiliwili | LGPL-2.1+ / GPL-3.0 |
| libcurl | curl license |
| Mbed TLS | Apache-2.0 |
| jansson | MIT |
| zlib, Zstandard | zlib, BSD |
| doomgeneric / Chocolate Doom (id Software, Simon Howard and others) | GPL-2.0-or-later |
| Nuked OPL3 | LGPL-2.1+ |
| Freedoom GENMIDI instrument bank | BSD-3-Clause |
| SDL2 | zlib |
| dr_mp3 / dr_flac / dr_wav, stb_vorbis | public domain / MIT |
| Work Sans font | SIL OFL 1.1 |
| VPK install and USB mode based on VitaShell by TheFloW | GPL-3.0 |
| LiveArea cover idea: NoLiveArea by dekiller82 (VitaXMB) | GPL-3.0 |
| Ideas for hiding the LiveArea: Vita Return to Launcher by jimbob4000 | MIT |
| taiHEN stubs (yifanlu) | MIT |
| stb_image (Sean Barrett) | public domain / MIT |
| Weather data: Open-Meteo | CC BY 4.0 |

No Doom game data is included. GameNexumVita is a fan project and not affiliated with Sony Interactive Entertainment, Google/YouTube or id Software.

If you want to track progress more closely, give feedback, or join the discussion: 🔗 Discord Community: https://discord.com/invite/xkSFYMCgHH

## Links
- Discord: https://discord.com/invite/xkSFYMCgHH
- GameNexum: https://github.com/Paxrisen/GameNexum
