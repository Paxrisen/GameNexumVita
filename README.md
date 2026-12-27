# GameNexumVita v1.4.4

![GameNexumVita](images/banner.png)

An all-in-one suite and optional LiveArea replacement for the PS Vita, in the design of the GameNexum app.

> **Made with AI:** GameNexumVita was created entirely with AI (Claude by Anthropic). I (Paxrisen) only contributed the ideas and tested every build on a real PS Vita.

**Download:** see [Releases](../../releases) → `GameNexumVita_v1.4.4.vpk`
The app updates itself: it checks this page at start-up (**Settings → About & update**). Coming from v1.2 or v1.3: please install the latest version once by hand – the updater of those versions could not download big releases.

## Screenshots
| Home | Profile | Game window |
|---|---|---|
| ![Home](images/home.png) | ![Profile](images/profile.png) | ![Game window](images/window.png) |

| News | Side menu | ROMs |
|---|---|---|
| ![News about my ports](images/news.png) | ![Side menu](images/games.png) | ![ROMs](images/romlist.png) |

| Settings | Backgrounds | Chess |
|---|---|---|
| ![Settings](images/settings.png) | ![Backgrounds](images/backgrounds.png) | ![Chess](images/chess.png) |

| Camera | Music with covers | Date & time |
|---|---|---|
| ![Camera](images/camera.png) | ![Music with covers](images/media.png) | ![Date and time](images/clock.png) |

| Web radio | Music in full screen | Storage |
|---|---|---|
| ![Web radio](images/radio.png) | ![Music in full screen](images/visual.png) | ![Storage](images/storage.png) |

| Browser | Calc | FreeCell |
|---|---|---|
| ![Browser](images/browser.png) | ![Calc](images/calc.png) | ![FreeCell](images/freecell.png) |

![Dark, light or your colour](images/look.png)

*Rendered from the app itself with invented demo games.*

## Features
- **Start page:** chosen game with picture and play time, recently played games and tiles for **news about my ports**, weather, events, play time, level, trophies, medals, music, YouTube, storage, notes and alarm – hide and move them as you like
- **Your own look:** dark or light with any accent colour, eight backgrounds or your own photo, seasonal designs for Halloween, Christmas, New Year and Easter
- **Games:** all installed games and apps in categories (your own order, **own categories** with an icon, optional genres), launched directly (grid or list), **play time** for every game started from the app, a **game window** with picture, play time and trophies before the start
- **ROMs:** pick the folders with your ROMs, choose an installed emulator per console and start them right from the launcher – with covers. Works with RetroArch, Emu4Vita++, Azahar, DSVita, NooDS, DaedalusX64, Flycast, PCSX AwO and FAKE-08 (no ROMs or emulators are included)
- **PSP and PSone:** games in Adrenaline's folders (ISO, CSO, PBP) appear under PSP and PSOne and start without a bubble, Adrenaline is required – see step 5 below
- **Assistant:** answers small questions about your games, play time, weather and settings, without internet
- **Arcade:** Doom running inside the app (**Freedoom 1 & 2 included**, or your own doom.wad / doom2.wad / plutonia.wad / tnt.wad in `ux0:data/GameNexumVita/doom/`), **OpenTyrian** (freeware Tyrian 2.1 included), Snake, Pong against the Vita, FreeCell, Solitaire, Minesweeper, chess against the Vita and Sudoku
- **Trophies:** all trophies stored on your Vita, with grades, icons, descriptions, **earned status and progress**, sortable by name or date
- **Medals:** for Raptor Vita Port, C2-Vita, OpenRCT2Vita and Z-Vita
- **Social Hub (experimental):** friends list, activity feed and messages read from the data stored on your Vita (the app never signs in to PSN)
- **Camera:** take photos and videos with both cameras of the Vita, with self-timer, zoom and effects; the shutter sound can be made quieter or switched off
- **Media:** photo gallery (albums, slideshow, zoom), music player (MP3, OGG, FLAC, WAV, MIDI) with **album covers** from your files or the internet, **web radio** (stations by country and genre, search, favourites, song titles), music and radio in **full screen** with 24 moving pictures, video player (MP4 H.264, up to 1920×1088). **Rename and delete** files right there; new files show up without a restart
- **YouTube inside the app:** endless home feed, **Shorts** (portrait mode) and a **Live** section matched to your interests, search with channels, channel pages, subscriptions, history, **watch later** (synced with your account), Google login, 720p, **like & subscribe** in the player, **read and write comments**, read the live chat, no ads
- **Browser:** reading view, news feeds, bookmarks, find on page, forms and downloads (no JavaScript – a button opens the page in the Vita browser)
- **Office:** **Writer** for Word files (.docx, .odt) and **Calc** for Excel files (.xlsx, .csv) with 45 functions – originals are never overwritten
- **Backup:** saves of Vita games, PSP games and homebrew, plus one backup of the whole launcher
- **Search** across games, settings, notes, events, media, trophies and files
- **Storage:** which games and folders take up the most space
- **Date & time:** set the clock, time zone and daylight saving time of the Vita, by hand or from the internet
- **Alarm clock, timer and stopwatch** (they ring while the app is open)
- **Notes**, **calendar** with public holidays for 10 countries, **weather** (Open-Meteo, °C or °F)
- **Files:** all partitions, multi-select, copy / move / delete, text editor, hex view, unpack ZIP, VPK install, USB mode, FTP server
- **GitHub:** download and install VPKs straight from **GitHub releases** (shows which version you have installed)
- **Calculator**
- **PS button:** opens a controls window with LiveArea / Sleep / Restart / Power off (replaces the quick menu while the app runs)
- **Profile:** own name and avatar or your PSN profile, souls level from medals **and trophies**, games completed to 100%, statistics, **look back at your play time** by week and year
- **Info:** links with QR codes, full update history, list of all projects used
- **Status bar:** battery with percent, Wi-Fi symbol with signal strength
- **Settings** sorted into categories: personalization, brightness, hide and reorder menu entries, analogue or digital clock, sidebar or top bar, new or classic side menu, **English / German / Spanish / French / Portuguese (Brazil)**, start sound and background music, app update
- **Optional LiveArea replacement (GNXV Helper plugin + kernel module):**
  - boots straight into GameNexumVita, without LiveArea sounds, with the app picture and a loading bar
  - returns to the app after a game
  - **pause menu:** press PS in a game started from the app, hold △ to close the game and go straight back (extra switch for ports that use all memory)
  - always returns to the launcher, also after emulators and ports that close themselves
  - hold **L** while the Vita boots to skip the helper

## What's new in v1.4.4
![New in 1.4.4](images/features144.png)

- **Camera:** take photos and videos with the front and back camera. They appear under Photos and Videos right away. Photos and videos have their own quiet sounds, with five volumes or off (SELECT)
- **Date & time:** set the clock, time zone and daylight saving time of the Vita in the launcher, by hand or from the internet (**Settings → Time & calendar**)
- **Media:** delete and rename photos, music and videos with □. New and deleted files show up without a restart
- **Album covers:** covers inside your music files are shown, missing ones can be downloaded
- **PSP and PSone games** from Adrenaline's folders now start reliably. A small XMB plugin, which the launcher sets up by itself, starts the game
- **GitHub:** the side menu shows the installed version next to each name again

## What's new in v1.4.3
- **News on the start page:** see what is new in all of my Vita ports, with the release notes from GitHub. One button takes you to the download
- **New languages:** Spanish, French and Brazilian Portuguese, next to English and German
- **New side menu:** categories, tabs and drives now stand on the left. If you prefer the old menu, switch to **Classic** in the settings
- **PSP and PSone games without a bubble (experimental):** games from Adrenaline's folders appear in their categories and start directly
- **Assistant:** answers small questions like "What should I play?" or "How much did I play this week?" – works offline
- **Files:** open, edit and save text files, hex view, unpack ZIP files, play music and videos
- **Weather:** °F, mph and inches for the USA, or whichever units you choose
- **Browser:** reads news feeds and finds the text of more JavaScript pages
- **Radio** shows station pictures · **updates** show a progress bar · help for ROM file types and a short setup at the first start
- Clearer explanation when YouTube blocks your connection

## What's new in v1.4.2
- **ROMs:** compressed 3DS games made by Azahar are found now (`.zcci`, `.zcxi`, `.z3dsx`). Your ROM folders are searched once more after the update
- **Medals:** Z-Vita has its own sign for 100%
- **Fixed:** name and picture overlapped at the top of a game's medal page

## What's new in v1.4.1
![New in 1.4.1](images/features.png)

- **New look for the whole app:** redrawn windows, cards and lists and a new font. Pick dark or light and any colour, and everything follows it
- **Eight backgrounds** in your colour, or **your own photo**. **Seasonal designs** redrawn, with background, colours and decoration switched separately
- **New start page** with tiles you can hide and move · **settings** sorted into categories
- **New profile:** level, trophies, medals and statistics as tiles, play time of the week, new windows for name and avatar
- **Look back at your play time:** most played games of the week and the year, with a chart, longest day and days in a row
- **Delete games in the launcher:** normally (game data stays, a Vita save is backed up first) or completely with saves, updates, DLC and the data folders you choose
- **Web radio** with stations by country and genre, search, favourites and song titles
- **Music and radio in full screen:** 24 pictures that move to the sound, in 9 colour sets
- **Storage:** see which games and folders take up the most space, open or delete them
- **Alarm clock, timer and stopwatch**, ringing while the app is open
- **Start sound and quiet background music**, each with five volumes (both off by default)
- **Z-Vita** added to the links with QR code and to the GitHub section
- **Fixed:** signs like ™ in game names showed up as "?" · the background no longer shows around YouTube videos · arrows show when a list of categories or genres goes on

## What's new in v1.4
- **ROMs in the launcher:** choose your ROM folders and an installed emulator, then start games directly – with covers, play time and search. Single games or whole consoles can be hidden
- **Game window** before the start: picture, play time, trophies or medals (can be switched off)
- **Own game categories** with icons, optional genres, more built-in categories · pictures also show for Vita games you have never started
- **Medals for Z-Vita**, new pictures for all ports · **Arcade:** chess, FreeCell, Solitaire and Mines redrawn with new pieces, cards and symbols
- **Browser** with reading view · **Office** with Writer and Calc · **Backup** for saves and the launcher · **Search** across everything
- **Always back to the launcher** after emulators and ports · **pause menu for ports** (own switch in the settings)
- **Adjust the menu:** hide and move sections · **brightness** inside the app · analogue or digital clock on the start page
- **Touch:** scroll every list, hold an entry for its menu, swipe sideways to change tabs
- **Social Hub:** real friends list and detail windows · profile opens much faster · new calculator · faster autoboot
- After updating: open the app once, then **restart the Vita** so the new helper is used

<details><summary>v1.3.3</summary>

- **Loading picture + pause menu** no longer use any video memory – Vita games that crashed at start with the setting on now start normally
- **More stable:** the background kernel module now runs only once per Vita start (before, every return to the app loaded it again)
- **Profile:** "100% completed" shows different games every time you open it
- **YouTube:** SELECT opens the channel of a video on the home page too · subscribing works for every video in the player
- **Profile:** "Games at 100%" now counts the games with all trophies
- **Fixed:** the letters L and R in names (e.g. YouTube channels) and on the keyboard showed up as button icons
- **Fixed:** Freedoom and Tyrian no longer disappear after using USB mode · app updates now check every copied file
- After updating: open the app once, then **restart the Vita** so the new module is used

</details>

<details><summary>v1.3.2</summary>

- **Fixed:** Vita games crashed at start even with **Loading picture + pause menu** switched off – the video memory is now only reserved while the setting is on (takes effect after a reboot)
- **Files:** in the □ menu only the USB entries keep an icon – cleaner list
- **Loading picture + pause menu:** the setting now warns that some Vita games may crash at start while it is on (it reserves video memory) – switch it off for those games. Fixed in v1.3.3.
- The **boot picture** comes back automatically if it was switched off after a failed boot

</details>

<details><summary>v1.3.1</summary>

- **Trophies:** earned trophies are now shown (progress in % per game, locked trophies dimmed) · games with all trophies appear under **100% completed** on the profile · trophies count towards the **souls level**
- **Souls:** resetting a medal game to 0% keeps the souls you earned
- **Play time** for every game, homebrew and port started from the app – shown in the game list and on the start page
- **Game categories:** sort them yourself (SELECT, then L/R) · smaller text so names and counts fit
- **New icons everywhere** – also for all buttons (✕ ○ △ □, L/R, START, SELECT), weather, calendar, holidays and game categories · AI head with animated eyes
- **Settings** moved into the side menu · **Info** is a card on the start page, with a new list of all projects used
- **Start page:** SELECT = new AI tip, tap weather / medals / events to open them, more recently played games
- Clearer weather, Doom and Arcade screens · new **pause picture** · new **USB window**
- **Faster autoboot** (about 6 s instead of 10–11 s) · YouTube more stable (crash fixed) and with fewer requests · the **app updater** now handles big releases
- Language switch with START in the side menu · PlayStation Mobile runtime hidden from the game list

</details>

<details><summary>v1.3</summary>

- **Arcade:** OpenTyrian (freeware Tyrian 2.1 included, own pause menu) · new games: **Solitaire**, **Minesweeper**, **chess** against the Vita (3 strengths) and **Sudoku** (3 difficulties) · Doom and Tyrian come first
- **Doom:** Freedoom Phase 1 & 2 are now included – Doom works out of the box
- **New icon set** across the whole app · battery shows its percentage · Wi-Fi symbol greys out with weak signal
- **GitHub** and **Calculator** are now their own sidebar entries · GitHub list has no limit any more and no duplicate entries
- **YouTube:** new **Watch later** tab – press □ on any video, synced with your YouTube account, loads endlessly · fewer requests to YouTube, automatic retry when YouTube's bot check blocks · closes a game suspended in the background when video memory runs out
- Startup sound off by default (put your own `startup.wav` into `ux0:data/GameNexumVita/` to use one)
</details>

<details><summary>v1.2</summary>

- **YouTube:** lists load endlessly and faster (cache) · new **Shorts** tab (opens in portrait, swipe for the next one) · new **Live** tab · Shorts and Live are picked from your searches and the channels you watch · **like** and **subscribe** buttons in the player · **write comments** · live chat (reading) · smoother video start · video memory is cleaned up automatically, so videos keep starting after long sessions
- **New Tools section:** GitHub downloader (enter a repository or link, pick a release, install – your installed version is marked) and a calculator
- **PS window:** new LiveArea button
- **Info:** update history for every version, GameNexumVita link with QR code
</details>

<details><summary>v1.1</summary>

PS button controls window with power options · Pong and FreeCell · trophies sortable · L/R switches categories straight from the menu · hint bar removed for more space · LiveArea replacement without sounds, boot picture, pause menu to close games · new YouTube section (channels, channel search, subscribe, comments) · built-in auto updater · faster start-up · all Vita game icons load · fixes (VPK install dialog, Pong).
</details>

## Requirements
PS Vita or PS TV with HENkaku / Ensō (taiHEN). Enable *unsafe homebrew* in the HENkaku settings.

## Install
1. Copy `GameNexumVita_v1.4.4.vpk` to your Vita and install it with VitaShell. From v1.3.1 on the app offers updates itself (**Settings → About & update**).
2. Optional LiveArea replacement: in the app go to **Settings** → enable **Autoboot**, then reboot.
   Coming from v1.0: switch Autoboot **off and on again** once (this adds the new kernel module), then reboot.
3. Optional: enable **Loading picture + pause menu** in the settings for the boot picture and the pause menu.
4. ROMs: **Settings → ROMs & emulators** → add a folder. Missing covers are downloaded from the libretro collection (can be switched off there).
5. PSP and PSone games: nothing to set up. On the first start the launcher adds its small plugin `gnxv.prx` to Adrenaline's XMB plugin list and keeps a copy of the old list. XMB plugins must be switched on in Adrenaline. If a game still does not start with Adrenaline 8, also switch on **Autorun /PSP/GAME/BOOT/EBOOT.PBP** in the recovery menu. Tested with Adrenaline 8.0.2.

Media folders: photos `ux0:picture`, music `ux0:music`, videos `ux0:video` (or the `pictures`, `music`, `video` folders inside `ux0:data/GameNexumVita/`). Photos and videos from the camera are saved in `pictures` and `videos` there.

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
| OpenTyrian | GPL-2.0-or-later |
| Tyrian 2.1 game data (freeware) | free to share, see `licenses/Tyrian-freeware-data.txt` |
| Freedoom Phase 1 & 2 game data | BSD-3-Clause |
| litehtml (browser layout), with gumbo | BSD-3-Clause, Apache-2.0 |
| libwebp, nanosvg, TLSF | BSD-3-Clause, zlib, BSD-3-Clause |
| Knowledge about starting ROMs: Pocket Shelf by fthdgn | MIT |
| Cover names and downloads: libretro-thumbnails | pictures belong to their owners, none are included |
| DejaVu Sans (browser) | Bitstream Vera / DejaVu license |
| Nuked OPL3 | LGPL-2.1+ |
| Freedoom GENMIDI instrument bank | BSD-3-Clause |
| SDL2 | zlib |
| PSPSDK (start program for Adrenaline) | BSD-3-Clause |
| dr_mp3 / dr_flac / dr_wav, stb_vorbis | public domain / MIT |
| Selawik font (Microsoft) | SIL OFL 1.1 |
| Work Sans font (browser) | SIL OFL 1.1 |
| VPK install and USB mode based on VitaShell by TheFloW | GPL-3.0 |
| LiveArea cover idea: NoLiveArea by dekiller82 (VitaXMB) | GPL-3.0 |
| Ideas for hiding the LiveArea: Vita Return to Launcher by jimbob4000 | MIT |
| taiHEN stubs (yifanlu) | MIT |
| stb_image, stb_image_write (Sean Barrett) | public domain / MIT |
| Knowledge about recording videos: Vita MP4 Recorder by Rinnegatamante | GPL-3.0 |
| Knowledge about the clock and time zones: VitaSharp by guilhermerochas | GPL-3.0 |
| Knowledge about setting the clock: TimeMachine by BalisticksMain | MIT |
| Music covers: MusicBrainz, Cover Art Archive | pictures belong to their owners, none are included |
| Weather data: Open-Meteo | CC BY 4.0 |
| Radio station directory: radio-browser.info | stations belong to their owners |

No original id Software game data is included (Freedoom is a free replacement). GameNexumVita is a fan project and not affiliated with Sony Interactive Entertainment, Google/YouTube, id Software, Nintendo, Sega or Microsoft.

If you want to track progress more closely, give feedback, or join the discussion: 🔗 Discord Community: https://discord.com/invite/xkSFYMCgHH

## Links
- Discord: https://discord.com/invite/xkSFYMCgHH
- My other Vita projects: https://github.com/Paxrisen – [RAP-Vita](https://github.com/Paxrisen/RAP-Vita), [C2-Vita](https://github.com/Paxrisen/C2-Vita), [OpenRCT2Vita](https://github.com/Paxrisen/OpenRCT2Vita), [Z-Vita](https://github.com/Paxrisen/z-vita)
- GameNexum: https://github.com/Paxrisen/GameNexum
