# Games

The **Games** page lists the games of your game collections. Many of them play right in the browser; the others can be downloaded for an emulator on your device. Wanted games are searched on your indexers and downloaded like other media.

![The Games page](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/games.png)

## Setup

1. Add a [[paths]] entry for each game folder.
2. Add a game group in `config.toml` (or under **Configuration → Media → Game Groups**):

```toml
[[media.games]]
name = "Games"
template_quality = "games"           # optional: for wanted games (indexers, download client)

[[media.games.data]]
template_path = "games_roms"         # a ROM folder (one subfolder per system)

[[media.games.data]]
template_path = "games_dos"          # a folder of zipped DOS games

[[media.games.data_import]]
template_path = "games_downloads"    # optional: where the download client puts finished downloads
```

3. Give accounts the group: on the **Users** page add `game_Games` to their media groups.

The folders are scanned every 12 hours (and two minutes after the start; job *Scan Games*, `interval_game_scan` / `cron_game_scan` in the [Scheduler](Scheduler)); the Games page has a **Scan now** button. A scan only reads the folders, not the files.

### Folder layouts

* **ROM folder**: a folder with one subfolder per system (`snes`, `n64`, `gba`, `segaMD`, `psx`, `nes`, `gb`, `gbc`, `nds`, `pce`, `arcade`, `atari2600`, `lynx`, `c64`, `amiga`, …; common other names like `megadrive`, `genesis`, `ps1`, `fbneo` work too). The ROMs lie in the system folder or in its `roms/` subfolder; BIOS files go to `bios/<system>.zip` (or the only file in `bios/`). Frontend folders (`images`, `videos`, `media`, `manuals`, …) are skipped. Files that aren't games (text, readmes, pictures, videos, saves, `.md`, …) are skipped too, except `.md` in a Mega Drive/Genesis folder, where it is the ROM.
* **Folder of zipped games**: any other folder holds one ZIP per game; its system comes from the folder name (`dos`, `win3x`, `win9x`, `scummvm`, `dreamm`, …). Box art in a LaunchBox `Images` folder up to three levels above it is used as covers.

### Download-only consoles

Newer consoles can't be played in the browser, but their games are collected, searched, downloaded and sorted in like the others: `dreamcast`, `gc` (GameCube), `wii`, `wiiu`, `switch`, `n3ds` (3DS), `ps2`, `ps3`, `ps4`, `ps5`, `psvita`, `xbox`, `xbox360`, `xboxone`, `xboxseries` (other names such as `gamecube`, `ngc`, `nsw`, `3ds`, `playstation2`, `x360`, `vita` work too). In their folders a file is one game (`.iso`, `.wbfs`, `.rvz`, `.nsp`, `.xci`, `.pkg`, …) and so is a folder (dumps of several files: PS3, Wii U, Xbox 360, …), downloaded as a zip. A downloaded dump of several files is moved whole into a folder of the game's name; a ROM folder without the system's folder gets one. Their details and covers come from IGDB/TheGamesDB (see below); wanted games of a system need it in `wanted_system` of the quality profile (or that list empty).

### Titles and versions

Title, region, year and flags (verified, bad dump, hack, beta, demo, prototype, translation, unlicensed, …) are read from the file names (No-Intro/TOSEC/GoodTools naming). The grid shows the best file of each game, a page at a time (50 to 1000 per page or all, chosen above the games and remembered in the browser; pagers above and below); the other versions are listed in its dialog, and the filter **Also bad dumps and hacks** shows them in the grid too.

## Playing in the browser

**Play** opens the game on a page of its own; click **Start** (browsers allow sound only after a click). The arrow next to **Play** offers the other players the game may start in - DOSBox Pure for a ZIP or folder of a Windows, DOS, ScummVM or DREAMM collection, Boxedwine for a Windows-like one - when the automatic choice doesn't work; the game may not start there either. The players are fetched from their sites the first time a system is played and then served from a folder next to the cover cache - nothing large in the image, and after the first game of a system no internet is needed.

| Games | Player |
|---|---|
| Consoles and home computers (NES to PlayStation, Mega Drive, N64, GBA, DS, PC Engine, Atari, C64, Amiga, arcade, …) | [EmulatorJS](https://emulatorjs.org/) |
| DOS games (ZIP played whole) | DOSBox Pure (EmulatorJS) |
| ScummVM games - also their Windows, Macintosh and interactive-fiction releases | [ScummVM](https://www.scummvm.org/)'s WebAssembly build |
| 16- and 32-bit Windows games (GDI, DirectDraw) | [Boxedwine](https://www.boxedwine.org/) (Wine in the browser) |

Details:

* **Gamepad** works as soon as you press a button on it. Keyboard: arrow keys are the D-pad, Z/X are A/B, A/S are X/Y, Enter is Start, V is Select, Q/E are L/R, Tab/R are L2/R2; the emulator's bar changes them.
* **Systems that usually need a BIOS** (PlayStation, Mega-CD, Saturn, DS, 3DO, Jaguar, Lynx, PC-FX): put it as `bios/<system>.zip` in the system folder.
* **ZIPs of other systems**: a ScummVM or DREAMM ZIP that holds a DOS program plays as DOS, one with C64 disk images (`.d64`, `.t64`, …) as Commodore 64, a DREAMM one with a Windows program in Boxedwine.
* **ScummVM** loads the game's files and the engine it needs on the first start (that can take a while); a ZIP with several releases (Amiga, DOS EGA, …) offers them in the bar, DOS (and EGA/VGA) first. The browser build comes from [scummvm.kuendig.io](https://scummvm.kuendig.io/) by the author of ScummVM's web port, fetched per build so core and engines always match.
* **Game packages**: a game DOSBox Pure plays (and an unpacked folder) is packed once into the folder `gamepacks` next to the cover cache and sent from there with its size (the download shows its progress and can resume); packages unused for 30 days are deleted. The **Cache Manager** can empty the folder.
* **Boxedwine** starts the game's program (chosen automatically; a game with several programs offers them in the bar). DLLs and settings a game installed into its own `WINDOWS` folders are made available to Wine. Direct3D and OpenGL games don't start, and Boxedwine loads the whole game into memory, so games over 1 GB aren't offered.
* **Windows 3.x collections with a DOSBox launch config per game** (a folder `!<name>/<game folder>/dosbox.conf` next to the ZIPs): games that don't start Windows run in DOSBox with their own start commands and CD image; games that start Windows 3.1 run in Boxedwine with the program the config names, also when it starts a menu batch file of the game that starts Windows (the first program of the menu; Windows 3.1 itself crashes the browser's DOSBox). Boxedwine can't mount CDs: a game that needs its CD to play won't start - the dialog says so.
* **Saved games** stay in the browser.

### When a game doesn't start

Reload the page with Ctrl+Shift+R (fetches the emulator anew). In Brave, switch off the shields for the site. WebGL must be on (hardware acceleration in the browser settings). The play page shows the errors and hints when the game doesn't start.

## Delete

Admins can **Delete** a game in its dialog or its menu (right click, or the **⋮** of its card): the game's file is deleted from the disk (an unpacked game's whole folder, a multi-file console dump's folder), and the game leaves the list. Only files inside the collection's folders are deleted.

To delete several games at once, click **Select** next to **Scan now**: a click on a game now selects it (**All on this page** selects the page's games), and **Delete** in the blue bar deletes the selected games after a confirmation. **Done** ends the selection. Not during a scan or unpack.

## Unpack

Admins can **Unpack** a zipped game in its dialog: the ZIP becomes a folder of its name beside it (without the ZIP's single top folder), the ZIP is deleted, and the game keeps its favorite and play history. The scan lists the folder as one game by its main file (disc image or playlist, C64 disk, DOS program); playing and downloading send the folder as a ZIP.

## Covers

* **LaunchBox image folders** next to zipped game collections (front boxes first)
* **IGDB / TheGamesDB** covers, taken along with the details (see below) before ScreenScraper is asked
* **[ScreenScraper](https://www.screenscraper.fr/)** for ROMs, identified by CRC32: needs developer credentials (`screenscraper_devid`, `screenscraper_devpassword`, requested in the ScreenScraper forum) and works better with a user account. Covers are fetched slowly in the background, at most `game_cover_lookups_per_day`, the best file of each game first.

## Details and filters

Each game is looked up once in the background (with the downloads and covers every 30 minutes, each run as many games as fit in about 20 minutes - some 3,000 -, or **Job Management → lookupgamemetadata** until all are done): **[IGDB](https://www.igdb.com/)** first, **[TheGamesDB](https://thegamesdb.net/)** for games IGDB doesn't know or when IGDB isn't set up. Other regions and revisions of a game take the details of the first one found.

* The details of a game show its genres, description, release date (of its system and region), age ratings (PEGI, USK, ESRB, …) and a cover when it has none yet. Admins can **Look up details** again for one game.
* **Game menu:** right click on a game (a long press on phones) or its **⋮**: **Play** and **Play with** each other player it may start in, **Details**, **Download**, add or remove the favorite (every account has its own favorites; the **Favorites** filter shows the account's); admins also **Look up details** again and **Delete with the files** ([Delete](#delete)).
* The **system** and **genre** filters list (with their counts) what matches the search and the other filters, and update as you type or change a filter; chosen values stay a choice. Both are lists of checkboxes: tick several to see the games of any of them (Game Boy and Game Boy Advance, Action or Adventure); **All systems**/**All genres** clears the list.
* **Reset filters** clears the search, every filter and the sort order at once (the collection and the page size stay).
* On a phone the bar is one line: the search, **Filter** (systems, genres, years, age rating, sort, the switches and Reset filters, with a number counting the filters that are set) and **⋯** (Select, Scan now).
* The Games page filters by genre, release year (from/to) and age rating (games without a rating stay); the age rating and the sort take one choice. The search also looks in the descriptions. Clicking a genre in the details filters by that genre alone.
* TheGamesDB's public keys have 1000 calls a month. The lookup asks TheGamesDB how many are left (that costs nothing) and stops when none are; games waiting for it are asked when the allowance refills.

## Wanted games

**Add game** searches [IGDB](https://www.igdb.com/) (titles, years, platforms, covers) for the chosen system (the list is grouped by maker - Sony: PlayStation (PS1), PSP, PS2-PS5, Vita; Microsoft: Xbox, Xbox 360, Xbox One, Xbox Series X|S; Nintendo, Sega, Atari, computers) and adds the game to the wanted list. IGDB also counts re-releases as games of a system (the 1986 *Legend of Zelda* is a Wii U game through its Virtual Console release): those come after the system's own games and show the year they came to the system next to their first year, e.g. *(1986, on this system 2013)*; games the collection already has on that system (by IGDB ID or by title) are marked **In the collection**, wanted ones **Already wanted**. Wanted games are searched on the indexers of the group's `template_quality` (its `categories_indexer`), the best release is sent to its download client, and a finished download is moved from the group's `data_import` folder into the collection (the system's ROM folder, or the first DOS/Windows folder). `wanted_system` in the quality limits the systems that may be added.

**Naming:** the group's `naming` template names an imported game, e.g. `{{.Game.Title}} ({{.Game.Year}})` or `{{.Game.Title}} ({{.Game.Region}})` (fields: `Title`, `Year`, `System`, `SystemTitle`, `Region` from the release name, `Release`). It names a single downloaded file (with its extension), a zipped PC game and the folder of a multi-file dump; a download of several files keeps their names (a cue sheet names its bin files). Without a template a PC game and a dump are named *Title (Year)* and a single ROM keeps its file name. The **Naming Generator** (type *Games*) builds the template, the **Naming Test** shows where a download would go.

The job **Games: Downloads and Covers** runs every 30 minutes: imports finished downloads, searches wanted games, looks up ROM covers.

## Settings ([general])

* **igdb_client_id** / **igdb_client_secret**: A Twitch developer application (free: [dev.twitch.tv/console](https://dev.twitch.tv/console), OAuth redirect `http://localhost`, category Application Integration) - needed to add wanted games.
* **screenscraper_devid** / **screenscraper_devpassword**: ScreenScraper developer credentials for ROM covers.
* **screenscraper_user** / **screenscraper_password**: optional ScreenScraper account (more requests per day, faster).
* **game_cover_lookups_per_day**: How many ROMs ScreenScraper is asked about per day. Default: `2000`
* **thegamesdb_apikey**: TheGamesDB API key (request a public one in TheGamesDB's forum) for details and box art of games IGDB doesn't know. Default: empty

In the [quality](Qualities) of the group:

* **wanted_system**: Systems wanted games may be added for (`snes`, `gba`, `psx`, `dos`, `windows`, …; the newer consoles are `ps2`-`ps5`, `psp`, `psvita`, `xbox`, `xbox360`, `xboxone`, `xboxseries`, `gc`, `wii`, `wiiu`, `switch`, `n3ds`, `dreamcast`); the Add game dialog offers only these (and says so, with a link to the quality settings), and wanted games of other systems aren't searched. Empty: all systems.
