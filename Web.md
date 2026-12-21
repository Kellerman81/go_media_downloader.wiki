# Web Interface

The web interface is the main way to set up and run go_media_downloader: a setup wizard, configuration forms with connection tests, pages to add and find media, monitoring, testing tools and a database browser.

## Accessing the Web Interface

**First start:** without a `config.toml` the program creates one with a random `webapikey` (20 characters: the REST API key, and the password of the built-in `admin` login until you create your admin account). While nothing is configured yet, the console (with Docker: the container log, `docker logs <container>`) shows a one-time link, `http://localhost:9090/login/first?token=...`; on a desktop the browser opens it by itself. It signs you in as `admin` without a password and opens the Setup Wizard, which starts with **Create your admin account**: a user name of your own (up to 50 characters, no spaces or slashes, not `admin`) and a password (twice; the password rule applies). The account gets the admin role, the browser is signed in with it, and the built-in `admin` login stops working (see below). The link works once, for 24 hours, and only while that start runs; a restart before the setup prints a new one. Behind another host name or port, replace `localhost:9090` in the link. Who can read the console or the container log can use the link, nobody else.

Later starts, or by hand:

1. Set the port and API key in `config.toml` (or later in the web interface):
   ```toml
   [general]
   webport = "9090"
   webapikey = "your_secure_api_key"
   ```
2. Start the application and open `http://<server>:9090/admin`
3. Log in with your admin account. While no account with the admin role exists yet, the built-in login works instead:
   * Username: `admin`
   * Password: the `webapikey` (or `admin` while no key is set - set one!). The console shows the address at each start, not the password.

**Admin account instead of the built-in login:** as soon as any account has the admin role (created in the Setup Wizard's first card or on the Users page), `admin` with the web API key no longer signs in: not on the login page, not in the apps (Jellyfin, Subsonic, WebDAV, OPDS, Audiobookshelf, photo sync), and its sessions, remembered browsers and app tokens end. An attacker then has to guess the user name as well as the password. Existing installs keep the built-in login until such an account exists. The `webapikey` stays the REST API key.

**Admin password forgotten:** the login page links *Admin: reset the password with the web API key* (`/login/admin-reset`, shown once an admin account exists). Enter the `webapikey` from `config.toml`, the user name of an account with the admin role and a new password twice. The account's sessions end; its second factor (app, passkeys) stays. A wrong key counts as a failed login, and the page takes 5 attempts per address and hour. Accounts without the admin role use *Forgot password?* or the admin's Users page.

**Login and sessions:**
* Sessions last 24 hours. **Remember me** on the login form keeps you logged in for 30 days (deleting `config/remember.key` signs out every remembered browser).
* After 5 failed logins from one IP address, further attempts are blocked for 30 seconds, doubling up to 15 minutes. This counts for every login: the sign-in page, the apps (Jellyfin, Subsonic, Audiobookshelf, WebDAV, OPDS), share link and gallery passwords, gallery WebDAV and photo sync.
* Failures also count per target, from all addresses together: after 10 failed attempts on one account, share link or gallery, its password is refused for 30 seconds, doubling up to 5 minutes (the log warns). This stops password guessing spread over many addresses; apps that are already logged in keep working.
* Behind a reverse proxy the visitor's address comes from its `X-Forwarded-For` header, but only when the proxy is in the local network (`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, IPv6 local and private addresses); from anywhere else the header is ignored, so a forged one can't dodge the limits.
* *Forgot password?* takes 5 requests per address and hour (and sends one mail per account and quarter hour, as before); *Request an account* 3.
* All changing requests are protected by a CSRF token.
* The REST API (`/api/...`) uses `?apikey=<webapikey>` instead of the login, and is disabled while no key is set.

**Addresses:** the pages every account uses are at the top level: `/library`, `/photos`, `/games`, `/calendar`, `/metadata-search` (Add Media), `/account`, `/help`; the admin pages are below `/admin` (dashboard `/admin`, configuration `/admin/config/...`, tools, ...). Sign-in is `/login`, share links `/share/<token>`, group galleries `/gallery/<token>`, public photo albums `/public/photos`. `/api/...` is only the REST API (see [API](API) and `/swagger`). `/` leads to the account's start page or the sign-in. Until December 2026 the pages were below `/api/admin` (`/api/admin/library`, ...) and the public pages below `/api` (`/api/share/...`); those addresses lead to the new ones (a permanent redirect), so old links and bookmarks keep working. Install the web app again (its start address is `/library` now) and let reverse proxy rules that passed only `/api` pass the whole site.

## Navigation Structure

The sidebar's **Pages** are the end-user pages every account sees (as far as its role allows): **Library**, **Photos** and **Games** (when it has such groups), **Calendar**, **Add Media**, **Wanted**, **Inbox** (admins), **Help** and **My Account** (account menu at the top right). Admins also get these groups:

### Configuration
* **Setup Wizard**
* General, IMDB, Media, Downloader, Lists, Indexers, Paths, Notifications, Regex, Quality, Scheduler
* **Series Config** - edit the series TOML files

### Database
* Browse and edit every table (dropdown of all tables)

### Management
* **Queue**, **Conversions**, **Scheduler**, **Stats**, **Statistics Dashboard**
* **Wanted**, **Calendar**
* **Add Media** (one tab per configured media type)
* **Job Management**, **Debug Statistics**, **Database Maintenance**
* **Search & Download**, **Notification Test**, **Log Viewer**
* **Feed Parser**, **Folder Organizer**
* **Test Parsing**, **Test Metadata**, **Trakt Authenticate**, **TMDB Authenticate**, **Test Naming**

### Match Tester (BETA)
* **Match Tester** for all media configs (music and audiobooks, movies, series, books, comics)

### Tools
* **Media Cleanup**, **Duplicate Files**, **Stale Media**, **External Sites**, **Missing Episodes**, **Log Analysis**
* **Config Check**, **Storage Health**, **Incidents**, **Service Health**, **API Testing**
* **Qualities**, **Quality Reorder**, **Quality Priorities**, **Regex Tester**, **Naming Generator**, **Cron Generator**, **TMDb Discover Builder**

## Dashboard

**Location:** `/admin`

![Dashboard](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/dashboard.png)

* **Getting started** checklist: download client, indexer, paths, add media, and optionally lists and notifications. It shrinks to a one-line "Setup complete" banner once the required steps are done.
* **Library cards**: movies (total, missing, with files), episodes, and albums, books and audiobooks when those media types are configured; the queue with running jobs. The cards refresh automatically.
* **Recent downloads** with their download state (progress while downloading, the client's message as tooltip) and **Coming up** (next scheduled jobs).
* **Where to find what**: links to the most used pages.

## Setup Wizard

**Location:** `/admin/wizard`

![Setup Wizard](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/setup-wizard.png)

Guides through a first configuration in ten optional steps:

1. **Media groups** - Movies, Series, Music, Audiobooks, Books, Comics, Pictures (the Photos page) and Games
2. **System tools** - ffprobe, ffmpeg, 7-Zip, unrar, heif-dec, … as far as the chosen groups need them (pictures: ffmpeg for the thumbnails, heif-dec for HEIC/AVIF photos; games: ffmpeg for the cover previews)
3. **Storage paths** - library path and optional import path per group, with a path check; the file extensions follow the group's kind. A pictures group has only its picture folder (it is only read, so it needn't be writable), a games group its games folder and the folder of finished downloads
4. **Services & API keys** - TMDb, Trakt, Comic Vine, … for the chosen groups, with tests; for games IGDB (Twitch client ID and secret), TheGamesDB and ScreenScraper, for pictures the photo AI service (`photo_ai_url`) and the AI image editing service (`ai_image_url`, key, model). **Request limits** per service (TMDb, OMDb, Trakt, TheTVDB, TVmaze) start at a recommendation below what each service allows (shown next to them, with **Use the recommended limits**); **IMDb database**: tick the title types (movies, TV movies, series, mini-series, …) and the regions of alternate titles (original title, USA, United Kingdom = `GB`, Germany, …), more regions as codes in the text field
5. **Indexer** - Newznab/Torznab, with connection test
6. **Download client** - with connection test (`drone` saves files without a client)
7. **Lists**
8. **Notifications**
9. **Finalize groups** - attaches the lists and creates a quality profile, regex filter and schedule per group, with recommended naming and indexer categories (comics: 7030). A games group gets only a quality profile, for its wanted games (categories 1000 and 4000, console and PC); a pictures group nothing but its folder
10. **Finish** - with **First runs**: the jobs to start right away, for pictures and games groups **Scan now**

The step badges at the top are buttons: a click goes to that step with the choices made so far (what was entered on the current page and not saved is dropped) - e.g. when **Finalize** reports a group name that already exists, go back to **Media Groups**, change it, and continue. Messages about another step have a **Go to step …** button too.

While the configuration still contains only the initial placeholders, `/admin` opens the wizard once per session. **Skip wizard** hides it.

## Finding and Adding Media

### Add Media

**Location:** `/metadata-search?type={movies,series,books,audiobooks,music}`

![Add Media](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/metadata-search.png)

One page with a tab for each media type that has a media group; without `type` the first tab opens.

* **Movies / Series**: search by title, choose list and quality profile, add. A **Manual Entry** form adds items by ID.
* **Books / Audiobooks**: tabs *Single*, *Full Author*, *Selected* and *Manual Entry*. Searches OpenLibrary (and Goodreads when configured). In **Books**, *Selected Books* uses the same book cards as *Full Author → Preview books by this author*, with checkboxes for adding several titles. **Have book** marks titles already in the database. A title already in the selected media group is excluded from selection.
* **Music**: tabs *Single Album*, *Full Artist* (with release type/format filters), *Selected Albums* and *Series/Compilation*, using the configured music providers.

The list dropdowns show the lists of the configured media groups. Adding an item raises the `added_to_list` (and for new titles `added_to_db`) [notification events](Notification#notification-events).

### Wanted

**Location:** `/admin/wanted`

![Wanted](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/wanted.png)

Everything that is still missing - one tab per type (Movies, Episodes, Albums, Books, Audiobooks) with a count badge. Each tab has a text search, a **media group** filter and a **list** filter, and is paginated. **Search** on a row starts a search for that item. Lists that are disabled or not used by any media group are marked. Upgrade candidates are shown in Statistics → Library Quality.

### Library
**Location:** `/library`

**Reset filters** (beside Playlists) clears the search, every filter (including the advanced ones and an artist, collection or cast filter opened from an entry) and the sort order; the media group, the view and the page size stay.

On a phone (narrower than 768 px) the bar above the grid is one line: the search with Saved views, **Filter** (opens the filters, the sort order and Reset filters; a number on it counts the filters that are set, the default Downloaded not included) and **⋯** (Playlists, Select, Random, the view and the cover size). The Photos and Games pages work the same way.

![Library](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-movies.png)

![Series group](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-series.png)

![Audiobook group](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-audiobooks.png)

![Music group](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-music.png)

![Books group](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-books.png)

![Comics group](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-comics.png)


Browse the entries of each media group (one tab per group from the config):

* **Views:** covers, covers with the description below them, or a list with descriptions. Series groups also have an **episode view**: every episode on its own (series, SxxEyy, title, air date, plot) instead of grouped by series, with the same search (series name, episode title and plot), filters and sorts; ▶ plays the episode and then the following ones of the page, and clicking the row opens the series. Search titles, artists, authors and plots/descriptions; filter by *Missing*, *Downloaded* (the page opens with it), *Watched / heard*, *Not watched / heard* (downloaded and not yet watched) or *Metadata incomplete* (no title, no year or no description for movies; no title or artist for albums; no title, author or description for audiobooks) - tick several for entries matching all of them (e.g. *Missing* and *Metadata incomplete*; for series *Missing* and *Downloaded* are the partly downloaded ones), none for *All*; a second row filters by list (when the group has several; tick several for entries of any of them), resolution of the files (movies and series; several: a file in any of them), genre (the 100 most common; tick several for titles of any of them, e.g. Music and Musical); **Advanced** opens a third row with the filters of the exports: several years or ranges (`1990-1999, 2005, -1980`), people (cast for movies and series, artists for music, authors for audiobooks and books; several separated by `|`) and, for admins, folders (entries with a file below one of them), age rating (movies and series: titles rated up to 0, 6, 12, 16 or 18; an account with an age limit gets the ages up to its limit), a year range and a rating range (movies by their vote average, series by user rating (Trakt or TVmaze) or site rating (TheTVDB), chosen beside it, all 0-10; audiobooks and books by their average rating, 0-5; e.g. from 5.5 to 9, either bound can stay empty; titles without a rating drop out once a bound is set; ratings stored as `5,5` count as 5.5; saved views keep it); sort by title, recently added, last downloaded (newest download in the history), last file added, year or random (a shuffle that stays the same while you page through; reload the page for a new one); 48 entries per page. **Random** opens a random entry that matches the current search and filter. Entries whose metadata has no title show their folder name in italics and sort last.
* **Select:** switches the grid to selection mode: click entries (or *Select all on this page*; the selection stays while paging and filtering), then **Search**, **Refresh metadata**, **Delete entries** or **Delete with files** for all of them; the actions run one after the other.
* **Last group:** the Library opens on the media group last shown in this browser (a cookie), as long as the account still sees it; a link with `?group=` opens that one.
* **Last view per group:** each media group opens with the search, filters, sort, view and page size the account used there last (kept in the account, so on every device); the same goes for the groups of **Photos** and **Games**. A link with more than `?group=` shows what it says.
* **Saved views** (bookmark button next to the search): saves the search, filters, sort and view under a name. Each media group lists its own views. The person button next to a view shares it with the other accounts (the group button means shared, a click stops sharing); the views other accounts share of your groups are listed below yours, as *by <owner>*. Saved views are smart playlists in the apps too (shared ones named `view (owner)`).
* **Status badge:** the badge on the cover (missing, upgrade, …) leaves *watched* to the watched switch.
* **Watched switch on the cover:** the round button at the top left of a downloaded entry's cover marks it watched (music and audiobooks: heard, books and comics: read) or not - a green check when it is, the type's icon on hover when not. The grid stays on its page.
* **While playing:** when a video reaches 95% (the watched mark) the Library behind the player shows it watched at once; a video that plays to the end with nothing after it in the queue closes the player (music keeps the player open).
* **Entry menu:** right click on an entry (a long press on phones), or the **⋮** of a card, opens its menu: **Play** (series and albums also **Play random**: the episodes or tracks shuffled), **Details**, **Mark as watched / not watched** (music and audiobooks: *heard*, books and comics: *read* - also on the buttons of the files, tracks and episodes in the details), **Add to playlist**, **Download** (the file, or an album or audiobook as a ZIP), **Share**, **Report a wrong file** - as far as the account may; admins also get **Search and download**, **Refresh the metadata**, **Change the cover** and **Delete** (with or without the files). Artists (music) and collections (movies) have one too: show their albums or movies, **Play**, **Play random**, mark them all watched/heard, add them all to a playlist; a collection also **Share** (see [Share links](#share-links)).
* **Change the cover** (admins; also the picture button on the cover in the details): shows the pictures the providers offer - the current cover, TMDB posters (movies; series through their TVDB id), the Cover Art Archive (albums with a MusicBrainz release group), iTunes and Deezer album covers, and Open Library covers of a book's editions or of the books found by title and author (books and audiobooks). Clicking one makes it the cover; **Upload a picture** uses a picture of your own (up to 8 MB); **Back to the automatic cover** removes the choice. The chosen cover is kept in the `chosen` folder of the cover cache (`cover_cache_dir`) and comes before every other source, so refreshing the metadata doesn't replace it, and emptying the cover cache in the Cache Manager leaves it alone; it is removed with its entry. Other browsers may show the old cover until their cache expires (up to 7 days) or the page is reloaded with the cache cleared.
* **Detail dialog:** click an entry for its cover, description, status, and the library entry’s creation and update timestamps (the address gets `#movie/12` etc., so reloading, bookmarks and the back button work), plus tabs for **Files** and **History** (series: **Episodes** with a frame of the episode file as thumbnail and their own search button). Runtimes: a movie's and an audiobook's length stand in the line under the title (from the metadata, else from the files); the **Episodes** list has a **Length** column (the file's measured runtime, else the episode's metadata, else *≈* the series' usual episode length), and the **Files** of movies and audiobooks show each file's length. Below the actions, links to the entry on the metadata sites, like in the calendar: IMDb, TMDB, Trakt and the movie's website; IMDb, TheTVDB, Trakt and the scraped site (*Source*) for series, plus a source link per scraped episode; MusicBrainz, Discogs, Deezer, Apple Music and Last.fm for albums; Audible (store of the group's `audible_region`) and Goodreads for audiobooks; Open Library and Goodreads for books. Movies and series on your Plex or Jellyfin server get **Open in Plex/Jellyfin** buttons. The episode list follows the grid's filter (e.g. only downloaded episodes), with a *Show all episodes* link.
* **Actions:** **Search** (series: search missing episodes) with three choices: *Search by ID* (IMDb / TheTVDB id only), *Search by ID and title* (the id, then the title; alternate titles as the quality says) and, for movies and series, *Search by ID and alternate title*: a dialog lists the title and its alternate titles, and after the id search exactly the ticked ones are searched (as many as wanted; REST: repeat `titles=`). With several entries selected (**Select**), the same choice searches every selected movie and series by its id, its title and all its alternate titles (a title whose words another already covers is left out; REST: `allTitles=true`). **External sites** (admins, missing entries and episodes, with a [site](Sites) of the media type: search and download with yt-dlp into the entry's media group), **Refresh metadata**, **Delete entry** (files on disk are kept) and **Delete entry and files** (deletes the files on disk too, after a confirmation; if a file can't be deleted, the entry is kept). Each episode and each file row has the same two buttons: remove the row only, or delete it together with its files on disk.
* **Convert** (admins; movies, series, albums, audiobooks): the ⟳ button of a file row (and of an episode with a file) converts that file, **Convert** next to **Delete** all files of an album or audiobook. The dialog offers the conversion templates of the kind (video: `h264`, `h265_1080p`, …; audio: `flac`, `mp3_320`, …; own ones from Configuration → Conversion, see [Groups](Groups#import-paths-data_import)) and **Keep the original next to the new file**. Without it the original is deleted once the new file is complete (not offered when the media group switches file deletion off). The conversion runs as a job on the Data queue, one conversion at a time together with the import's; the **Conversions** page (Activity) shows its progress and cancels it. Movies and episodes are then renamed by the media group's `naming` template (file name only, the folder stays; codec and resolution come from the new file; subtitles and other files carrying the old name follow when the original is gone), and their file row gets the new location, codec, resolution, size and bitrate. Audio files keep their name with the new extension; their row gets the new location, format, size and bitrate. A name that's taken gets a number. Without `structure` on the media group the converted video keeps its old name. A kept original is no longer the library file; delete it by hand once you're happy with the new one.
* **Edit:** the **Edit** tab shows the list entry and its metadata row (e.g. `movies` and `dbmovies`) in the database browser's forms and saves them in place; the pencil button of an episode edits `serie_episodes` and `dbserie_episodes`.
* **Player:** **Play** (or the play button of a file or episode) opens the player as a bar at the bottom of the page. It keeps playing when you close the details and while you browse the library, including switching between the group tabs (leaving the Library page stops it). Videos open big; the expand button shrinks the player to a small picture in the bar (and back). The chapters and the playlist are hidden until you show them with their buttons (🔖 chapters, ☰ playlist; each only appears when there is something to show), which also makes the player big. Files the browser can play (MP4/WebM with H.264/VP9, MP3, FLAC, M4A/M4B, OGG, Opus, WAV) play as they are; MKV/AVI with H.264 are repackaged, everything else is converted with ffmpeg. The quality list offers `player_video_profiles` (`name|height|video kbit/s|audio kbit/s`) for video and `player_audio_bitrates` for music and audiobooks; at most `player_max_transcodes` conversions run at once. Converted audio is streamed as MP3. iPhones, iPads and Safari get converted video as HLS (4-second segments written to `cache/hls` next to the cover cache, removed when the player closes or after 3 idle minutes), because Apple's browsers can't play a converted stream directly. Repackaged and converted streams get the player's own controls (play/pause, position over the full length, volume, full screen); converted video is fed to the browser by the player itself (Media Source Extensions), so everything received counts as buffered: up to 2 minutes ahead (then the server's conversion waits) and 60 s behind. Jumps within that are instant; a jump up to 30 s past it waits up to 8 s for the stream; only jumps further away restart the conversion at that point. A repackaged stream that starts in the middle of the file begins at the keyframe before that point (with its audio, so picture and sound stay in sync) and the player starts at the exact point. If a stream breaks off - e.g. a reverse proxy closes the connection during a long pause - the player plays what it has and then restarts the stream where it is; pressing play after a long pause does the same. **−10 s / +10 s** buttons work for every file. The player starts as soon as the browser can play and keeps buffering while it plays; when the stream runs dry it pauses with *Buffering…* until some seconds are there again (video 15 s, audio 5 s, at most 8 s waiting), instead of stuttering; the toolbar shows how much is buffered ahead. The quality list shows the bitrate of each quality and marks it for your connection: **★ best without stalls**, **✓** fits, **⚠ needs a faster connection**, or **⚠ server converts at 0.7×** when the server's last conversion of that quality (for a source of the same size) was slower than real time. The connection is measured with a short download (about 2 seconds) when the player opens, at most every 30 minutes. On the server, ffmpeg converts up to 64 MB ahead of the connection, so a slow moment of the network doesn't stall the conversion. Next to the quality list the player shows how the file is played and the picture size actually received. **Audio tracks and subtitles:** files with several audio tracks get an audio list (another track than the first repackages the file); the subtitle list offers the subtitles in the file and subtitle files next to it (`.srt`, `.vtt`, `.ass`, `.ssa` named like the video, e.g. `Movie.en.srt` or `Movie.de.forced.srt`, in a `Subs` folder or `Subs/<video name>/`, and any subtitle file in a folder with only this video; non-UTF-8 files are read as Windows-1252). Text subtitles are shown over the video; subtitles in a file are read once (all of them in one pass, which reads the whole file) and kept in `cache/subs` next to the cover cache. Picture subtitles (Blu-ray PGS, DVD) are burned into a converted stream. The last chosen audio and subtitle language is used for the next file; forced subtitles in the audio's language are switched on by themselves. Albums and audiobooks play their files as a playlist, and the next file is loaded before the current one ends, so it starts without a gap; music has **shuffle** and **repeat** (off, all, this track). Audiobooks have a **speed** (0.75–2×) and a **sleep timer** (15–60 minutes, end of chapter, end of part); a multi-part audiobook gets one timeline across all its parts with the book's chapters. Media keys, the lock screen and the system media controls show the title and cover and control the player: play/pause, previous and next (only offered when there is an entry to go to - first and last entry, repeat and shuffle count), stop (closes the player), jumps and seeking. Chrome and Edge show them in the Windows taskbar preview and the media hub, on Linux through MPRIS (desktop media widget, `playerctl`), on macOS in the Now Playing menu; Firefox in its media controls. Keys: Space play/pause, ←/→ 10 seconds (with Shift 5), ↑/↓ volume (not in TV mode, where the arrows move the focus), 0-9 jump to 0-90 % of a video, Home/End start/end, N/P next/previous, M mute, F full screen, I details. **Timeline preview:** hovering over a video's timeline shows the picture at that point above the time; the first hover makes a sprite of 100 frames (one fast seek each, a few at once, one video at a time - seconds for a short file, about half a minute for a film) and keeps it in `cache/sprites` next to the cover cache (named after the file and its date, removed by the cache cleanup after 90 days unused, made again when needed). While a video plays the screen doesn't dim or lock (Screen Wake Lock, on https or localhost). **When the browser can't play a file as it is** (the server only knows the codec, e.g. 10-bit H.264 or AV1 on an older device): on a decode error, or when the video has sound but no picture, the player switches that file to the best converted quality by itself and says so; the next file starts with the account's quality again. Both are noted in `logs/media_player.log`. With `player_hwaccel = vaapi` (Intel/AMD) or `qsv` (Intel Quick Sync) the GPU encodes converted video (device `player_hwaccel_device`, default `/dev/dri/renderD128`; in Docker pass the device into the container and give the container user access to its group). If the GPU encoder fails, the stream is converted by the CPU and the GPU is tried again after 10 minutes. and the position of movies, episodes and audiobooks is remembered in the browser. Closing the player or the dialog stops the conversion.
* **Covers** are loaded once from TMDb, TheTVDB and the music and book providers and kept in `cover_cache_dir` (general settings, default `./cache/covers`). In Docker, map that folder to a volume so the cache survives updates. Albums, audiobooks and books without a loadable cover take the image in the folder of their first file (`cover`, `folder`, `front`, … `.jpg/.png/.webp`) or the picture embedded in its tags. Movies and series without a loadable cover are looked up on your Plex or Jellyfin server when `movie_meta_source_plex`/`_jellyfin` (`serie_meta_source_*` for series) is on (the server token is only used for the download, never stored); as a last resort they get a frame of a downloaded file. A failed download is retried after an hour. Entries without any cover show a placeholder.

![Library detail dialog](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-movie-detail.png)

![Series detail with episodes](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-series-detail.png)

![Player bar playing an album](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-music-player.png)

### Library: more

* **Rows**: *Continue* (started movies, episodes and audiobooks) and *Next up* (the next episode of series you watch) on top of the grid, and *Suggested for you* (see below).
* **Ratings**: the ☆ button rates with 1 to 5 stars - titles and their author or artist in the detail dialog, episodes and tracks in their rows, a cast member above the titles with them (a click on a name in the cast), an artist above its albums. **Remove my rating** in the same menu takes it back. Ratings are the account's own (other accounts don't see them) and count in every media group that has the title. They also work without suggestions; the admin's [Suggestions](#suggestions) count the accounts' average.
* **Suggested for you**: switched on per account on **My Account → Playback → Suggestions**. A row on top of each movie, series, music, audiobook, book and comic group; to keep the Library fast it is made only when the account clicks **Show suggestions** (then kept for half an hour, during which the row shows at once). It has up to 12 downloaded titles the account hasn't watched (heard, read) or started yet, best first, with why (*Romance · Lacey Chabert · Crown Media*). The account's taste comes from what it watched to the end (series: more for more episodes; a movie watched again counts more), its favorites and ratings (5 stars counts most, 1 or 2 stars counts against that title's genres, cast and studios), rated episodes and tracks (for their series or album) and rated cast, artists and authors. Each title is scored by its genres (genres that are common everywhere, like Drama, count less than ones the account watches far more often than the rest), its decade, its cast (the first 10 billed; someone in only one watched title doesn't count), its production companies, artists or authors, and its rating. Each card has the watched switch of the grid covers (marking it watched takes it out of the row) and an **×** (*Not interested*): the title is never suggested again, in no group of that kind, and counts against its genres and cast like a low rating. Suggestions start after 3 watched or rated titles of that kind; they're kept 30 minutes; a rating makes the row a button again, a title marked watched or dismissed just leaves it. Production companies come with the TMDB metadata (refresh or the admin's *Find Suggestions* job load them for titles saved before).
* **Collections**: movies of a TMDB collection are grouped; a collection can be monitored (*Add new movies automatically*, checked by `interval_movie_collections`).
* **Music**: an artist view (an artist opens its albums; the × of the artist filter goes back to the artists, like the × of a collection goes back to the Collections view of movies), **lyrics** (the lyrics button of the player shows them with the song as it is: from an `.lrc` file next to the track, the file's lyrics tag, LRCLIB or LyricsOVH, timed lines highlighted while they are sung; the full-view button next to it fills the whole window with them, Esc ends it; when none are found and a Whisper service is set up (`whisper_url`), **Recognize the lyrics with Whisper (AI)** transcribes the song - it takes a few minutes), **karaoke** (microphone button: the song without the singing, lyrics in time - see [General](General#karaoke)).
* **Favorites and playlists**: ★ adds to the account's favorites; titles and tracks can be added to playlists; a playlist can be **shared with the other accounts** (checkbox in the playlist; they can play it, not change it); a saved view is a **smart playlist** that keeps itself up to date and can be shared too.
* **Covers big**: a click on the cover in the player, its *About* box or the detail dialog shows it big (Escape or a click closes it); a video's cover stands next to the controls in every size of the player (small: between the video and the controls; bigger: left of the controls below the video; full window and full screen: bottom left beside the controls, hiding with them).
* **Continue / Next up** rows stand side by side when the window is wide enough.
* **Details**: cast, trailers, similar titles; *Mark watched/unwatched* (also across media groups with `watched_across_groups`), play history; **Report** a wrong or broken file (admins see the reports).
* **E-book reader**: EPUB and PDF open in the dialog, a page at a time. MOBI, AZW3, DOCX, FictionBook (`.fb2`, `.fbz` and `.fb2.zip`) and plain text (`.txt`) are converted in the browser. Add the extensions you want to import to your book path's `allowed_book_extensions`. The reader saves your position and marks a book as read at 95 %. If an embedded EPUB image or stylesheet cannot be extracted, the reader warns you and opens the readable pages.
* **Casting**: Chromecast and AirPlay buttons in the player (see [Apps](Apps#chromecast-and-airplay)).
* **Subtitles**: colour, size, position and whether text subtitles are burned in are set per account on My Account → Playback.
* **Filters** (sliders button, videos): a box over the player that you move by its title bar (it stays where you put it while the player is open; Esc or its × closes it) with brightness, contrast, gamma, saturation, hue, warmth, red, green, blue and blur, and the transforms rotate, scale and aspect (stretches the picture wide or narrow); **Rotate left & fit** / **Rotate right & fit** turn the video by 90° and shrink it to fit, **Reset filters** / **Reset transforms** put them back, a double click puts one slider back. The settings are kept per account and file and come back each time that file plays; the file itself isn't changed, and casting (Chromecast, AirPlay) shows it without them.
* **Share**: admins and accounts with the share right create a download link of an entry (see [Share links](#share-links)).

### Photos

**Location:** `/photos` - the pictures of the picture groups by date, album, place, person and tag, with a viewer, uploads and share links. See **[Photos](Photos)**.

![Photos](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/photos.png)

### Games

**Location:** `/games` - the game collections, played in the browser or downloaded; wanted games. See **[Games](Games)**.

![Games](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/games.png)

### Calendar

**Location:** `/calendar`

![Calendar](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/calendar.png)

Release dates of the movies, series episodes, albums, audiobooks, books and comics (issues with a Comic Vine release date) in your lists, as **Month**, **Week** or **Agenda** (60 days, starting a week back).

* **‹ Today ›** moves through the periods; the type buttons (only for configured media types), **Only missing**, the **media group** and the **genre** select filter the events. The address bar keeps the current view and filters, so it can be bookmarked.
* An item that is in several lists is shown once, with all its lists. Several episodes of one series on the same day are shown as one line (*series ×3*) that opens on click.
* Colours: green downloaded, yellow monitored, grey not monitored, red **overdue** (released, monitored and still missing). Items whose file arrived in the last 24 hours are marked *New* (★ in the month view). **Search overdue (N)** searches every overdue item of the shown period one after the other; the **+N more** list of a day has the same button for that day.
* Click an event for details: cover (from the Library's cover cache, with its fallbacks), a frame of the file for downloaded episodes, **Play** (opens the Library's player bar at the bottom; it keeps playing while you move through the calendar), **Open in Library**, a search for missing items, and links to IMDb, TMDB, TheTVDB, Trakt, the movie website, the scraped source page, MusicBrainz, Discogs, Audible, Goodreads and more (the same links as in the Library). **+N more** in the month view lists the rest of the day with the same filters.
* **Download .ics** downloads exactly what is displayed - the shown period, type and missing filter - as an iCalendar file (`media-calendar-<type>-<from>_<to>.ics`, all-day events). The download needs the login session, so calendar apps cannot subscribe to the URL directly.

### Users and Requests

**Location:** `/admin/users` and `/admin/requests`

Accounts besides the built-in `admin` login. Each account gets a role and the media groups it may see:
* **user** - view and play
* **searchinguser** - view, play and search
* **requestinguser** - view, play and request media: a title they add is only a request (title, year, the TMDB/OpenLibrary/Audible/MusicBrainz id and the chosen list); it is added to the list when an admin approves it
* **admin** - everything

![Users](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/users.png)

Extra rights per account (checkboxes on the Users page): **download** media files, **request** new media, **report** files, **apps and devices** ([Apps](Apps)), **upload** pictures and other files ([General](General#user-notifications), `upload_dir`), **share** links.

**Shared parts of media groups**: instead of a whole group, an account can get single folders of a picture group, the movies, series, … of a group matching a genre, a year range, a rating range (`6.5-`, `5.5-9`, `-4`: movies by vote average, series by user rating, audiobooks and books by average rating 0-5; unrated titles stay out) or a list, or **single titles**: one movie, series, album, audiobook, book or comic, a movie **collection**, an **artist** (music) or an **author** (audiobooks, books). For single titles type a part of the name and pick a suggestion (`Shrek (2001) #123`); the share keeps the id. Values of one filter are alternatives and different filters must all match - except that titles, collections, artists and authors are alternatives of each other (e.g. two movies and a collection), which a genre, year or list filter can still narrow. Everything the account lists or plays follows the share; adding media, the calendar, WebDAV and games need the whole group.

**Age limit**: an account can see movies and series only up to an age rating (0, 6, 12, 16 or 18). The ratings come from TMDb for `certification_country` (else the US one) and show in the details; titles without a known rating are hidden from it unless `age_limit_show_unrated` is on ([General](General)). The limit only narrows the groups the account has (whole or shared); it never adds one. The Library, its rows, playlists and the apps (Jellyfin, DLNA) follow it; the calendar, requests and WebDAV, which can't filter single titles, leave out its movie and series groups.

**Requests** (Inbox → Requests) lists the titles requesting users asked for, with the year and a link to the title's page at its source. **Approve** adds the title to the list (within the same media group - list and quality profile can be changed first) the way Add Media does for an admin, with its metadata, artists, authors and episodes, and lets it be searched; when that fails (the list has the title already, the source can't be reached) the error is shown and the request stays. **Reject** drops the request. Requests made before this version were added at once and held back from searching: Approve lets them be searched, Reject removes them from the list.

![Requests](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/requests.png)

### My Account

**Location:** `/account` - tabs for **Login** (password, e-mail for update mails), **Security** (two-factor login, see below), **Messages** (which events reach the account, push recipient, *Contact the admin*), **Upload** (files for the admin, with `upload_dir`), **Shared links** (the account's own share links), **Playback** (the size videos open in - small or bigger player, full window or full screen; full screen falls back to the full window where the browser refuses it -, skipping the media groups' intro video, start quality at home and on the go, automatic quality, upscaling, preferred audio and subtitle languages, subtitle look, watched across groups, whether videos and live photos in the photo viewer start when opened or load stopped) and **Apps and devices** (addresses and login for WebDAV, Jellyfin, Subsonic, OPDS). The address keeps the open tab (`#acc-playback`).

![My Account, Playback](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/account-playback.png)

**Passwords** need at least `password_min_length` characters (default 10) and `password_char_classes` of the four kinds lowercase, uppercase, digits, other characters (default 3) - see [General](General); existing passwords keep working until they are changed. My Account and the Users page show the rules in force below the password field.

**Two-factor login** (My Account → Security; every account, the built-in `admin` login too): after the password the login asks for a second factor on its own page (`/login/2fa`).
* **Authenticator app**: **Set up an authenticator app** shows a QR code (and the key to type in by hand) for an app such as Aegis, Google Authenticator, Microsoft Authenticator or 1Password; the six-digit code it then shows turns it on. Each code works once (and a minute before or after its time, for a phone whose clock is a little off).
* **Passkeys**: **Add a passkey** (with a name, e.g. *phone*) stores a passkey of the device: the login is then confirmed with the fingerprint, face, screen lock or a security key. A passkey works on the address it was added on, and only over HTTPS (or on `localhost`); behind a reverse proxy the proxy must pass the host name (`Host` or `X-Forwarded-Host`). Several passkeys per account; each shows when it was added and last used, **Remove** takes one away.
* **Recovery codes**: with the first app or passkey the account gets 10 one-time codes, shown once (copy, download): each signs in once instead of the app or passkey. **Make new recovery codes** replaces them.
* Turning the app off, removing a passkey and new recovery codes ask for the password. Five wrong codes in a row end the login (start again with the password); wrong codes count towards the address's login lock like wrong passwords. **Remember me** keeps working: a remembered browser isn't asked again.
* `require_two_factor` in [General](General) (`admins` or `all`) makes those accounts set it up: until they have, they only reach My Account.
* The app logins (WebDAV, Jellyfin, Subsonic, OPDS, Audiobookshelf, DLNA) and the gallery logins keep the password alone: their apps can't ask for a code.
* An account that lost its phone and its codes: the admin's **Reset 2FA** on the Users page (shown for accounts with a second factor) removes app, passkeys and codes; the account then signs in with the password alone.
* The admin locked out (phone and codes gone): stop the program and start it once with `--reset-admin-2fa <user name>` (Docker: `docker run --rm -v <your volumes> <image> /app/go_media_downloader --reset-admin-2fa <user name>`, or `docker exec <container> /app/go_media_downloader --reset-admin-2fa <user name>` while it runs); it removes that account's app, passkeys and codes and exits. Without a name it resets the built-in `admin` login. The REST API's `apikey` (the same web API key) asks no second factor.

**Request an account** (login page, with `registration_enabled` in [General](General) and a mail notification for accounts, `user_mail_notification`): a visitor enters the user name they'd like, their name, a mail address and why they want an account (at most 3 requests per address and hour). The admins get a message, and the request waits in **Inbox → Account requests**: **Approve** with a role (user, searching user, requesting user) mails the user name and a new password - only when the mail server takes the mail - and links to the account to give it its media groups; **Decline** tells the person by mail and removes the request. A request is not an account: it can't log in, and its name counts as taken.

**Forgot password?** (login page, shown when `user_mail_notification` names a mail notification and `password_reset_disabled` in [General](General) is off): enter the user name and the account gets a temporary password at its mail address (My Account → Login). It works for one hour, at most one mail per account every 15 minutes, and only besides the old password - nobody can lock you out by asking for a reset. The first login with it makes it the password and opens My Account to choose a new one. The page answers the same whether the account exists or not; pending temporary passwords are forgotten when the program restarts. Accounts with the admin role reset their password with the web API key instead (see *Admin password forgotten* above).

### Share links

From an entry's **Share** dialog or cover menu, choose **Download** to share one file or all files in that entry. A link to several files offers individual downloads and a ZIP. Choose **Play or read in browser** and select one video, track, audiobook part, ebook, or comic. The link opens that file in the Library player or reader for the recipient. For a series, album or audiobook, **Play or read in browser** shares all its episodes, tracks or parts as a playlist instead: the recipient sees the list and chooses where to start, and the player moves on to the next one.

The link's page shows the entry like the Library's details: cover, rating, age rating, title, tagline, year, length (series also network and status), genres and description, with the play or download buttons and the files below. Episodes are listed by number and title, with the file name under them. A link to one episode also shows that episode's title, air date, length and description.

A movie **collection** is shared from its menu in the Collections view: **Download** shares the files of all its movies (single downloads and a ZIP), **Play or read in browser** plays them as a playlist in year order. The page shows the movies as covers with title, year and rating; a click opens the movie's details in an overlay, with **Play** or its downloads (Esc or a click beside it closes it). The link holds the collection's movies as the sharing account saw them when it was made; movies added to the collection later are not in it. Links show *Shared from* and the program's GitHub link at the bottom; with an own name (branding), also *powered by Go Media Downloader*. The link works without an account until it expires (1 hour to a year) and can require a password of at least four characters.

Picture links open in the Photos gallery and viewer; a shared diary trip (**Share this trip** in the photo diary) shows its days with their notes instead. The recipient can download originals when the link allows it, and give thumbs up or down and write comments when **Allow likes and comments** was ticked (see [Photos](Photos#sharing)).

All links: `/admin/shares`; each account's own: My Account → Shared links. Both lists show the active links with their downloads and plays (each with the last time); the switch **Show expired links** above them adds the expired ones with their download and play counts (expired links are deleted a week after they expire). A play counts like in the Library player: once 5% of the file has played, and every visitor's play counts. Plays of a link also show in **Now Playing** and in the play history and statistics under the name `share:<account that made the link>`; account names can't start with `share:`.

### Messages and notifications

* **Exports** (My Account → Exports, when an m3u or pls export has `for_accounts`, see [Lists](Lists)): download playlists of the library to play on your own computer in the same network, with the paths mapped to where your computer finds the server's folders (proposed from the server's address, saved per account; path style automatic, Windows or Linux/macOS).
* **Contact the admin** (My Account → Messages): a reason (a problem, a wish, a question, access to media) and a text. Admins see them in the **Inbox** (`/admin/inbox`, tab Messages), answer there (the account is notified) and mark them done; `admin_contact_notifications` forwards new ones.
* **Inbox** (`/admin/inbox`, admins): one page with tabs for the accounts' **Messages**, their media **Requests**, **Reported Files** (each reported file links to its entry in the Library, to check it) and **Uploads** (files in `upload_dir`, to download or delete), each with its open count; the sidebar entry shows the total. The old addresses `/messages`, `/requests` and `/reports` lead to their tab.
* **Bell** (top bar): for admins (also the built-in login) an *Inbox* line with the open messages, requests and reports, counted until they are handled; for accounts the account's messages - requests approved or declined, requested titles downloaded, reports handled, answers. The count shows unread messages; opening the bell marks them read. Messages also go by mail and push when set up ([General](General#user-notifications)).
* **Who gets the admin messages** (account requests, requests, reports, messages, uploads, storage alerts, connection problems): every account with the admin role, each by its own choice on My Account → Messages (browser, mail to the account's address, push, and `[[notification]]` entries; an entry chosen by several admins sends once). An admin who hasn't saved a choice there gets what the built-in `admin` login had saved, else the defaults (`admin_contact_notifications`, `admin_upload_notifications`, the bell for storage and connection problems). The built-in login gets the messages only while no admin account exists. The texts are in the language of the first admin account that chose one.

![Inbox](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/inbox.png)

### Help

**Location:** `/help` - how the end-user pages work (Library, player, Photos, Games, uploads, sharing, casting, karaoke, My Account), in vertical tabs. The last tab, **Sources and credits**, names the services the descriptions, pictures, ratings and lists come from (TMDB, TheTVDB, the IMDb Non-Commercial Datasets, Trakt, the music, book, comic and game sources, OpenStreetMap), each with its icon, a link and the notice its terms ask for (TMDB with its logo), followed by the supported download clients, the notification services and the tools the program runs (FFmpeg/ffprobe, MediaInfo, fpcalc, metaflac, rclone, UnRAR, 7-Zip, UnZip, GNU tar, yt-dlp, Deno); every account sees it.

![Help](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/help.png)

**Documentation** (last tab of Help, with `help_wiki_url` in [General](General) not `off`): this wiki inside the web interface. Admins get the overview page and a picker of every wiki page; other accounts only the [User Guide](User-Guide), the end-user pages without the admin parts (links to admin pages become plain text for them). **Open as a page** opens `/help/wiki/<page>`: the page with its contents on the left; links between wiki pages stay in the web interface.

**Help for this page** (the **?** in the top bar): opens the part of the wiki about the page you are on in a side panel - on a configuration page its settings page ([General](General), [Qualities](Qualities), [Lists](Lists), ...), on a tool its section of this page, on the Library, Photos, Games, Calendar, Add Media and My Account their section (for accounts in the [User Guide](User-Guide)). **Open the whole page** below it opens the wiki page at that section. Pages without a matching article show no question mark.

### Search & Download

**Location:** `/admin/searchdownload`

Search the indexers yourself: choose the search type (movies, series, music, books, audiobooks, comics - as RSS or search, plus episode search; **games_search** swaps the form for the game search: game group, system and title), the media group, a result limit and whether to search by title, pick the item (and season/episode), see the releases with their quality decision and download one directly. The episode picker follows the selected light or dark theme.

### Missing Episodes

**Location:** `/admin/missing-episodes`

Finds gaps in series by season, series status, specials and age window; can start downloads for the found episodes.

### Duplicate Files

**Location:** `/admin/duplicates` (Library Tasks → Duplicate Files)

Finds files that are there more than once, for movies, series, music and photos, optionally limited to one media group. **Match** decides what counts as a duplicate:

* **Same movie / Same episode / Same track**: several files belong to the same movie, episode or track, also across groups (the English and the German movie).
* **Same recording** (music): the same MusicBrainz recording or AcoustID.
* **Same shot** (photos): the same time taken, camera and picture size (from EXIF; a turned copy counts).
* **Identical content**: files of the same size on disk and the same bytes. Photos and files up to 64 MB are compared whole, larger files at their start, middle and end.
* **Similar pictures** (photos): resized or re-saved copies, compared by a small fingerprint of each photo's thumbnail. **Precision** sets how alike they must look: **Exact** finds only copies that look the same, **High** (default) resized and re-saved ones, **Medium** and **Low** also more different ones (and more false matches). The fingerprints are kept in the photo cache folder (`similar-hashes.json`), so a second search only reads new or changed photos.

**Search** starts the search in the background; the page shows its progress and can be left meanwhile. The result is kept for each combination of media, group, match and precision until you press **Search again** (it shows when it was searched and how long it took). A search stops after one hour and shows what it found until then. Files deleted since the search are left out of the result.

Each set lists the files with thumbnail, title, path, list, size, duration, resolution, bit rate and codec. The best file of a set (highest resolution, then bit depth or sample rate, bit rate and size) is marked **Best**. 25 sets per page.

Deleting is off until you switch on **Allow deleting**: then every file gets a **Delete** button, and **Select all but the best** with **Delete selected** cleans up whole pages (the button shows how many files are selected and their size). Deleting removes the file from disk together with its row (movie file, episode file, track file or picture), like deleting a file in the Library, after a confirmation. Files of a group with `disable_file_delete` show a lock and can't be deleted. A file is counted once: several database rows of the same path (a file holding two episodes, a file recorded twice) and hard links to one file are not shown as duplicates of each other. To keep the copies in certain folders, enter their names in **Preferred folders** (comma-separated, remembered by the browser) before **Select all but the best**: in each set it then keeps the best file in the first of those folders that the set has a file in and selects the others. A set with no file in any of them keeps its best file as usual. A name matches a whole folder of the path (`Movies`) or a part of the path (`data2/Movies`), case ignored.

### External Sites

**Location:** `/admin/sites` (Library Tasks → External Sites)

Pick a site, enter a search and **Search**: the list shows title, channel or artist, album, year, length and thumbnail (a title links to the page on the site). Results too short to be a whole movie (under an hour on a movie site) are listed last and marked *too short*; from the Library the entry's own length is the measure (70 % of it). **Download** queues the download into the import folder of the site's media group and then imports it. Below the search, **Downloads** lists the downloads waiting and running, with yt-dlp's progress (size, speed, time left) and **Cancel**, and the history of the last 50 downloads: what was downloaded, from which site, into which media group, by whom, how long it took, and the result with the files or the error (see [Sites → Downloads](Sites#downloads)). The sites, yt-dlp and the catalogs are described on the [Sites](Sites) page.

### Stale Media

**Location:** `/admin/stale` (Library Tasks → Stale Media)

Lists movies, series, albums or audiobooks that were added long ago and that nobody has played since, biggest first (at most 500). Choose the **Type**, a **Media group** (or all), **Added more than … months ago** (the newest file of the entry is older) and **Not played for … months** (`0`: never played). Plays count from every account, in the Library player and in the apps (Jellyfin, Subsonic, DLNA, ...). The header shows how many entries and how much space the list holds, the selection line the same for the ticked entries.

* **Archive** moves the entries to their media group's archive folder (`archive_path`, see [Groups](Groups)). An entry's folder moves whole (subtitles, artwork and all), at its place below the group's data path: `/data/movies/Title (2001)/` becomes `<archive_path>/Title (2001)/`. A file directly in a data path, or in a folder shared with other entries, moves alone. A name that is taken gets ` (2)`. The button is off while a ticked entry's group has no archive folder.
* **Delete** removes the files from disk, like *Delete with the files* in the Library. Groups with `disable_file_delete` keep their files and entries.

Both remove the entries from their lists and run as a background job (Job Management, `stale_archive_…` / `stale_delete_…`); an entry whose files can't be moved or deleted stays and the job ends with an error (details in the log). **Keep out of the lists (exclude)**, on by default, adds them to the [Import Exclusions](#management) so lists don't add them again.

## Configuration Pages

**Location:** `/admin/config/<type>`

**Downloader**, **Notifications** and **Lists** show for each entry only the settings its type uses (client type, notification service, list type), and switch them when you change the type: SABnzbd has no username field, a drone entry only name and type, sendmail only the mail settings, an `irc` list only the IRC and movie filter settings. Sections without a setting for the type are hidden. Hidden settings keep their saved values.

The search box on top of every configuration page filters its settings by label, help text, form name and section, also inside collapsed sections, opens the sections with matches and highlights them. The section badges count settings after the **Show settings for** media filter. The search box shows its own match count.

![Indexer configuration](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/config-indexers.png)

Forms for every configuration section (General, IMDB, Media, Downloader, Lists, Indexers, Paths, Notifications, Regex, Quality, Scheduler, Export, Backup, Conversion). The **Conversion** page lists the own and changed conversion templates and, below, the built-in ones with **Change** (see [Groups](Groups), convert_video). Each field shows the description from the configuration; saving writes `config.toml`; download clients and indexers are reloaded right away.

**Templates:** the Downloader, Indexers, Notifications and Lists pages have a **Template** dropdown that pre-fills type, URL and default port for a service (all download clients, Newznab/Torznab/Jackett/Prowlarr/NZBHydra2 and others, about 20 notification services, Trakt/Plex/Jellyfin/Rotten Tomatoes/Letterboxd/IMDB lists). Fields you still have to fill in (host, API key, credentials) are highlighted.

**Where an entry is used:** every entry of the Paths, Downloader, Indexers, Lists, Notifications, Regex, Quality and Scheduler pages shows in its header how often it is used (*used 3×*, or *unused* when nothing refers to it), and opened, a **Used by** list: each media group, media list, quality, export or General setting that refers to it, with the setting (`data`, `data_import`, `template_quality`, `template_downloader`, `template_path_nzb`, `user_mail_notification`, `source_list`, ...; rows of `data`, `data_import` and `notification` with their number, e.g. `notification #3`) and a link to that setting: the link opens its page, opens the entry and the section around the setting (e.g. the media group, its Notifications and the third notification row), scrolls to it and marks it. The count stays in the header as you open and close the entry. It shows the saved configuration: a change appears there after saving. Before removing or renaming an entry, this tells what refers to it.

**Switched-off entries** are marked *disabled* in their header: downloaders, indexers, lists, backup targets and exports with `enabled` off, and a media group's list with its own `enabled` off. A media group's list whose list template is off says *list disabled*, a quality's indexer setting whose indexer or downloader is off *indexer disabled* / *downloader disabled*: they aren't used either. An m3u/pls export that is off but has `for_accounts` says *accounts only* (it isn't written, but the accounts still get it).

**Entry names:** the entries inside a media group and a quality show what they are when closed: a data source and a data import their path template (`template_path`), a list its `display_name`, else its `name`, else its list template, a notification its event and notification template (*added_download → pushover*), an indexer setting its indexer and downloader (*NZBgeek → SABnzbd*), and a reorder rule, which has no name, its values (*resolution 2160p → priority 10*). Like the *used* count, they show the saved configuration.

**Connection tests** (nothing is saved, 10 seconds timeout):
* **Downloader** - connects and logs in to the client
* **Indexers** - fetches the Newznab/Torznab capabilities with URL, API key and custom fields
* **Notifications** - checks the service; webhooks get a test message; CSV checks that the folder is writable
* **Lists** - fetches Trakt lists, checks Plex/Jellyfin watchlist access, the IMDB CSV file, Rotten Tomatoes/Letterboxd URLs
* **Paths** - shows whether the folder exists and is readable/writable

**Series Config** (`/admin/seriesconfig`): pick a manual config file (series, audiobooks, music, books) from the config folder and add, edit or delete its entries, with a helper for scraper settings. **New file** creates an empty file of a chosen kind in the config folder; it is listed right away, and a hint shows how to import it (a list of type `seriesconfig`/`audiobookconfig`/`musicconfig`/`bookconfig` with `manual_config_file = './config/<file>'`). The list config's *Manual Config File Path* field suggests the existing files. In the entry editor, **Search** next to *Artist Name*, *Album Series Name*, *Author Name* and *Book Series Name* finds the name and its ID (MusicBrainz for artists and album series; in audiobook files Audible/Audnex for authors and book series; in book files OpenLibrary for authors, whose author key picks the right one among namesakes when the books are imported); **Use** fills in both fields. Book files have no book series search: their *Book Series ID* is a Goodreads ID. **Search** next to *TVDB Database ID* finds the TVDB ID of the *Primary Series Name* (through Trakt when `trakt_client_id` is set, else TMDB with `themoviedb_apikey`; TVDB's own search needs a login) and fills in only the ID. **Detect list** next to the *Start URL* reads that page the way the scraper does (through the [headless Chrome](General) of `headless_chrome_url` when it is set) and looks for its list of entries for the `htmlxpath` scraper; menus, headers, footers and the links inside each entry (performers, categories) are left out. The best guess comes first, then the other lists in the page, each with three sample rows (title, link, date). **Use these** sets the scraper type, the Scene Node, Title, URL and Date XPath and the Date Format (`Added 2 Jan 2006` for "Added 12 Jan 2024"; empty for ISO dates). When no list is found the page's title is shown: "Security Check" or "Age Verification" means the site shows the scraper that page instead of its list; otherwise the entries come from JavaScript or an API (try headless Chrome or an API scraper type).

## Monitoring

### Queue
**Location:** `/admin/grid/queue` - running and waiting jobs (queue, job, added, started) with **Cancel**.

### Conversions
**Location:** `/admin/conversions` (Activity → Conversions) - the file conversions, refreshed every 3 seconds. One conversion runs at a time, whether it comes from the Library's **Convert**, the import (`convert` on an import path) or a photo upload.
* **Converting now:** the file, the template, where it comes from (Library, Import, Photos), the progress (from ffmpeg, with the file's length) and how long it has been running.
* **Waiting for their turn:** files whose conversion has started and that wait for the one running.
* **Library conversion jobs:** the Library's **Convert** jobs on the Data queue, queued or running.

**Cancel** (after a confirmation) stops a running conversion and removes the unfinished new file; the original stays as it was. A cancelled import file is imported unconverted, a cancelled photo is kept as uploaded; neither counts as a failed conversion. Cancelling a Library job stops all its files; cancelling one file of an album or audiobook lets the job go on with the next file.

### Scheduler
**Location:** `/admin/grid/scheduler` - all scheduled jobs with status (running, stopped, idle), last and next run; **Add to queue** runs one now, **Stop**/**Start** pauses it.

### Cache Manager

**Location:** `/admin/cache`

The folders of the file cache (covers, subtitles, transcoding, karaoke, photo previews, game covers, timeline sprites, the browser emulators, Jellyfin's web client) with their file count and size; a folder with a retention (`cache_keep_days`, [General](General)) shows *Files kept N days*, and its older files go with the file cache cleanup. **Empty** removes what a folder holds; it is filled again when something is shown or played. Folders a media group precaches (`precache` of the media group) also have **Empty and rebuild**: the folder is emptied and the **Precache Media Files** job starts at once and fills it again from the first title (if the job is already running, its next run starts over).

**Player versions** shows the version in use and the cached releases of Boxedwine, ScummVM, EmulatorJS and the Jellyfin web client. **Check for updates** compares them with the upstream stable releases (Boxedwine: the newest release with a browser archive; ScummVM, a rolling browser build: whether the upstream build differs from the cached one). A component with a newer release gets an **Update** button: it downloads the release (Boxedwine's web build, EmulatorJS's loader - its other files follow when a game asks for them -, Jellyfin's server package with the web client, some 100 MB) and switches to it only once that worked; a failed download keeps the version in use. ScummVM's button looks for a new build at once instead of at the next 6-hourly check. The Jellyfin API then also answers as the new Jellyfin version. Emptying a player's folder goes back to the version built into the program.

### Statistics Dashboard

**Location:** `/admin/statistics`

In **Now Playing**, the play histories (Statistics → Playback, a user's activity), the most played titles, the upgrade candidates and items downloaded again and again (Library Quality, Download Activity) and the dashboard's recent downloads the titles lead to their entry in the Library (its details open) or to the game in its collection; so do the titles of shared links (Shared Links, My Account), shared pictures lead to the Photos page. **Stats** (`/admin/grid/stats`) lists every list of every media type (movies, episodes, music, audiobooks, books, comics) with its totals, and the game collections with their files and the games still wanted.

![Statistics](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/statistics.png)

* **Library breakdown** - summary cards and details per configured media type, storage and system
* **Activity & library health**
  * **Download Activity** - downloads per time frame (last hour/day/week/month/year) as chart, per media type and indexer, repeat downloads and the most re-downloaded items (a hint for releases that never import)
  * **Wanted Backlog** - missing items by age and per list, time until the first download
  * **Library Quality** - upgrade candidates
* **System & providers** - job runtimes, workers, HTTP requests, metadata providers, notifications, downloaders

### Download States

Every release sent to a download client is tracked (added → downloading → completed → processed, or failed / removed / rejected; see [Download state tracking](Downloader#download-state-tracking)). The states are shown in the history tables of the database browser (`movie_histories`, `serie_episode_histories`, `album_histories`, `book_histories`, `audiobook_histories` - columns `download_state`, `download_progress`, `download_message`, `download_client`, with a filter on the state) and on the dashboard's recent downloads.

### Debug Statistics
**Location:** `/admin/debugstats` - runtime, memory, garbage collector, worker and queue statistics; **Force Garbage Collection**.

### Log Viewer
**Location:** `/admin/logviewer` - the last lines of a log file, filtered by level, with auto-refresh every 5 seconds: `downloader` (the main log), `errors`, or one of the media logs.

**Media logs** (`logs/media_player.log`, `media_photos.log`, `media_books.log`, `media_games.log`, rotated like the other logs): errors of playing and viewing media, each with the path of the file, to look into later. The server writes what fails on its side (ffprobe can't read a file, an ffmpeg or HLS conversion fails, a thumbnail or viewer picture can't be made, game files can't be read or sent); the pages report what fails in the browser (a video or song the browser can't play, a picture that doesn't load, a book that can't be opened or converted, a game that doesn't start), with the account and the browser - at most 60 reports per account and hour. The usual logs keep their own lines.

**Provider logs** (`logs/provider_notification.log`, `provider_metadata.log`, `provider_downloader.log`, `provider_other.log`, rotated like the other logs): every request the server sends to an outside service, one line each with the provider, method, address (API keys removed), HTTP status, time taken in ms and the error. Notification services (Pushover, Telegram, …), metadata sources (TMDB, TVDB, Trakt, MusicBrainz, …) and download clients (qBittorrent, SABnzbd, …) each get their own file; everything else (indexers, media servers, lists, …) goes to `provider_other.log`. Failed requests (an error or a status of 400 and up) are logged as errors. The log viewer offers them in its file list.

### Log Analysis
**Location:** `/admin/log-analysis` - analyses the log over a time range (1 hour to 30 days): error patterns, performance, access patterns, system health and stack traces.

### Failed Downloads

**Location:** `/admin/failed-downloads` (Library Tasks → Failed Downloads)

The downloads of all media types (movies, episodes, albums, audiobooks, books, comics) whose download state is **failed** (the client gave up), **removed** (gone from the client before it finished) or **rejected** (the structure job refused it: runtime, language, ...), of the last 7, 30, 90 or 365 days: the entry and its list, the release with indexer and client, the state and the client's or structure job's message. Downloads whose entry got a newer download since are hidden unless *Also those with a newer download* is ticked. **Search again** searches the entry at once and downloads the best accepted release; **Search all shown again** does it for every row, one after the other. (A failed or removed download already makes the entry searched again on the next scheduled search.)

### List Review

**Location:** `/admin/list-review` (Library Tasks → List Review)

Shows what the source of a media list holds (any enabled list; those with `add_found = false` are marked), fetched when you click **Load the list**: cover, title and year, links to IMDb, TMDB, Trakt or TheTVDB, and **In the library** for what a list of the group already has. **Add** imports that one entry into the list, with the same checks as the list import (an entry another list of the group has is not added twice, ignored lists apply). Lists with `add_found = false` are not imported by the feeds job: their entries are only added here. Movies are shown by their database row or the local IMDb database, with the TMDB poster; series by their TheTVDB entry; books, audiobooks, music and comics by name and author or artist.

### Suggestions

**Location:** `/admin/suggestions` (Library Tasks → Suggestions; with `suggestions_enabled` in [General](General))

Movies and series to **add** that fit what the database has. Every title with a list entry counts (not only downloaded ones): more with files, more the more often any account played it, and by the accounts' average rating instead when it has one (poorly rated titles count against their genres, cast and studios). From that the page shows what the database likes (top genres, cast, studios) and up to 60 titles per kind, best first, each with poster, rating, where it came from and why:

* **TMDB recommendations**: the recommended and similar titles saved with the metadata of your titles, more the more of your (well liked) titles recommend it (*like A, B* names two of them).
* **IMDb**: titles of the local IMDb database (`init_imdb`; movies and TV movies, or series and mini-series, with at least 300 votes) scored by the preferred genres and decades.
* **studio** / **cast** / **upcoming**: TMDB Discover for the top 5 studios and (movies) the top 5 cast members, and their titles that aren't out yet (*upcoming*, marked yellow).

The best 120 get their TMDB details (genres, cast, studios, IMDb and TheTVDB ids) before the final scoring; a title whose ids show it is in the database after all, one deleted with *don't add again* ([Import Exclusions](#management)) and a dismissed one are left out. **Add** imports it into the chosen list like [List Review](#list-review) (movies by IMDb id, series by TheTVDB id - looked up at TMDB); **Dismiss** hides it for good.

The job **Find Suggestions** runs daily while `suggestions_enabled` is on (**Find suggestions now** starts it at once; it takes a few minutes and the page reloads when done). Each run also loads the TMDB production companies of up to 1000 titles saved before companies were kept. The result is kept in `config/suggestions.json`. Without a TMDB key only the IMDb database is used, without posters, and nothing can be added.

### Exports

**Location:** `/admin/exports` (Library Tasks → Exports)

![Exports](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/exports.png)

The `[[export]]` entries (configured under **Configuration → Export**, see [Lists](Lists#exports)) with source, target, mode, interval and their last run; **Run now** runs one at once.

### Backups

**Location:** `/admin/backups` (Library Tasks → Backups)

The `[[backup]]` targets (configured under **Configuration → Backup**, see [Backup](Backup)), each with its remote, groups, the counts of waiting, copied, locally removed and failed files, the last run and the newest 30 files with their remote path or error. **Test** checks that rclone reaches the remote, **Retry failed** lets failed copies run again, **Run now** starts the job Run Backups at once.

### Mail Templates

**Location:** `/admin/mail-templates` (Configuration → Mail Templates)

![Mail Templates](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/mail-templates.png)

Every mail the program sends is a template, changed here without changing the program, plus the **Layout** that frames every HTML mail. The **Mail** dropdown picks one, grouped into *Frame*, *To accounts* and *To the admins*; a template changed in the chosen language is marked *(changed)*.

* **Account request approved** (user name and password), **Account request declined**, **Temporary password** (*Forgot password?*): always mailed.
* The messages an account gets by mail when it chose mail for them (My Account → Messages, `user_mail_notification` in [General](General)), each with its own template: **Request approved**, **Request declined**, **Requested title available**, **Report reviewed** (file kept), **Report handled** (file removed, `.Searched` when it is searched again), **Answer to a message** (the admin's `.Answer` under the account's `.Question`), and **Other messages** for anything else (an admin's message to accounts).
* The messages to the admins (Inbox, My Account → Admin notifications, and the `[[notification]]` entries chosen there when they send mail): **Account request** (`.Name`, `.Email`, `.User`, `.Reason`), **File upload** (`.User`, `.Files`), **New request** (`.User`, `.Item`), **File report** (`.User`, `.Item`, `.Reason`, `.Note`), **Message from an account** (`.User`, `.Reason`, `.Text`), **Storage alert** (`.Problems`: lines "folder: state", `.Fine`: folders fine again) and **Connection problem** (`.Client`, `.Recovered`, `.Duration`), each with a button to its page.
* Each of these has the message's `.Title` and `.Message` as the web interface shows them, `.Link` (the page at `public_url`) and `.Lang`, the account's language.
* **Languages:** an account gets its mails and push messages in the language it chose in the account menu (top right → Language), with *Like the browser* in its browser's language at its last sign-in, else English; an account request is answered in the language of the browser it was made with. The **Language** choice edits the templates of one language: a mail uses the changed template of its language, else the program's of that language (the program has German ones), else the changed default, else the program's default (English). A changed template of a language is `config/mail/<name>.<lang>.tmpl`; *Remove my change*, Preview and the tests work per language.
* **Push messages** (`user_push_notification`: Pushover, ntfy, Telegram, which show no HTML) of these messages are the same templates: the subject is the title, the text part the message, so one change covers mail and push. `.Push` is true while a push is made: the program's templates leave the brand out of the push title that way (`{{if not .Push}}{{.Brand.Name}}: {{end}}`). The page (`.Link`) opens on a tap with Pushover and ntfy; Telegram has it in the text. A changed template that fails falls back to the program's, and then to the message as it is. **Push** on the page sends a test to a recipient (an ntfy topic, Pushover user key or Telegram chat ID).
* The notifications of the media groups (`[[media.*.notification]]`: downloads, requests and reports for the admin) keep their `title` and `message` in the config.

* **Visual editor** (every mail): the mail is shown as it looks, made of parts: **Heading**, **Text** (normal, gray, small, caption), **Badge** (a colored label), **Details table** (label and value lines), **Highlighted value** (one value big, e.g. a password), **Quote box** (plain, highlighted, gray), **Button** (to an address of the mail: `Link`, `LoginURL`, `URL`, `AccountURL`; left out when that address is empty), **List** (one line per entry of a list field, e.g. the storage alert's folders) and **Divider**. Click into a text to change it. **Fields** (the user name, the title, the link, ...) are the blue chips: *Insert field* or a click in the field list on the right puts one where the cursor is, with what it holds. A part's toolbar (on hover) moves or removes it and sets **when it is shown** (*Always shown*, or *Only if* a field has a value / is empty, a flag is on / off, a list has entries, a number is 1 / is not 1 for plurals); the same works for a line of a details table and, with *Show only if...*, for selected text (e.g. *at the sign-in page* only when `LoginURL` is set). Selected text can be made **bold** or a **link** to an address of the mail; *Remove* takes the bold, link or condition away again. The subject is a line with fields and conditions; *Brand name in front* puts the brand's name before it in mails, not in push titles. The preview below follows every change. The plain text part (and the push message) is made from the parts: badges and dividers are left out, a button becomes its label and address. All the program's templates open in the visual editor; a template with things it doesn't have (own functions, other HTML) opens as code, with a button to start over visually from the program's template.
* **The Layout in the visual editor**: the frame of every HTML mail, shown around a placeholder for the mail's own part, with its settings on the right: the colors (page around the mail, mail background, text, header background, brand name, subtitle, footer links, footer text), the width of the mail, rounded corners, text size, icon size, the font (system, serif, humanist, typewriter) and whether the brand's icon and subtitle show (`brand_icon`, `brand_subtitle` in [General](General)). The footer line is edited like a mail's text, with fields, links and conditions (by default the web interface's address, else the brand's name; empty: no footer). *The program's look* sets every value back. The layout keeps these settings in a comment at its top; a layout changed as code opens as code.
* **Template code**: the template as Go template code, for everything the visual editor doesn't do. Switching between the tabs carries the changes over.
* Each template has a subject, a text and an HTML part. In the code, the **Subject** has its own field above the editor (one line, with the same fields); the editor holds `{{define "text"}}…{{end}}` and `{{define "content"}}…{{end}}`, and saving puts the subject back as `{{define "subject"}}…{{end}}` into the file (Go templates: `{{.User}}` inserts a field, `{{if .LoginURL}}…{{end}}` only when set). The fields of each are listed above the editor; every mail has `.Brand.Name`, `.Brand.Subtitle`, `.Brand.Icon`, `.URL`, `.LoginURL` and `.AccountURL`.
* The layout shows the icon, name and subtitle of the branding (`brand_icon`, `brand_name`, `brand_subtitle`, else the program's) and links to `public_url`. Mail programs ignore most CSS in `<style>`: style inline, as the program's templates do. Fields are HTML-escaped in the HTML part.
* The icon is linked at `public_url` (`/brand/icon`, no login needed), so mail programs show no attachment for it. Without a `public_url` it is embedded in the mail with `sendmail` and `sendgrid` (Gmail then lists it as an attachment; an SVG icon is left out); `mailgun` can only link it.
* **Preview** shows the edited template with example values (subject, HTML, text) without saving. **Save** keeps it only when it renders, as `config/mail/<name>.tmpl` (in Docker inside the config volume, so it stays over updates); a file changed by hand that fails falls back to the program's template, so the mail still goes. **Back to the program's template** removes the file. **Test** mails the saved template with example values to an address.

### Config Check

**Location:** `/admin/config-check` (System → Config Check, Configuration → Config Check); every configuration page also has **Check the saved configuration** next to the save buttons (the same check without the connection tests, shown below the form)

![Config Check](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/config-check.png)

Looks for settings that keep the downloader from working and lists them as *Problem*, *Warning* or *OK*, each with a **Fix** button to the settings page:

* **Configuration**: references to entries that don't exist (a quality, path, list, notification, downloader or scheduler name), duplicate and missing names - the problems the log reports at start
* **Paths**: the library and import folders of every media group exist, are folders and can be written
* **Media groups**: a library folder, at least one enabled list, a quality with an enabled indexer, and a download client for each indexer of the quality
* **Programs**: ffprobe, ffmpeg, 7-Zip, … as far as the configured media need them (like the setup wizard's tool step)
* **Services**: a TMDb key for movie groups, an OMDb key when OMDb is a metadata source, a Trakt client ID for Trakt lists, the scheduler switched on, the local IMDb database filled
* **Indexers and download clients**: at least one of each; with *Test the connections* every enabled Newznab indexer and every download client is asked (like their **Test** buttons)
* **Templates**: the naming template of every media group and the title and message templates of its notifications parse (with the same functions as when they are used)
* **Regex**: every `required` and `rejected` entry of `[[regex]]` is a valid regular expression
* **Scheduler**: every `interval_*` (`90m`, `1d12h`, `1w`) and `cron_*` (5 or 6 fields, `@daily`) of each `[[scheduler]]` can be used; a bad one leaves its job unscheduled
* **Services** (switches): a metadata source switched on without its key or server - TMDb (`movie_meta_source_tmdb`, `serie_meta_source_tmdb`, alternate titles), OMDb alternate titles, Trakt, Plex and Jellyfin as sources; Last.fm, AcoustID and Discogs in `music_meta_source_priority` without their key; a Plex, Jellyfin or Emby server with only the address or only the token; `refresh_media_servers` without a server; IGDB with only one of client ID and secret; comic groups without a Comic Vine key
* **Indexers** (settings): a url without `http://`/`https://`, no apikey, `limiter_calls_daily` below 50, less than one call every 30 seconds, `timeout_seconds` below 10, `max_entries` below 25
* **Download clients** (settings): unknown type, no hostname, no password where it holds the API key (SABnzbd, NZBVortex, Tribler) or Deluge's password, `deluge_move_after` without `deluge_move_to`
* **Notifications**: the fields each type needs (e.g. pushover: apikey and recipient; csv: output_to), as the **Test** button checks them
* **Qualities** used by a media group: no indexer; for movies and series empty `wanted_resolution` / `wanted_quality`, no cutoff or a cutoff that isn't among the wanted values, every `use_for_priority_*` off
* **Backups**: an enabled backup target without `media_groups`; rclone not found (`rclone_path`)
* **Conversion**: `convert_video`, `convert_audio` or `convert_image` names no template; the extension of converted files (`.mkv`, `.flac`, …) is missing from the import path's allowed extensions
* **Paths**: `use_presort` without `presort_folder_path`, `move_replaced` without `move_replaced_target_path`, `set_chmod` / `set_chmod_folder` that aren't 3-4 octal digits, `min_size` above `max_size`, and an empty `allowed_video_extensions` (movies, series), `allowed_audio_extensions` (music, audiobooks) or `allowed_book_extensions` (books) on a path such a group uses: then every file of the folder is taken and none renamed

An area of the setting checks (templates to paths) without findings shows one **OK** row saying what was checked (e.g. *136 expressions of 9 [[regex]] entries compile*), so the result shows that it ran.

Every connection is tried under [Connection Check](#connection-check), the metadata services in detail under Service Health, free space and disk speed under Storage Health.

### Connection Check

**Location:** `/admin/connection-check` (System → Connection Check)

![Connection Check](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/connection-check.png)

**Check all connections** tries every connection the configuration uses at once (up to 15 seconds each) and lists the ones that fail or warn on top, then all of them by area with address, state (OK, Warning, Error, Off), time and details:

* **Metadata services**: the local IMDb database, TMDB, OMDb, Trakt, TVDB, TVmaze and the music, book and audiobook services (the checks of Service Health; a service without its key is *Off*)
* **Media servers**: Plex, Jellyfin and Emby with their token
* **Indexers**, **Download clients** (like their **Test** buttons) and **Notifications**
* **Lists**: the address of every list source
* **Comics** (Comic Vine, AniList), **Games** (IGDB, TheGamesDB, ScreenScraper), **Photos** (`photo_ai_url`, `ai_image_url`, Nominatim), **Player** (OpenSubtitles, Whisper, karaoke separation, LRCLIB and LyricsOVH for lyrics): only where the configuration uses them
* **Folders**: every `[[paths]]` folder with its presort and replaced-files folders, and the cache folder: exists, is a folder, can be written

A service without a test call counts as reachable when its address answers at all; an answer of 500 or more is a warning. Addresses are shown without their query (keys, passkeys).

### Storage Health / Service Health
* **Storage Health** (`/admin/storage-health`) - free space, permissions and I/O speed of the media paths (also the picture and game folders) with thresholds (preset from `storage_low_space_percent` and `storage_critical_space_percent`) and a continuous monitor. The same free-space check runs on its own every 6 hours (`interval_storage_check` in the [Scheduler](Scheduler)) and sends the admins a **Storage alert** ([General](General))
* **Incidents** (`/admin/incidents`, System menu) - problems the program noticed by itself, open ones first: folders low on space or not reachable (from the storage check, `interval_storage_check`) and outside services that stopped answering (indexers, download clients, metadata and notification services: after 5 failed requests in a row their requests are paused and retried later). Each row shows what, the details, when it began and ended and how long it lasted; a problem that comes back within 30 minutes continues its incident (*came back n times*). Incidents are kept 90 days in `config/incidents.json`; **Remove the ended ones** clears the list. **Mute** on an open incident stops its notifications: a muted storage incident sends no daily reminder and no alert after a restart, only when it gets worse (low to critical) or the folder is fine again; a muted connection problem doesn't announce its end. **Unmute** turns them on again; a new incident starts unmuted. **Retry now** on an open connection problem tries the paused service at once instead of waiting: where Service Health has a test for it (TMDb, OMDb, TVDB, TVmaze, Trakt, the music, book and audiobook providers) it runs that test - when it works the requests run again and the incident ends; for the others (indexers, download clients, notification services) the next request is sent at once and decides. A connection problem and its end go to the admins as the admin notification **Connection problem** (My Account → Messages; default: the bell), storage problems as **Storage alert**
* **Service Health** (`/admin/service-health`) - checks IMDB, Trakt, indexers, notifications and the metadata APIs (OMDB, TVDB, TMDB, book, audiobook and music providers); TVDB with a lookup by ID, the only kind of request the app makes there (TVDB's search needs a login, so series are found by name on Trakt or TMDB). **Detailed Testing** goes one step further for the services that answer: the IMDB database counts its titles, TMDB, OMDb, Trakt, TVDB and TVmaze look up a known movie or series (The Matrix, Breaking Bad) and show the title they return, and every indexer shows its capabilities (server name, search types, number of categories) and the result count of a search for "test". The results are listed under each service; a lookup that fails marks the service as an error. API keys are shown as `***` in the messages

![Service Health](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/service-health.png)

## Tools & Features

### 1. Cron Generator

**Location:** `/admin/crongen`

Generate and validate cron expressions for task scheduling.

**Features:**

**Quick Presets:**
* Every 30 seconds: `*/30 * * * * *`
* Every 5 minutes: `0 */5 * * * *`
* Every hour: `0 0 * * * *`
* Daily at midnight: `0 0 0 * * *`
* Daily at noon: `0 0 12 * * *`
* Weekly (Sunday): `0 0 0 * * 0`
* Monthly: `0 0 0 1 * *`

**Manual Input Fields:**
* **Second** (0-59)
* **Minute** (0-59)
* **Hour** (0-23)
* **Day** (1-31, supports `L` for last day)
* **Month** (1-12, supports `JAN-DEC`)
* **Weekday** (0-6, 0=Sunday, supports `SUN-SAT`)

**Real-time Validation:**
* Human-readable cron descriptions
* Shows next execution times
* Validates expression syntax
* Copy generated expression to clipboard

**Example Expressions:**
```
0 0 * * * *        # Every hour at :00
0 */15 * * * *     # Every 15 minutes
0 0 0 * * 1-5      # Weekdays at midnight
0 0 12 1 * *       # First day of month at noon
0 30 9 * * 1,3,5   # Monday, Wednesday, Friday at 9:30 AM
```

**From the config:** every *Cron Schedule* field on the Scheduler config page has a wand button that opens the generator in an overlay, started from the field's current expression. **Use this value** writes the result back into the field (save the form to keep it).

**API Endpoint:**
* `POST /admin/crongen/validate` - Validate cron expression

### 2. Naming Generator

**Location:** `/admin/naming-generator`

Builds and checks the Go templates for file and folder names and for notification messages:

* Choose what the template is for, start from an example or an empty editor, and click fields in the **Fields** panel (searchable, grouped by category) to insert them at the cursor.
* While you type, the template is checked (syntax and field names, with suggestions for misspelled fields) and rendered with sample data.
* **Copy** puts the template on the clipboard for the config.

**Template types:** Movies, Series, Music, Books, Audiobooks (the `naming` of a media group) and Notification (title and message of a media group notification). The type filters the Fields panel to the data that media type fills, and the examples are grouped by type. Every type has at least one example; the music and audiobook examples are the letter/artist and letter/author layouts.

**From the config:** the *File Naming Template* of a media group and the *Notification Title/Message Template* fields have a wand button that opens the generator in an overlay, set to the media type of the group and started from the field's template. **Use this value** writes the result back into the field. **Open as page** opens the same state in a new tab.

**Available Fields (Movies):**
* `{{.Dbmovie.Title}}` - Movie title
* `{{.Dbmovie.Year}}` - Release year
* `{{.Dbmovie.ImdbID}}` - IMDB ID
* `{{.Dbmovie.Runtime}}` - Runtime in minutes
* `{{.Dbmovie.Genres}}` - Genre list
* `{{.Dbmovie.VoteAverage}}` - Average rating
* `{{.Source.Resolution}}` - Video resolution (1080p, 720p, etc.)
* `{{.Source.Quality}}` - Source quality (BluRay, WEB-DL, etc.)
* `{{.Source.Codec}}` - Video codec (x265, x264, etc.)
* `{{.Source.Audio}}` - Audio codec (DTS, AC3, etc.)
* `{{.Source.Proper}}` - Boolean: is proper release
* `{{.Source.Extended}}` - Boolean: is extended edition
* `{{.Source.Repack}}` - Boolean: is repack
* `{{.Source.Imdb}}` - IMDB ID from release

**Available Fields (Series):**
* `{{.Dbserie.Seriename}}` - Series name
* `{{.DbserieEpisode.Season}}` - Season number
* `{{.DbserieEpisode.Episode}}` - Episode number
* `{{.DbserieEpisode.Identifier}}` - S##E## format
* `{{.DbserieEpisode.Title}}` - Episode title
* `{{range .Episodes}}E{{printf "%02d" .}}{{end}}` - Multiple episodes
* `{{.Dbserie.ImdbID}}` - IMDB ID
* `{{.Dbserie.ThetvdbID}}` - TVDB ID
* `{{.Source.*}}` - Same as movies

**Available Fields (Notifications):**
* `{{.Time}}` - Timestamp
* `{{.Title}}` - Media title
* `{{.Year}}` - Release year (movies)
* `{{.Season}}` - Season number (series)
* `{{.Episode}}` - Episode number (series)
* `{{.Identifier}}` - Episode/year identifier
* `{{.SourcePath}}` - Original file path
* `{{.Targetpath}}` - Destination path
* `{{.Configuration}}` - Media group name
* `{{.Replaced}}` - Array of replaced files
* `{{range .Replaced}}{{.}},{{end}}` - Iterate replacements

**Features:**
* Drag-and-drop field selection
* Template structure presets
* Field search functionality
* Live template preview
* Template validation
* Category-based field organization
* Copy generated template to clipboard

**Example Templates:**
```toml
# Movie naming
"{{.Dbmovie.Title}} ({{.Dbmovie.Year}})/{{.Dbmovie.Title}} ({{.Dbmovie.Year}}) [{{.Source.Resolution}} {{.Source.Quality}}]"

# Series naming
"{{.Dbserie.Seriename}}/Season {{printf \"%02s\" .DbserieEpisode.Season}}/{{.Dbserie.Seriename}} S{{printf \"%02s\" .DbserieEpisode.Season}}E{{printf \"%02d\" .DbserieEpisode.Episode}}"

# Notification message
"{{.Title}} - moved from {{.SourcePath}} to {{.Targetpath}}"
```

**API Endpoints:**
* `GET /admin/naming-generator/fields/:type` - Get available fields
* `POST /admin/naming-generator/preview` - Preview template
* `POST /admin/naming-generator/verify` - Verify syntax

### 2.1 Qualities

**Location:** `/admin/qualities` (Config Helpers → Qualities)

The entries of the database table `qualities`: the resolutions, sources, codecs, audio codecs and music audio formats the parser recognizes in release and file names, with their priority (higher is better). Each type is a tab (with its number of entries), its entries best first; after saving or deleting an entry its type's tab is open.

* **Add** (per type) or **Edit** (per entry) opens the form above the lists: type, name, priority, strings (comma-separated words, matched as whole words, case ignored), regex with regex group and **Use regex**. The wand next to the regex opens the Regex Tester to build and try the pattern.
* While you type, the form is checked: empty name, a name the type already has, an invalid regex or a missing group, a regex without `(?i)`, a regex that isn't used, strings or a priority shared with another entry of the type. **Test name** shows whether the entry recognizes that name (by string or by regex) and, folded, what all saved qualities recognize in it.
* **Delete** removes an entry after a confirmation.
* Drag the entries (or use ↑ ↓) into the wanted order and press **Save order**: the entries get the type's existing priorities from the highest down, so only the order changes.

Changes take effect at once (parser patterns, priority table and the cutoffs of the quality profiles are rebuilt), no restart needed. Quality profiles can still reorder entries for themselves with their reorder rules (Quality Reorder, Quality Priorities).

### 3. Quality Reorder

**Location:** `/admin/quality-reorder`

Manage quality detection priority and parsing rules.

**Quality Types:**
1. **Resolution** - 1080p, 720p, 2160p, 480p, etc.
2. **Quality** - BluRay, WEB-DL, HDTV, DVDRip, etc.
3. **Codec** - x264, x265, HEVC, AV1, etc.
4. **Audio** - AAC, DTS, TrueHD, AC3, etc.

**Features:**
* Set numeric priority values (higher number = higher priority)
* Reorder quality detection sequence
* Add custom quality detection rules
* Remove quality rules
* Reset to default rules
* Profile-specific quality configuration

**Priority Management:**
* Each quality item has a priority score
* Higher priority items are preferred during parsing
* Used for automatic quality selection
* Affects upgrade decisions

**Adding Custom Rules:**
1. Select quality type (Resolution/Quality/Codec/Audio)
2. Enter quality name (e.g., "4K", "UHD")
3. Optionally provide regex pattern for detection
4. Set priority value
5. Save rule

**API Endpoints:**
* `GET /admin/quality-reorder` - Get current quality rules
* `POST /admin/quality-reorder` - Update quality rules
* `POST /admin/quality-reorder/add-rule` - Add new rule
* `POST /admin/quality-reorder/reset-rules` - Reset defaults
* `GET /admin/quality-profile-rules` - Get profile rules

### 4. Test Parsing

**Location:** `/admin/testparse`

Test file name parsing against configured regex patterns.

**Purpose:** Validate that release names are correctly parsed to extract quality information.

Every media config can be chosen, comics and game groups included. The result lists the ids found for the type (movie, series, book, comic, audiobook, album). For a game group it shows the name as the game scan reads it (title, region, year, flags), the group's games of that title, and the wanted games a release of this name would be downloaded for, with their score.

**Input:**
* Filename or release name string
* Optional: Select specific regex configuration to test

**Testing Against:**
* Configured regex patterns from quality profiles
* Global scanning patterns
* Quality detection rules

**Output:**
* **Matches Found:** True/false indicator
* **Extracted Values:**
  * Resolution (1080p, 720p, etc.)
  * Quality (BluRay, WEB-DL, etc.)
  * Codec (x265, x264, etc.)
  * Audio (DTS, AC3, etc.)
  * Proper/Repack flags
* **Match Details:** Which pattern matched
* **Error Messages:** If parsing failed

**Example Test Cases:**
```
Input: "The.Matrix.1999.1080p.BluRay.x264.DTS-HD"
Output:
  Resolution: 1080p
  Quality: BluRay
  Codec: x264
  Audio: DTS

Input: "Breaking.Bad.S01E01.720p.WEB-DL.x265.AAC"
Output:
  Season: 01
  Episode: 01
  Resolution: 720p
  Quality: WEB-DL
  Codec: x265
  Audio: AAC
```

**API Endpoints:**
* `GET /admin/testparse` - Display test page
* `POST /admin/testparse` - Execute parsing test

### 5. Test Naming

**Location:** `/admin/namingtest`

Test naming templates with sample data before deploying to production.

**Purpose:** Preview how naming templates will format actual files.

For a game group, enter the game's title, year and system: the result is the folder and file name the import gives a download of the file path.

**Input:**
* Template string with placeholders
* Test data selection (choose sample movie/series)
* Manual field value overrides

**Features:**
* Live template preview
* Variable substitution validation
* Error detection for invalid templates
* Format string validation (printf)
* Escaped character support
* Multiple test cases

**Output:**
* **Generated Filename/Path:** Preview of final result
* **Validation Errors:** Invalid syntax, missing variables
* **Warnings:** Potential issues

**Example Tests:**
```
Template:
"{{.Dbmovie.Title}} ({{.Dbmovie.Year}})/{{.Dbmovie.Title}} [{{.Source.Resolution}}]"

Sample Data:
  Title: "The Matrix"
  Year: 1999
  Resolution: 1080p

Result:
"The Matrix (1999)/The Matrix [1080p]"
```

**API Endpoints:**
* `GET /admin/namingtest` - Display test page
* `POST /admin/namingtest` - Execute template test


### 6. Test Metadata

**Location:** `/admin/moviemetadata`

Look up one title at a provider and see the returned fields - to check API keys and what a provider knows about a title.

* Choose the **media type** (movie, series, episode, book, audiobook, music) and the **provider**:
  * Movies/series/episodes: TMDB, OMDb, Trakt, TVDB, TVmaze and **IMDb (local database)**
  * Books and audiobooks: OpenLibrary, Goodreads, Audnex, Audible
  * Music: MusicBrainz, Discogs, Deezer, iTunes, Last.fm, TheAudioDB
* Enter the ID the provider expects (the label says which) - **Use test value** fills in a known example
* The IMDb provider reads the local IMDb database (`init_imdb`). Episodes need `tvEpisode` in `[imdbindexer] indexed_types`.
* The **app lookup** runs the application's own metadata update for an item and can optionally write the result to the database (**Update DB**)

### 7. Trakt Authentication

**Location:** `/admin/traktauth`

Connects the application to your Trakt account (needed for private lists and removing entries from lists). Note: Trakt currently requires a paid account (Trakt VIP) for API access.

1. **Get authorization URL** and open it, approve access on Trakt
2. Paste the code and **store** it - the token is saved in `config/trakt_token.json`
3. Token status, **Refresh token**, **Revoke token** and **Test API** are on the same page

API: `GET /api/trakt/authorize`, `GET /api/trakt/token/:code`, `GET /api/trakt/user/:user/:list`


### 7.1 TMDB Authentication

**Location:** `/admin/tmdbauth`

Lets the app change your TMDB lists (TMDB lists with `list_sync = "export"` or `"both"`, see [Lists](Lists#general-parameters)). **Authorize with TMDB** opens TMDB, where you approve the app; TMDB sends you back and the approval is kept in `tmdb_token.json` next to the config. **Remove the authorization** deletes it. Needs the TMDB API *Read Access Token* as `themoviedb_apikey`.

### 8. Match Tester (BETA)

**Location:** `/admin/matchtester`

Choose any media config (grouped by type); the type of the config decides which matcher runs. Runs the import matcher **read-only** over the folders of an import path (`data_import`) or a `move_unprocessed` reason folder. For each entry it shows every candidate (database and providers) with its match distance, the rename plan and the quality decision. Select entries and a candidate to organize them. Album folders (music, audiobooks) are one entry each; movie, series, book and comic folders get one entry per media file. Comic candidates are the comics of the file's series in the database and the series Comic Vine and AniList know by its name; picking a provider's series adds the comic of the file's number to the list. Folders are tested a page at a time.

### 9. Feed Parser

**Location:** `/admin/feedparse`

Dry run of a list import: choose the media group, list and feed type and see which entries would be added. Nothing is written.

### 10. Folder Organizer

**Location:** `/admin/folderstructure`

Organize one folder by hand with a media group and path templates, optional runtime check, deleting wrong-language files and a manual ID. Use **dry run** first - organizing moves and renames files.

### 11. Regex Tester

**Location:** `/admin/regex-tester`

Paste a release or file name; the results update while you type:

* **Regex configs**: for each regex config (and the quality profiles using it), whether a search would accept the name: at least one required pattern must match and no rejected pattern may match. The matching pattern and the matched text are shown. Patterns are tested as written, so they are case-sensitive unless they start with `(?i)`.
* **Qualities**: which resolution, source, codec, audio and audio format entries match, by their strings (whole words) or their regex.
* **Parser patterns**: what the parser's own patterns find (season, episode, identifier, date, year, audio, IMDb and TVDB IDs).

**Show non-matching** also lists every pattern that doesn't match. The complete parse of a name is on **Test Parsing**.

### 11.1 TMDb Discover Builder

**Location:** `/admin/tmdb-discover` (Config Helpers; also the wand button next to each **TMDB Discover Parameters** entry of a list, which opens it with the entry's value and the list's type, movies or series, and writes the result back with **Use this value**)

Builds the `tmdb_discover` parameters of a `tmdbmoviediscover` / `tmdbshowdiscover` list:

* **Movies / Series** and **Sort by**.
* **Genres**: click once to require a genre (`with_genres`), twice to exclude it (`without_genres`), a third time to clear it; required genres are combined as *all of them* (`,`) or *any of them* (`|`).
* **Companies** (`with_companies`), **People** (`with_people`, movies only), **Keywords** (`with_keywords`) and **Exclude keywords** (`without_keywords`): search by name and click a result to add its ID; each list is combined with `,` (all) or `|` (any). **Networks** (`with_networks`, series only) are added by ID - TMDb has no network search.
* **Filters**: release (movies) or first air date (series) from/until, original language, rating and votes at least, runtime at least/at most, region (movies), include adult titles, include videos (movies).
* **Other parameters**: everything the form doesn't know is kept as it is.

The **Parameters** box shows the result as you go and can be edited: a change there fills the form. **Preview** asks TMDb and shows the number of titles and the first page. Genres, the search and the preview need `themoviedb_apikey`.

### 12. Notification Test

**Location:** `/admin/pushovertest`

Send a message with your own title and text through any configured notification (all types).

### 13. Media Cleanup

**Location:** `/admin/media-cleanup`

Scans for orphaned files, duplicates, broken database links and empty directories (by media type, minimum file size and paths). A media type limits the scan to the folders of its groups. Comics, pictures and games are covered too: images count as media only in picture folders (beside a movie they are artwork), and game folders are only checked for broken links (their scan lists every file).

### 14. API Testing

**Location:** `/admin/api-testing`

Test the API key, run quick actions (debug stats, queue, configurations, database backup), start jobs, and call any API endpoint or search.

## Job Management

**Location:** `/admin/jobmanagement`

![Job Management](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/jobs.png)

Start a job by hand: choose the **media group** (movies, series, music, books, audiobooks), the **job type** - only the jobs that exist for that media type are offered (e.g. `data`, `feeds`, missing/upgrade searches, RSS, metadata refresh, `checkmissing`, `checkreachedflag`, `clearhistory`) - and optionally a **list** from the dropdown of the group's lists. **Start Job** puts it into the queue.

## Database Management

**Location:** `/admin/database/<table>` (table dropdown in the sidebar)

![Database table](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/database-table.png)

* Paged table of every database table with per-table filters (e.g. title, year, list, quality, download state)
* **Add Record**, **Edit Record** and **Delete** per row. Deleting a row also deletes or unlinks the rows that point to it, as the database schema declares: a movie entry goes with its files and download history, a series entry with its episode entries, a picture with its tags, faces, likes and comments, an account with its passkeys and 2FA settings; an author is removed from its books (the books stay), a deleted person from its faces. With MySQL, which keeps no such links, a row that other rows still point to is not deleted; the message names those rows (`movie_files.movie_id (1), movie_histories.movie_id (4)`), which you delete first.
* In Add and Edit, type in reference dropdowns such as **Database Reference** to search the referenced table. The current reference stays selected until you choose another result or clear it.
* Table-specific actions per row, e.g. **View Files**, start a search for a list entry, refresh metadata
* Foreign-key columns link to the referenced row
* File tables show size (GB), runtime (min), bitrate (kbps) and audio languages

## Database Maintenance

**Location:** `/admin/dbmaintenance`

* Integrity check, backup, vacuum
* Fill IMDB data, clear cache
* **Copy to MySQL** (shown while SQLite is in use and `database_dsn` / `imdb_database_dsn` are set): copies both databases into MySQL/MariaDB, see [General](General#mysql-or-mariadb-instead-of-sqlite)
* Preview and delete orphaned rows
* Preview and apply a root path repair (music, audiobooks, books)
* Remove old job history (days to keep)
* Clear a table or delete a record by ID (destructive - make a backup first; with SQLite the rows pointing to it go too, as above)

Automatic backups and checks are configured in the scheduler (`interval_database_backup`, `interval_database_check`).

## Tips

1. **Back up** with Database Maintenance before larger changes
2. Use the **connection tests** on the configuration pages before saving
3. Use **Test Parsing**, **Test Naming** and the **Match Tester** to understand why something isn't found or organized
4. Check **Statistics → Download Activity** for items downloaded again and again - their downloads never import
5. Set a strong `webapikey` - it is the API key and resets admin passwords - and create an admin account of your own, so the built-in `admin` login is off

## Appearance and language

* **Theme**: light, dark or automatic (account menu); kept per account.
* **Language**: English or German (account menu, or the browser's language); metadata texts are translated where the sources have them. The public pages (share links and their player, photo shares, galleries, public albums) have a language list at the bottom for visitors without an account: the choice is kept in the browser (cookie `gmd_lang`, a year); *Like the browser* removes it. A signed-in account's own language setting comes first.
* The interface uses AdminKit; the footer stays visible at the bottom of the window.
