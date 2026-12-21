# General Configuration

General settings control application behavior, logging, workers, metadata sources, and external API integration.

On the **General** configuration page, the services have a **Test** button next to their field: it tries the service with the values in the form, also before saving (API keys of TMDb, OMDb, Trakt (client ID; the secret is checked when authorizing), Last.fm, AcoustID, Discogs, TheAudioDB, Comic Vine, Goodreads, OpenSubtitles (with user and password: a login), IGDB, TheGamesDB, ScreenScraper; Plex, Jellyfin and Emby with their tokens; the Headless Chrome, Whisper, photo AI and karaoke separation services). **upload_dir** has a folder browser.

## General Section

Application-wide settings for web interface, logging, workers, and performance.

### Web Interface

* **webport**: Port for web interface and API (as string, e.g., `"9090"`)
* **webapikey**: API authentication key for all API endpoints, the password of the built-in `admin` login while no account has the admin role, and the key that resets an admin account's password on the login page (`/login/admin-reset`). A new config file gets a random key (see [Web](Web#accessing-the-web-interface) for the first start)
* **web_portal_enabled**: Serve the web interface (default: `true`). `false`: no web page at all (login, admin and end-user pages, share links, photo galleries and public photo albums, `/static`); only the REST API (`/api/movies`, `/api/series`, ..., `/api/queue`), the app endpoints (Jellyfin, Subsonic, WebDAV, OPDS, DLNA) and Swagger answer. Turn it back on in `config.toml`, then restart the program; with **enable_file_watcher** on, saving the file is enough (the page that turns you away says which applies)
* **public_url**: The address the web interface is reached at from outside, e.g. `https://media.example.org`, behind a reverse proxy with its path (`https://example.org/media`). Links in mails and push messages use it (sign in, the page of a message). Empty: the address the web interface was last reached at by a signed-in account (`X-Forwarded-Proto` and `X-Forwarded-Host` of a reverse proxy are honoured, a path prefix isn't); until then mails go out without links. The sign-in page's *Forgot password?* never sets it: a forged `Host` header can't put another address into reset mails.
* **registration_enabled**: Offer **Request an account** on the login page (default: `false`); needs `user_mail_notification`, since the login goes out by mail - see [Web](Web#my-account).
* **password_reset_disabled**: Hide **Forgot password?** on the login page (default: `false`), so no account can get a temporary password by mail; admins still set passwords under Users. Without `user_mail_notification` the link is hidden anyway - see [Web](Web#my-account).
* **password_min_length**: Shortest password a web account may set (default: `10`; less than 8 counts as 8). Checked when a password is set or changed - on the Users page, under My Account and for new accounts; existing passwords keep working.
* **require_two_factor**: Accounts that must set up a second login factor (an authenticator app or a passkey, My Account → Security, see [Web](Web#my-account)): `""` nobody (each account decides, default), `"admins"`, `"all"`. Until it has one, such an account only reaches My Account; `"admins"` and `"all"` include the built-in `admin` login. The REST API's `apikey` and the app logins (WebDAV, Jellyfin, Subsonic, …) ask no second factor.
* **password_char_classes**: How many of the four kinds of characters a password needs - lowercase letters, uppercase letters, digits, other characters (default: `3`, "3 of 4"; `1` = any password of the minimum length). Letters of every script count (ä, Ö, …).

### HTTP

* **user_agent**: User-Agent string sent with HTTP requests to external APIs (default: `"go-media-downloader/2.0"`). A list and a series config entry can send their own instead (`user_agent` there, see [Lists](Lists))
  * Some APIs (e.g., MusicBrainz) require a descriptive User-Agent for identification

### Logging

* **log_level**: Logging verbosity (`debug`, `info`, `warning`, `error`)
* **db_log_level**: Database query logging level (warning: `debug` is very slow)
* **log_file_size**: Maximum log file size in MB before rotation
* **log_file_count**: Number of rotated log files to keep
* **log_compress**: Compress old log files (default: `false`)
* **log_to_file_only**: Disable console output, log to file only (default: `false`)
* **log_colorize**: Enable colored console output (default: `false`)
* **time_format**: Timestamp format (`RFC3339`, `ISO8601`, `RFC1123`, `RFC822`, `RFC850`)
* **time_zone**: Timezone for timestamps (`local`, `utc`, or IANA timezone like `America/New_York`)
* **log_zero_values**: Also log empty/zero values - useful for debugging configuration, but more verbose (default: `false`)

### Worker Pools

Control parallel processing for different task types:

* **worker_metadata**: Parallel metadata lookup jobs (default: `1`)
* **worker_files**: Parallel file scanning jobs (default: `1`)
* **worker_parse**: Parallel file parsing jobs (default: `1`)
* **worker_search**: Parallel search operations (default: `1`)
* **worker_rss**: Parallel RSS processing jobs (default: `1`)
* **worker_indexer**: Parallel indexer queries (default: `1`)

### Performance & Caching

* **cache_duration**: Cache expiration time in hours (default: `12`)
* **disable_variable_cleanup**: Experimental - keep internal variables in memory longer instead of cleaning them up promptly (default: `false`, recommended)
* **cache_auto_extend**: Reset cache expiry on access (default: `false`)
* **use_indexed_cache**: Enable O(1) hash-based cache lookups (default: `false`)
* **use_media_cache**: RAM caching for media metadata (default: `false`)
* **use_file_cache**: RAM caching for file listings (default: `false`)
* **use_history_cache**: RAM caching for download history (default: `false`)
* **searcher_size**: Initial buffer size for search results (default: `5000`)
* **move_buffer_size_kb**: File copy/move buffer size in KB (default: `1024`)
* **use_file_buffer_copy**: Enable buffered file copying (default: `false`)
* **min_free_space_gb**: Free space in GB the library drives keep: no release is sent to the download client while the first data path of its media group has less, and no file is copied into the library when less would remain (moves on the same drive always run). Default: `0` (no check)
* The scheduled job *Check Storage* (every 6 hours; `interval_storage_check` / `cron_storage_check` in the [Scheduler](Scheduler)) looks at every data and import folder of the media, picture and game groups: is it reachable, how much space is free. A folder below `storage_low_space_percent` (low) or `storage_critical_space_percent` (critical) free space, or one that can't be reached, sends the admin notification **Storage alert** - when a folder gets worse, when it is fine again, and once a day while problems stay. A folder whose incident is muted (Incidents page) only sends one when it gets worse (low to critical) or is fine again. Admins choose where it goes under My Account → Messages (default: the bell in the web interface).
* **storage_low_space_percent**: Free space in percent of the drive below which a folder gets a low-space alert; also the default of the Storage Health page. A [path](Path) can set its own (`storage_low_space_percent` there). Default: `10`
* **storage_critical_space_percent**: Free space in percent below which a folder is critical (not above `storage_low_space_percent`). A [path](Path) can set its own. Default: `5`

### Scheduler

* **scheduler_disabled**: Disable all scheduled tasks globally (default: `false`)
* **use_cron_instead_of_interval**: Convert interval schedules to cron internally (default: `false`)

### Database

* **database_type**: `sqlite` (default: the files `data.db` and `imdb.db` in `./databases`) or `mysql` (a MySQL 8 or MariaDB 10.6 server or newer). Takes effect after a restart
* **database_dsn**: the MySQL connection of the main database, `user:password@tcp(host:3306)/database`. The database must exist; the program creates its tables on the first start
* **imdb_database_dsn**: the MySQL connection of the IMDb database, in a database of its own (the IMDb import replaces its tables)
* **max_database_backups**: Maximum number of database backup files to retain (default: `0`, disabled). They are written to `./backup` (Docker: the `/app/backup` volume; map it to a host folder so the backups outlive the container, see [Install](Install))
* **database_backup_stop_tasks**: Pause tasks during database backup (default: `false`)

#### MySQL or MariaDB instead of SQLite

1. Create two empty databases and a user that may create tables and triggers in them, for example:
   ```sql
   CREATE DATABASE gmd CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE DATABASE gmd_imdb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER 'gmd'@'%' IDENTIFIED BY 'secret';
   GRANT ALL ON gmd.* TO 'gmd'@'%';
   GRANT ALL ON gmd_imdb.* TO 'gmd'@'%';
   ```
2. Set `database_dsn` and `imdb_database_dsn`; leave `database_type` at `sqlite` for now.
3. To take your data along: **Tools → Database Maintenance → Copy to MySQL**. It copies `data.db` and `imdb.db` into the two databases (replacing what they hold) as the background job `CopyToMySQL`; the log says when it is done. A new install skips this step.
4. Set `database_type = "mysql"` and restart.

Notes:

* The SQLite files stay as they are, so going back is setting `database_type = "sqlite"` again (changes made in MySQL meanwhile stay in MySQL).
* Backups: **Create Database Backup** and `max_database_backups` are for SQLite. Back up a MySQL server with its own tools (`mysqldump`, `mariadb-backup`). **Vacuum** does nothing there; the integrity check runs `CHECK TABLE` over every table.
* Texts in a column the program looks things up by (titles, paths, names) are stored up to 768 characters.
* The IMDb import (`init_imdb`) still builds a SQLite file first; the program then loads it into the IMDb database table by table.

### File Operations

* **enable_file_watcher**: Auto-reload config.toml on file changes (may use more RAM) (default: `false`)
* **config_skip_comments**: When the program saves config.toml (settings pages, setup wizard), leave out the description comment above every setting. The file gets much shorter; the descriptions stay on the settings pages and here. Applies from the next save. Default: `false`
* **config_skip_empty**: When saving, leave out settings whose value is empty (`''`, `[]`, `{}`), `0` or `false`, with their comment. A missing setting reads exactly like one with that value, so nothing changes and defaults still apply. Together with `config_skip_comments` a typical config.toml shrinks to about a sixth of its lines. The **Series Config** page saves its files (series, books, audiobooks, music, comics: `manual_config_file`) the same way; they never have comments. There an empty value that overrides a `[global]` default (e.g. `dont_search = false` while `[global]` has `search = false`) is kept. Default: `false`

### Indexer Behavior

* **failed_indexer_block_time**: Minutes an indexer is skipped after it failed (default: `5`). A search or RSS request that errors (connection, server error, bad answer) blocks it; *no results*, rate limits (the indexer's own wait) and cancelled searches don't. The blocks are in the database table `indexer_fails`.

### Parsing

* **disable_parser_string_match**: Use regex-only parsing instead of string matching (default: `false`)

## Metadata Sources

* **certification_country**: Country whose age ratings movies and series get from TMDb (two letters: `DE` FSK, `US`, `GB`, `FR`, …); without one there, the US rating. They are fetched in the background (job FillAgeRatings, every 6 hours, needs a TMDb key) and with each movie metadata refresh, show in the Library details and drive the accounts' age limit ([Web](Web#users-and-requests)). Changing it fetches all again. Default: `US`
* **age_limit_show_unrated**: Accounts with an age limit also see titles without a known rating. Default: `false`

Configure which metadata APIs to use for movies and TV series.

### Movie Metadata Sources

Each switch turns a source on for both uses: identifying a movie by its title (RSS and file names, `movie_rss_meta_source_priority` / `movie_parse_meta_source_priority`) and fetching its details in `movie_meta_source_priority` order. A source in a priority list whose switch is off is skipped. Missing in the file means `false`; a new configuration has IMDb and TMDb on. Config Check warns when every source of a list is switched off.

* **movie_meta_source_imdb**: Use the local IMDb database: titles, years, ratings, runtimes, no plot (recommended: `true`)
* **movie_meta_source_tmdb**: Use The Movie Database API (has most info, needs `themoviedb_apikey`, recommended: `true`)
* **movie_meta_source_omdb**: Use the Open Movie Database API (needs `omdb_apikey`; optional if IMDb is on)
* **movie_meta_source_trakt**: Use Trakt for movie details (needs `trakt_client_id`); not used to identify titles

### Movie Alternate Titles

Enable/disable alternate title lookups:

* **movie_alternate_title_meta_source_imdb**: IMDB alternate titles
* **movie_alternate_title_meta_source_tmdb**: TMDB alternate titles (recommended)
* **movie_alternate_title_meta_source_trakt**: Trakt alternate titles

### Series Metadata Sources

* **serie_meta_source_tmdb**: Use TMDB for series metadata
* **serie_meta_source_trakt**: Use Trakt for series (has episode runtime, recommended)
* **serie_alternate_title_meta_source_imdb**: IMDB alternate titles for series
* **serie_alternate_title_meta_source_trakt**: Trakt alternate titles for series
* **serie_meta_source_plex**: Use your Plex server (`plex_server_url`, `plex_token`) for series and episodes - only series in your Plex libraries, matched by TVDB, IMDb or TMDb ID; episode titles, plots and air dates fill gaps the other sources leave (e.g. plots in your library language). Default: `false`
* **serie_meta_source_jellyfin**: The same with your Jellyfin server (`jellyfin_server_url`, `jellyfin_token`); `jellyfin` must be in `serie_meta_source_priority` too. Default: `false`
* **emby_server_url**, **emby_token**: An Emby server (and API key) told about imports
* **refresh_media_servers**: After files were organized, the Plex, Jellyfin and Emby servers above scan them: Plex the section holding the folder (only that folder when a section's folder matches, else every section of the type), Jellyfin and Emby the new files' folders. Imports within a minute go together. Default: `false`
* **media_server_path_map**: When the media servers see the library under other paths (Docker), `"app path=server path"` entries, e.g. `["/data2=/mnt/archive"]`; the longest matching prefix counts. Default: `[]`
* **plex_path_map**, **jellyfin_path_map**, **emby_path_map**: The same entries for one server only, when it sees the library under other paths than the others. When set, `media_server_path_map` doesn't apply to that server. Default: `[]` (`media_server_path_map`)
* **movie_meta_source_jellyfin**: Use your Jellyfin server for movies (only movies in its libraries, matched by IMDb or TMDb ID). It is asked only when `jellyfin` is also in `movie_meta_source_priority` (the default list doesn't have it). Default: `false`

### Source Priority

Define which sources take precedence (first in array has highest priority):

* **movie_meta_source_priority**: Priority for movie details: `imdb`, `tmdb`, `omdb`, `trakt`, `plex`, `jellyfin` (e.g., `["imdb", "tmdb", "trakt"]`). On a refresh the first source that is switched on may overwrite stored fields, later ones only fill empty fields. One exception, the runtime: a round 60, 90 or 120 minutes (IMDb gives TV movies their two-hour broadcast slot, ads included) is replaced by a later source's exact minutes. Default: `["imdb", "tmdb", "omdb", "trakt"]`
* **movie_parse_meta_source_priority**: Sources that identify a movie from a file name: `imdb`, `tmdb`, `omdb` (e.g., `["imdb", "tmdb"]`). Default: `["imdb", "tmdb", "omdb"]`
* **movie_rss_meta_source_priority**: Sources that identify a movie from an RSS title: `imdb`, `tmdb`, `omdb` (keep minimal for speed, e.g., `["imdb"]`). Default: `["imdb", "tmdb", "omdb"]`
* **serie_meta_source_priority**: Priority for series metadata: `tvdb`, `tvmaze`, `tmdb`, `trakt`, `plex`, `jellyfin`. The first source that delivers data may overwrite stored fields on a refresh, later ones only fill empty fields; episodes are listed by TVDB when it's in the list; `trakt`, `plex` and `jellyfin` then fill missing episodes and episode fields in list order (`tvmaze` and `tmdb` don't add episodes). `tmdb`, `trakt`, `plex` and `jellyfin` also need their `serie_meta_source_*` switch. Default: `["tvdb", "tvmaze", "tmdb", "trakt"]`

### Music Metadata Sources

* **music_meta_source_priority**: Active music metadata providers in priority order. A change applies when the general settings are saved (or config.toml is reloaded)
  * Empty list enables all providers in default order: `musicbrainz → acoustid → lastfm → discogs → deezer → theaudiodb → itunes`
  * To disable a provider, omit it from the list (e.g., `["musicbrainz", "lastfm", "discogs"]` skips AcoustID)
  * Warning: removing `musicbrainz` severely limits track-listing lookups
* **music_meta_source_penalties**: Extra match distance for candidates from specific providers - a positive value makes them harder to match
  * Example: `music_meta_source_penalties = { discogs = 0.05, lastfm = 0.1 }`

### Audiobook Metadata Sources

Audible always identifies an audiobook (by its ASIN, in the group's `audible_region`) and gives its title, authors, narrators, series and runtime.

* **audiobook_meta_source_priority**: The other sources, and the order their description is preferred in: `audible`, `audnex`, `openlibrary`
  * `audible`: the description of Audible's own lookup
  * `audnex`: Audnexus - the chapter lists (`replace_embedded_chapters`, matching by chapters), publisher, language, genres and its description. Left out: no Audnexus requests and no chapter lists
  * `openlibrary`: the description of the matching Open Library book (searched by title and author; only a close match counts), for books whose Audible text is short or missing
  * The description comes from the first source in the list that has one; Audnex and Open Library are only asked when the sources before them had none. When none has one, Audible's is kept. The other fields come from Audible first, the sources fill gaps
  * Example: `["openlibrary", "audible", "audnex"]` prefers Open Library's description; `["audible"]` uses Audible alone
  * A change applies when the general settings are saved. Default (empty): `["audible", "audnex", "openlibrary"]`

## External API Configuration

### Where to Get API Keys

| Service | Registration URL | Notes |
|---|---|---|
| TMDb | https://www.themoviedb.org/settings/api | Free — requires account |
| OMDb | https://www.omdbapi.com/apikey.aspx | Free tier: 1,000 req/day |
| Trakt | https://trakt.tv/oauth/applications/new | **Paid account (Trakt VIP) currently required** for API access — create an application, use `http://localhost:9090/` as redirect URI |
| TVDB | https://thetvdb.com/api-information | Free — requires account only for lists |
| Last.fm | https://www.last.fm/api/account/create | Free — requires account |
| AcoustID | https://acoustid.org/api-key | Free — requires account; used with fpcalc for audio fingerprinting |
| Discogs | https://www.discogs.com/settings/developers | Free — generate a personal access token |
| Spotify | https://developer.spotify.com/dashboard | Requires Spotify Premium — create an application to get client ID/secret |
| Goodreads | https://www.goodreads.com/api/keys | Deprecated — API largely non-functional |
| TheAudioDB | https://www.theaudiodb.com/api_guide.php | Free public key available; paid key unlocks higher-res artwork |
| MusicBrainz | *(no key required)* | Set a descriptive `user_agent` — MusicBrainz identifies apps by User-Agent |
| OpenLibrary | *(no key required)* | Public API, no registration needed |
| Audnex | *(no key required)* | Community audiobook metadata service |
| iTunes | *(no key required)* | Apple public Search API |
| Deezer | *(no key required)* | Public API, no registration needed |

### API Keys

#### Movie / TV

* **omdb_apikey**: Your OMDB API key (get from https://www.omdbapi.com)
* **theporndb_apikey**: API token of [ThePornDB](https://theporndb.net) (free account, *API Tokens* page). Used only by series with `source = "theporndb"` (see [Lists](Lists)); **Test** checks it.
* **themoviedb_apikey**: Your TMDB credential from https://www.themoviedb.org/settings/api: either the **API Read Access Token** (the long `eyJ...` one) or the short **API Key**; both work for metadata, covers and the popular/discover lists. Syncing TMDB lists (`list_sync`, Authorize with TMDB) needs the API Read Access Token.
* **trakt_client_id**: Trakt API client ID
* **trakt_client_secret**: Trakt API client secret
* **trakt_redirect_url**: Redirect URL registered with your Trakt application (e.g., `"http://localhost:9090/"`)

#### Music / Books / Audiobooks

* **goodreads_apikey**: Goodreads API key (note: Goodreads API is deprecated)
* **discogs_token**: Discogs personal access token (higher rate limits than unauthenticated)
* **spotify_client_id**: client ID of an app from https://developer.spotify.com/dashboard, for [Sites](Sites) with `metadata = "spotify"` (catalog search only: titles, artists, albums, covers; the audio comes from `audio_search`)
* **spotify_client_secret**: client secret of that app (pairs with `spotify_client_id`)
* **acoustid_apikey**: AcoustID API key for audio fingerprint lookups (get from https://acoustid.org/api-key)
* **lastfm_apikey**: Last.fm API key for charts and music metadata (get from https://www.last.fm/api/account/create)
* **theaudiodb_api_key**: TheAudioDB API key (leave empty to use the free public key)
* **opensubtitles_api_key**: API key of an OpenSubtitles.com API consumer. With it, imported movies and episodes of media groups with `subtitle_languages` get the missing subtitles (the one timed for the file by its hash first, then not for the hearing impaired, then the most downloaded), saved as `NAME.LANGUAGE.srt`. Without a login 5 downloads a day
* **opensubtitles_user**, **opensubtitles_password**: OpenSubtitles.com account, for more downloads per day (optional)

### API Rate Limiting

Configure rate limits for external APIs:

**Trakt:**
* **trakt_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **trakt_limiter_calls**: Calls allowed per window (default: `1`)

**TVDB:**
* **tvdb_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **tvdb_limiter_calls**: Calls allowed per window (default: `1`)

**TMDB:**
* **tmdb_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **tmdb_limiter_calls**: Calls allowed per window (default: `1`)

**OMDB:**
* **omdb_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **omdb_limiter_calls**: Calls allowed per window (default: `1`)

**TVmaze:**
* **tvmaze_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **tvmaze_limiter_calls**: Calls allowed per window (default: `1`)

**Plex:**
* **plex_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **plex_limiter_calls**: Calls allowed per window (default: `10`)

**Jellyfin:**
* **jellyfin_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **jellyfin_limiter_calls**: Calls allowed per window (default: `10`)

**OpenLibrary:**
* **openlibrary_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **openlibrary_limiter_calls**: Calls allowed per window (default: `5`)

**Goodreads:**
* **goodreads_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **goodreads_limiter_calls**: Calls allowed per window (default: `1`)

**Audible:**
* **audible_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **audible_limiter_calls**: Calls allowed per window (default: `5`)

**Audnex:**
* **audnex_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **audnex_limiter_calls**: Calls allowed per window (default: `10`)

**MusicBrainz:**
* **musicbrainz_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **musicbrainz_limiter_calls**: Calls allowed per window (default: `1`)

**Discogs:**
* **discogs_limiter_seconds**: Rate limit window in seconds (default: `60`)
* **discogs_limiter_calls**: Calls allowed per window (default: `60`)

**AcoustID:**
* **acoustid_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **acoustid_limiter_calls**: Calls allowed per window (default: `3`)

**Last.fm:**
* **lastfm_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **lastfm_limiter_calls**: Calls allowed per window (default: `5`)

**iTunes:**
* **itunes_limiter_seconds**: Rate limit window in seconds (default: `60`)
* **itunes_limiter_calls**: Calls allowed per window (default: `20`)

**TheAudioDB:**
* **theaudiodb_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **theaudiodb_limiter_calls**: Calls allowed per window (default: `2`)

**Deezer:**
* **deezer_limiter_seconds**: Rate limit window in seconds (default: `5`)
* **deezer_limiter_calls**: Calls allowed per window (default: `50`)

### API Request Timeouts

Maximum time in seconds to wait for API responses:

* **omdb_timeout_seconds**: OMDb request timeout (default: `10`)
* **tmdb_timeout_seconds**: TMDb request timeout (default: `10`)
* **tvdb_timeout_seconds**: TVDB request timeout (default: `10`)
* **trakt_timeout_seconds**: Trakt request timeout (default: `10`)
* **tvmaze_timeout_seconds**: TVmaze request timeout (default: `10`)
* **plex_timeout_seconds**: Plex request timeout (default: `30`)
* **jellyfin_timeout_seconds**: Jellyfin request timeout (default: `30`)

### TLS Verification

Disable SSL/TLS certificate verification per API (insecure — only use for trusted local networks or certificate issues):

* **tmdb_disable_tls_verify**: Disable TLS verification for TMDb (default: `false`)
* **trakt_disable_tls_verify**: Disable TLS verification for Trakt (default: `false`)
* **omdb_disable_tls_verify**: Disable TLS verification for OMDb (default: `false`)
* **tvdb_disable_tls_verify**: Disable TLS verification for TVDB (default: `false`)
* **tvmaze_disable_tls_verify**: Disable TLS verification for TVmaze (default: `false`)
* **plex_disable_tls_verify**: Disable TLS verification for Plex — useful for self-signed certs (default: `false`)
* **jellyfin_disable_tls_verify**: Disable TLS verification for Jellyfin — useful for self-signed certs (default: `false`)

## Media Analysis Tools

### FFprobe/FFmpeg

* **ffprobe_path**: Directory containing ffprobe executable (leave empty to use system PATH)
  * Linux: Install via package manager (`apt-get install ffmpeg`)
  * Windows: Download from https://www.gyan.dev/ffmpeg/builds/
  * Executable must be named `ffprobe` or `ffprobe.exe`

### MediaInfo

* **mediainfo_path**: Path to MediaInfo executable (leave empty to use system PATH)
  * Linux: `apt-get install mediainfo` / `dnf install mediainfo`
  * Windows: Download installer from https://mediaarea.net/en/MediaInfo/Download/Windows
  * macOS: `brew install media-info`
  * Executable must be named `mediainfo` or `mediainfo.exe`
* **use_mediainfo**: Use MediaInfo instead of ffprobe (default: `false`)
* **use_media_fallback**: Use MediaInfo as fallback if ffprobe fails (default: `false`)

### Audio Tools

* **metaflac_path**: Path to metaflac executable for reading/writing FLAC audio tags (default: `"metaflac"`)
  * Linux: `apt-get install flac` / `dnf install flac` (metaflac is part of the flac package)
  * Windows: Download from https://xiph.org/flac/download.html
  * macOS: `brew install flac`
* **fpcalc_path**: Path to fpcalc (chromaprint) executable for audio fingerprinting (default: `"fpcalc"`)
  * Required for AcoustID audio identification
  * Linux: `apt-get install libchromaprint-utils` / `dnf install chromaprint`
  * Windows/macOS: Download from https://acoustid.org/chromaprint

### Spoken Language Detection (Whisper)

Some releases have audio tracks without a language tag (common with older AVI rips), so `allowed_languages` can't tell what language they are. With a Whisper speech-recognition service, the organizer can listen to such tracks and identify the language. It's optional and only used by paths with [`detect_audio_language`](Path#audio-language-filtering) enabled.

* **ytdlp_path**: path to yt-dlp for [Sites](Sites) (default: empty = `yt-dlp` from `PATH`); **Find** next to the field looks for it on the server and fills in the path with its version. Keep it current: sites change often
* **whisper_url**: Base URL of the Whisper ASR webservice, e.g. `"http://192.168.1.10:9000"` (default: empty = off)
  * Needs `ffmpeg` (in the Docker image already; otherwise next to ffprobe in `ffprobe_path` or in PATH)

#### Recommended container and model

| | |
|---|---|
| Image | `onerahmet/openai-whisper-asr-webservice:latest` ([project](https://github.com/ahmetoner/whisper-asr-webservice)) |
| Engine | `ASR_ENGINE=faster_whisper` |
| Model | `ASR_MODEL=small` (multilingual, ~460 MB download on first start) |
| Port | `9000` |
| Hardware | CPU is enough: about 1 second per clip |

Docker Compose:

```yaml
services:
  whisper:
    image: onerahmet/openai-whisper-asr-webservice:latest
    container_name: whisper
    environment:
      - ASR_ENGINE=faster_whisper
      - ASR_MODEL=small
    ports:
      - "9000:9000"
    volumes:
      - ./whisper-cache:/root/.cache   # keeps the downloaded model across restarts
    restart: unless-stopped
```

On Unraid, add the same image as a container with the two environment variables, port 9000 and a path such as `/mnt/user/appdata/whisper` mapped to `/root/.cache`.

Notes:
* The image is about 5 GB; the model is downloaded on first start (the service answers once the log shows `Application startup complete`).
* `small` is the recommended trade-off. `base` is faster but less sure on short or noisy clips; `medium` and `large-v3` are more accurate but several times slower on CPU and not needed for telling languages apart.
* With an NVIDIA GPU, the `:latest-gpu` image can be used instead; it isn't needed for this.
* Don't use the `.en` models (e.g. `small.en`): they only know English and can't detect languages.

#### How it works

For every audio track without a language tag (or tagged `und`):

1. `ffmpeg` cuts three 30-second clips at 25 %, 50 % and 70 % of the runtime. Openings and end credits are avoided because they are often music only.
2. Each clip is sent to the service, which returns the language and a confidence.
3. Clips below a confidence of 0.7 are ignored (music or credits typically score below 0.5). At least two of the remaining clips must agree.
4. The track is then treated as tagged with that language (e.g. `ger`). For the `allowed_languages` check, every common name of the language counts (`de`, `ger`, `deu`, `German`, `Deutsch`), so it matches however the list is written.

Tracks that already carry a language tag are never sent to the service. If the service is unreachable, a warning is logged and the file is checked with its tags as before.

In testing on real library files (English and German, tagged and untagged, including a file with a German and an English track), all tracks were identified correctly, with a typical confidence of 0.85-0.99.

The same service also writes **lyrics in time** for the player's karaoke mode when a track has no `.lrc` file, no lyrics tag with times and none on LRCLIB (see [Karaoke](#karaoke)). With `audio_language_source = "whisper"` on a path, Whisper decides the language of every track, not only untagged ones (see [Path](Path#audio-language-filtering)).

### Headless Chrome (chart pages)

* **headless_chrome_url**: Base URL of a headless Chrome with the browserless `/content` API, e.g. `"http://192.168.1.59:9222"` (default: empty = fetch directly)
  * Used by `musiccharts` and `bookbestsellers` lists, `htmlxpath` movie scraper lists and `htmlxpath` series scrapers, for sites that block direct requests (e.g. offiziellecharts.de) - see [Lists](Lists)
  * Container example: `ghcr.io/browserless/chromium`

### AI image editing (photo editor)

* **ai_image_url**, **ai_image_key**, **ai_image_model**: an OpenAI-compatible images API (`POST <url>/images/edits`) for the photo editor's **AI edit** ([Photos](Photos)). OpenAI: `ai_image_url = "https://api.openai.com/v1"`, a key from platform.openai.com (the edits are billed to it) and `ai_image_model = "gpt-image-1"` (or `gpt-image-1-mini`, `dall-e-2`). A compatible self-hosted server keeps the pictures at home; leave the key empty if it has none. [Photos](Photos#ai-editing-with-a-local-server) has a guide for one in Docker (stable-diffusion.cpp with FLUX.2 klein). The picture being edited is sent to that service. On the configuration page they are in the **Photos** group; **Test** asks the service for its models (`GET <url>/models`) with the key, and the setup wizard asks for them too. Empty `ai_image_url` (default): no AI edit

### Archive Extraction

* **unrar_path**: Path to unrar executable (leave empty to use system PATH)
  * Linux: `apt-get install unrar` / `dnf install unrar`
  * Windows: Download from https://www.rarlab.com/download.htm
  * macOS: `brew install rar`
* **7zip_path**: Path to 7-Zip executable (leave empty to use system PATH)
  * Linux: `apt-get install p7zip-full` / `dnf install p7zip p7zip-plugins`
  * Windows: Download from https://www.7-zip.org/download.html
  * macOS: `brew install p7zip`
  * Executable is named `7z` on Linux/macOS, `7z.exe` on Windows
* **unzip_path**: Path to unzip executable (leave empty to use system PATH)
  * Linux: `apt-get install unzip` / `dnf install unzip` (usually pre-installed)
  * Windows: Built into Windows 10+ (`tar.exe` handles ZIP); or use 7-Zip instead
  * macOS: Pre-installed
* **tar_path**: Path to tar executable (leave empty to use system PATH)
  * Linux/macOS: Pre-installed
  * Windows: Built into Windows 10+ (`tar.exe` in `C:\Windows\System32\`)
* **rclone_path**: Path to the rclone executable of the [backup targets](Backup) (leave empty to use system PATH). The Docker image contains rclone, so leave it empty there; set it only for another rclone binary, e.g. one in a mounted folder.
* **rclone_config**: rclone's configuration file with the remotes of the backup targets (create them on the Backup configuration page or with `rclone config`). Empty: `config/rclone.conf` in the app's config folder; if that file doesn't exist but rclone's default (`~/.config/rclone/rclone.conf`) does, that one.

## Library and Player

The Library page plays everything in the browser. Files the browser can play are sent as they are; others are converted on the fly with ffmpeg (next to `ffprobe_path`, or from PATH). See [Web](Web#library) for the page itself.

### Covers and caches

* **cover_cache_dir**: Folder for covers and posters (loaded once from TMDb, TheTVDB, the music and book providers, Plex or Jellyfin). Next to it live the other caches: `emulatorjs`, `scummvm` and `boxedwine` (browser game players), photo thumbnails, converted subtitles, karaoke instrumentals. In Docker the default is `/app/cache/covers`, inside the `/app/cache` volume (map it to a host folder, see [Install](Install); it can grow to several GB). It can be emptied any time; everything is fetched or made again when needed. Default: `./cache/covers`
* **cache_keep_days**: How long the files of a cache folder are kept. On the configuration page each row is a cache folder (selection) and its days; in the file they are `'folder=days'` entries, e.g. `['karaoke=14', 'subs=30']`. The job *Clean up file cache* removes files of these folders made more than that many days ago; they are made again when needed. Folders: `covers`, `subs`, `karaoke`, `photos`, `gamecovers` (ScreenScraper covers in `ss` stay), `sprites`, `gamepacks`. `karaoke`: an instrumental of the separation service takes about as much space as its song, so give it a short retention. It counts from the song's last karaoke play, the old ones are also removed after every new separation, and a removed one isn't separated again by *Precache Media Files* - only when the song is played in karaoke mode again (until then the player takes the vocals out with ffmpeg). The browser players, the Jellyfin web client and running transcodes are never aged out. Not listed or `0`: kept as long as they are used (game packages: removed after 30 days unused). The Cache Manager shows the retention under the folder.

**System → Cache Manager** lists these folders with their size and empties one at a time (the covers looked up on ScreenScraper are kept), and **Remove unused** deletes covers, thumbnails and subtitles nothing uses any more.

### Video qualities

* **player_video_profiles**: Qualities offered when a file can't be played as it is (MKV, AVI, …) or a lower bitrate is wanted, and the heights accounts may upscale to. One entry per quality: `name|height|video kbit/s|audio kbit/s`. The height is a maximum: smaller videos keep their size unless the account allows upscaling. A file is offered the qualities up to its resolution class, the same one the library stores for it: a film cropped from a 16:9 master counts by its width (1920×800 is 1080p, 720×300 480p), other sizes by their height, ultra-wide video above 2.5:1 by its width. Keep the names - accounts store the name of the quality they chose. The **Wizard…** button under the field builds the list: pick per resolution (8K to 360p) the levels Low, Good and Very good (H.264 bitrates with matching audio), optionally the fastest connection to the server (qualities needing more are left out). Existing names are kept for the same height and bitrate, and entries that match no level are listed to keep.
  * Video bitrates for H.264, from good to very good: 4K 16000-45000, 1440p 9000-16000, 1080p 6000-20000, 720p 2000-5000, 480p 1000-2000, 360p 500-1000
  * Audio: 96-128 kbit/s for small qualities, 160-192 for 720p/1080p, 256-320 for 4K
  * The connection needs about video + audio bitrate plus 20 %
  * Default: 15 qualities from `8K 80 Mbps|4320|80000|320` down to `360p|360|700|96`
* **player_audio_bitrates**: Bitrates (kbit/s) offered for music and audiobooks, converted to MP3 (at most 320) and offered up to the file's own bitrate. As Original, files the browser plays (MP3, FLAC, M4A, M4B, OGG, Opus, WAV) are sent as they are; lossless files it can't play (ALAC, APE, WavPack, AIFF, DSD) are converted to FLAC (DSD at 88.2 kHz), others to MP3 at 192 kbit/s. The **Wizard…** button offers the bitrates with presets (Music, Audiobooks, Music and audiobooks, Mobile data). Default: `[320, 192, 128, 64]`

### Limits

* **player_max_transcodes**: Simultaneous conversions; further requests are refused until one ends (direct playback doesn't count). Default: `2`
* **player_max_bandwidth**: Total Mbit/s all player streams may use together, across all users (direct files, converted streams, HLS segments, the connection test). The player's connection test then measures what is left, so the quality list offers what plays without stalls. `0` = unlimited. Example: `40` for a 50 Mbit/s upload
* **player_speedtest_minutes**: Minutes a browser keeps the measured connection speed (cookie) before the player measures again - laptops and phones change networks. Default: `30`

### Encoding

* **player_hwaccel**: Lets the GPU encode: `vaapi` (Intel and AMD), `qsv` (Intel Quick Sync), `nvenc` (NVIDIA) or `auto`: at the first conversion `nvenc`, `qsv` and `vaapi` are each tried with a tenth of a second of test video, the first that works is used and named in the log (until the test is done the CPU converts). The GPU only encodes; decoding, tone mapping, subtitles and scaling stay on the CPU, so every source works. In Docker pass the GPU in: `--device /dev/dri` for `vaapi` and `qsv`, the NVIDIA container runtime (`--runtime=nvidia`, on Unraid the Nvidia Driver plugin) for `nvenc`. If the GPU encoder fails, the player falls back to the CPU and tries the GPU again after 10 minutes. **Config Check** test-encodes with the chosen encoder (with `auto`: all of them) and reports what works. Default: `none`
* **player_hwaccel_device**: Render device for `player_hwaccel` `vaapi` and `qsv` (`nvenc` doesn't use it); with several GPUs `renderD129` is usually the second. Default: `/dev/dri/renderD128`
* **player_x264_preset**: Speed/quality of the CPU encoder: `ultrafast`, `superfast`, `veryfast`, `faster`, `fast`, `medium`, `slow`. Slower presets give a better picture at the same bitrate but need more CPU - if a quality no longer converts in real time, it stalls. Not used with `player_hwaccel`. Default: `veryfast`
* **player_crf**: Constant quality (x264 CRF, 0-51, lower is better, 23 is x264's default); the quality's bitrate becomes an upper limit, so simple scenes need less data. `0` converts at the quality's fixed bitrate. Not used with `player_hwaccel`. Default: `0`
* **player_threads**: Maximum threads per conversion; fewer leave CPU for other work but may not convert fast enough. `0` = automatic. Default: `0`
* **player_throttle_seconds**: Converts this many seconds at full speed, then at 1.5 times the speed the video plays, so the lead grows back after a jump forward; the player reads at most 120 s ahead, which pauses the conversion in between - less CPU while watching, but seeking past the converted part restarts it. `0` = full speed. Needs ffmpeg 6.1 or newer. Default: `0`
* **player_transcode_dir**: Folder for the temporary HLS segments (iPhone, iPad, Safari, Jellyfin apps); they go into its subfolder `gmd-hls`, emptied on every start. Use a local disk, not a network share or RAM disk. Empty: a folder `hls` next to `cover_cache_dir`
* **player_disable_video_transcode**: Never convert video - files the browser can't play are only repackaged (video copied, audio converted). Saves CPU; videos in codecs the browser doesn't know won't play, and qualities and upscaling aren't offered. Default: `false`

### Picture and sound

* **player_tonemap**: Converted HDR video (HDR10, HLG) is tone mapped to SDR (BT.709), so it isn't dark and pale on normal screens. Needs an ffmpeg with zscale (libzimg); costs CPU. Default: `false`
* **player_tonemap_algorithm**: `hable` keeps detail in highlights and shadows, `mobius` keeps colours closer to the source, `reinhard` is simple and bright, `clip` cuts everything above SDR. Default: `hable`
* **player_deinterlace**: Interlaced video (TV recordings, DVDs) is deinterlaced when converted: `yadif`, `bwdif` (a little sharper, a little more CPU) or `off`. Default: `yadif`
* **player_deinterlace_double**: Every field becomes a frame (50 instead of 25 fps): motion as smooth as on a TV, at twice the encoder work. Default: `false`
* **player_downmix_boost**: Volume factor for surround (5.1, 7.1) mixed down to stereo, which is often quiet: `2` is twice as loud, `1` unchanged. Default: `1`
* **player_upscale_sharpen**: Upscaled video (My Account → Playback) is always scaled with Lanczos; this adds a light unsharp mask against the softness. Costs a little CPU. Default: `false`

Accounts choose their start quality (home network and internet), automatic quality, upscaling, preferred audio and subtitle languages and the look of subtitles (colour, size, position, burned in) on **My Account → Playback**.

### Casting

* **cast_url**: Scheme, host and port of the web server as a Chromecast or Apple TV reaches it. The player's Cast and AirPlay buttons hand the device URLs under this address (signed for one file, valid 12 hours). Empty: the address the web interface is opened with. Casting needs the web interface opened over HTTPS, and the device needs a certificate it trusts and a name it can resolve. Example: `"https://media.example.org"`. See [Apps](Apps#chromecast-and-airplay).

### Karaoke

For music the player has a karaoke mode (microphone button): the song without the singing, with the lyrics line by line in time.

* **Vocals**: ffmpeg removes what is in the middle of the stereo mix at once - works for most studio recordings but leaves reverb and backing vocals (mono recordings can't be done this way).
* **karaoke_separation_url**: With an AI separation service, the first karaoke play of a track also sends the song there; its instrumental is kept in the cache and used from then on (the player switches to it when ready). Any service works that takes `POST <url>` with the song as multipart field `file` and answers with the instrumental audio (WAV, FLAC or MP3). Example: `"http://192.168.1.10:9013/"`
* **Lyrics**, the first that has them: an `.lrc` file next to the track, a lyrics tag with LRC times, LRCLIB's synced lyrics, Whisper (`whisper_url`) listening to the song; else the plain lyrics without times.

#### Separation container (Demucs)

The Compose file below builds a small service around [Demucs](https://github.com/facebookresearch/demucs) (htdemucs model) - Dockerfile and server are inside it, so it also works as an Unraid Compose Manager stack. The first build downloads about 2 GB. It runs on the CPU: a song takes about its length up to a few times that and 2-3 GB RAM, one song at a time. `http://<server-ip>:9013/health` answers `ok` when it runs.

```yaml
# Karaoke separation service for go_media_downloader (karaoke_separation_url).
#
# Self-contained: the Dockerfile and the server are in this file, so it
# works as an Unraid Compose Manager stack (which keeps only this file) or
# anywhere with: docker compose up -d --build
# The first build downloads about 2 GB (PyTorch and the Demucs model).
# Then set karaoke_separation_url = 'http://<server-ip>:9013/' in the
# [general] config; http://<server-ip>:9013/health answers "ok".
services:
  karaoke-separator:
    build:
      context: .
      dockerfile_inline: |
        # syntax=docker/dockerfile:1
        FROM python:3.11-slim

        RUN apt-get update && apt-get install -y --no-install-recommends ffmpeg && rm -rf /var/lib/apt/lists/*

        # Demucs 4.0.1 needs torchaudio < 2.1, hence torch 2.0.1 / Python 3.11.
        RUN pip install --no-cache-dir torch==2.0.1 torchaudio==2.0.2 --index-url https://download.pytorch.org/whl/cpu \
         && pip install --no-cache-dir demucs==4.0.1 "numpy<2" soundfile fastapi==0.115.6 "uvicorn[standard]==0.34.0" python-multipart==0.0.20

        # The model is part of the image: the first song doesn't wait for a download.
        RUN python -c "from demucs.pretrained import get_model; get_model('htdemucs')"

        WORKDIR /app
        COPY <<'EOF' /app/server.py
        """Karaoke separation service for go_media_downloader.

        POST / (or /separate) with the song as multipart field "file" answers the
        instrumental (vocals removed by Demucs) as FLAC. One song is separated at
        a time; further requests wait. GET /health answers "ok".
        """
        import asyncio
        import os
        import shutil
        import subprocess
        import tempfile

        from fastapi import FastAPI, File, HTTPException, UploadFile
        from fastapi.responses import FileResponse, PlainTextResponse
        from starlette.background import BackgroundTask

        MODEL = os.environ.get("DEMUCS_MODEL", "htdemucs")
        JOBS = os.environ.get("DEMUCS_JOBS", "0")  # 0: demucs' default
        app = FastAPI(title="karaoke-separator")
        lock = asyncio.Lock()


        def separate(src: str, out: str) -> str:
            cmd = ["python", "-m", "demucs", "--two-stems=vocals", "-n", MODEL, "--flac", "-o", out]
            if JOBS != "0":
                cmd += ["-j", JOBS]
            run = subprocess.run(cmd + [src], capture_output=True, text=True)
            if run.returncode != 0:
                raise RuntimeError(run.stderr[-500:] or "demucs failed")
            name = os.path.splitext(os.path.basename(src))[0]
            result = os.path.join(out, MODEL, name, "no_vocals.flac")
            if not os.path.exists(result):
                raise RuntimeError("demucs wrote no instrumental")
            return result


        @app.get("/health", response_class=PlainTextResponse)
        def health():
            return "ok"


        @app.post("/")
        @app.post("/separate")
        async def instrumental(file: UploadFile = File(...)):
            work = tempfile.mkdtemp(prefix="karaoke-")
            ext = os.path.splitext(file.filename or "")[1].lower() or ".audio"
            src = os.path.join(work, "song" + ext)
            with open(src, "wb") as f:
                shutil.copyfileobj(file.file, f)
            try:
                async with lock:
                    result = await asyncio.to_thread(separate, src, os.path.join(work, "out"))
            except Exception as e:  # noqa: BLE001 - the caller gets the reason
                shutil.rmtree(work, ignore_errors=True)
                raise HTTPException(status_code=500, detail=str(e))
            return FileResponse(result, media_type="audio/flac", filename="instrumental.flac",
                                background=BackgroundTask(shutil.rmtree, work, ignore_errors=True))
        EOF

        EXPOSE 8000
        CMD ["uvicorn", "server:app", "--host", "0.0.0.0", "--port", "8000"]
    image: karaoke-separator
    # Built here, never pulled (there is no such image on Docker Hub).
    pull_policy: build
    container_name: karaoke-separator
    restart: unless-stopped
    ports:
      - "9013:8000"
    environment:
      # htdemucs is baked into the image; another model (e.g. htdemucs_ft:
      # better, about 4x slower) is downloaded on first use.
      DEMUCS_MODEL: htdemucs
      # CPU threads for one song; 0 = Demucs' default.
      DEMUCS_JOBS: "0"
    # One song at a time needs 2-3 GB.
    mem_limit: 4g
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=5)"]
      interval: 1m
      timeout: 10s
      start_period: 30s
      retries: 3
```

Build and start it with `docker compose up -d --build`, then set `karaoke_separation_url = "http://<server-ip>:9013/"`.

## Apps and Devices

`serve_webdav`, `serve_jellyfin`, `serve_subsonic`, `serve_opds`, `serve_dlna`, `dlna_user`, `dlna_url` and `server_name` switch on access from apps and devices - see **[Apps](Apps)**.

## Watched State

* **suggestions_enabled**: Suggest movies and series to add that fit what the database has (Library Tasks → [Suggestions](Web#suggestions), job *Find Suggestions* daily). Default: `false`. The Library's *Suggested for you* row for the accounts doesn't need it: each account switches that on itself.
* **watched_across_groups**: Marking a movie or episode watched or unwatched (or playing it to the end) does the same for that title in the other media groups that have it (e.g. `movie_EN` and `movie_DE`), for the account that watched it. Only the watched state is shared, not the position. This is every account's default; each can change it on My Account. Default: `false`
* **watched_sync_user**: Account (`admin` for the built-in login) whose watched state is synced every 6 hours with Plex, Jellyfin and/or Trakt. Watched on one side is marked watched on the other; unwatching isn't passed on. Where a server stopped in a film is taken over when the account has no history of it. Movies match by IMDb/TMDb ID, episodes by the series' TVDB/IMDb ID and season/episode. A title in several media groups gets the server's watched state in each of them when the account shares watched state (`watched_across_groups` or its own choice on My Account), otherwise in one. Empty: no sync
* **watched_sync_plex**: Sync with the Plex server of `plex_server_url`, as the account `plex_token` belongs to. Default: `false`
* **watched_sync_jellyfin_user**: User on the Jellyfin server of `jellyfin_server_url` to sync with (`jellyfin_token` must be an API key). Empty: no Jellyfin sync
* **watched_sync_emby_user**: User on the Emby server of `emby_server_url` to sync with (`emby_token` must be an API key). Empty: no Emby sync
* **watched_sync_plex_direction** / **watched_sync_jellyfin_direction** / **watched_sync_emby_direction**: `both` (watched on one side becomes watched on the other), `import` (only from the server to here, including where it stopped in a film) or `export` (only from here to the server). Default: `both`
* **watched_sync_trakt_direction**: Sync with the Trakt account authorized under Configuration: `both`, `import` (Trakt's history becomes watched here), `export` (what is watched here is added to Trakt's history, also titles Trakt doesn't list yet) or `off`. Trakt keeps no position in a film. Default: `off`

## User Notifications

* **user_mail_notification**: Name of a `[[notification]]` entry of type `sendmail`, `mailgun` or `sendgrid`. Accounts with an e-mail address (My Account) also get their messages by mail: a request approved or declined, a requested title downloaded, a reported file handled, an answer of the admin. Admins get their messages (account requests, requests, reports, messages, uploads, storage alerts, connection problems) by mail the same way when they chose mail for them. The entry's sender is used. The mails are HTML with a text part, framed with the brand's icon, name and subtitle; their texts are templates, changed on Configuration → [Mail Templates](Web#mail-templates). Empty: messages only in the web interface (bell icon)
* **user_push_notification**: Name of a `[[notification]]` entry of type `ntfy`, `pushover` or `telegram`. Accounts enter their own recipient (ntfy topic, Pushover user key or Telegram chat ID) on My Account and choose per event what is pushed; the entry's server, app token or bot is used. Empty: no push messages
* **admin_contact_notifications**: Names of `[[notification]]` entries that pass on the messages accounts send the admins from My Account (reason and text): the default of every admin who hasn't chosen destinations on My Account → Messages. Every message is also kept in the **Inbox** (tab Messages). Example: `["pushover-admin"]`
* **upload_dir**: Folder accounts with the upload feature put files of any kind in (My Account → Upload), each into `<upload_dir>/<account>/`. Nothing goes into the library by itself: the admin screens them in the **Inbox** (tab Uploads: download or delete; every file still there counts as open, also on the bell) and moves what he keeps into the media folders. In Docker map it to a volume; not one of the media folders. Default: empty (no uploads besides pictures)
* **admin_upload_notifications**: Names of `[[notification]]` entries that tell the admins when an account uploaded files (once it paused for two minutes): the default of every admin who hasn't chosen destinations on My Account → Messages. Example: `["pushover-admin"]`

## Photos and Games

* Photos: `photo_diary_gap_days`, `photo_place_lookup`, `photo_map_tiles`, `photo_ai_url` - see **[Photos](Photos)** (with the Immich machine-learning container); `ai_image_url`, `ai_image_key`, `ai_image_model` (the editor's AI edit, see above)
* Games: `igdb_client_id`, `igdb_client_secret`, `screenscraper_devid`, `screenscraper_devpassword`, `screenscraper_user`, `screenscraper_password`, `game_cover_lookups_per_day`, `thegamesdb_apikey` - see **[Games](Games)**
* Comics: `comic_vine_apikey` - Comic Vine API key for comic series (manga come from AniList without a key) - see **[Comics](Comics)**

## Branding

The look of the pages (Configuration → General → Branding):

* **brand_name**: Name of the site in the sidebar (first line), page titles, on the sign-in page, in the footer and as the name of the installed web app. The apps and TVs show `server_name` instead. Default: `Go Media`
* **brand_subtitle**: Small second line under the name in the sidebar; the full name is the name and this subtitle. With the default name it is `Downloader`, with an own name empty unless set.
* **brand_icon**: Own icon: a picture file on the server (in Docker inside the container, e.g. `/config/logo.png`; square, at least 192x192 pixels; PNG, SVG, WebP or JPEG) or an http(s) URL. Used in the sidebar, on the sign-in page, as browser tab icon and for the installed web app.
* **brand_css**: CSS added to every page after the program's styles. The pages use Bootstrap 5 (AdminKit). Example:

```toml
brand_name = "Family Cinema"
brand_icon = "/config/logo.png"
brand_css = '''
:root { --bs-primary: #8e44ad; --bs-primary-rgb: 142,68,173; }
.btn-primary { --bs-btn-bg: #8e44ad; --bs-btn-border-color: #8e44ad; --bs-btn-hover-bg: #6c3483; }
.sidebar, .sidebar-content, .sidebar-link, a.sidebar-link { background: #2c1a3a; }
'''
```

* **help_wiki_url**: Where the help comes from: the **Documentation** tab of the Help page, the wiki pages under `/help/wiki/<page>` and the **?** in the top bar, which opens the part of the wiki about the page you are on in a side panel. Empty (default): this wiki on GitHub; pages are kept a day in the cache folder `wiki` next to the cover cache (when GitHub can't be reached the kept copy is used however old), the pictures load from GitHub in the browser. An http(s) address: a copy of the wiki elsewhere (the page name and `.md` are appended). A folder on the server: the wiki's `.md` files there (in Docker inside the container, e.g. `/config/wiki` with a `git clone` of the wiki), for an install without internet. `off`: no wiki help. Admins see every wiki page; other accounts only [User Guide](User-Guide). Example: `help_wiki_url = "/config/wiki"`

## IMDB Indexer Configuration

Configure the local IMDB database import.

### Parameters

* **indexed_types**: Types to import into IMDB cache
  * Options: `movie`, `tvMovie`, `short`, `tvSeries`, `tvEpisode`, `video`, `videoGame`, `tvSpecial`, `tvMiniSeries`
  * Warning: `tvEpisode` creates a large cache file
* **indexed_languages**: Country codes for alternate titles to import (e.g., `["DE", "US", "GB", '\N']`). IMDb writes the United Kingdom as `GB`; `UK` is read as `GB`. `\N` keeps the original titles.
  * Use `'\N'` for entries with no language code
* **index_full**: Import full dataset including votes/ratings (default: `true`)
  * `true`: Complete import with all metadata
  * `false`: Minimal import, many columns empty
* **imdbid_size**: Expected database entry count for optimization (default: `6000000`)
* **loop_size**: Number of entries to cache in RAM during import (default: `1000000`)
* **use_memory**: Store database entirely in RAM for faster processing (default: `false`)
* **use_cache**: Enable SQL query result caching (default: `false`)

### Example

```toml
[imdbindexer]
indexed_types = ["movie", "tvMovie", "tvSeries"]
indexed_languages = ["DE", "US", "GB", '\N']
index_full = true
imdbid_size = 6000000
loop_size = 1000000
use_memory = false
use_cache = true
```

## Complete Example

```toml
[general]
# Web Interface
webport = "9090"
webapikey = "your_secure_api_key_here"
web_portal_enabled = true
password_min_length = 10
password_char_classes = 3
require_two_factor = ""

# HTTP
user_agent = "go-media-downloader/2.0"

# Logging
log_level = "info"
db_log_level = "warning"
log_file_size = 20
log_file_count = 10
log_compress = true
log_to_file_only = false
log_colorize = true
time_format = "RFC3339"
time_zone = "local"

# Workers
worker_metadata = 4
worker_files = 2
worker_parse = 2
worker_search = 2
worker_rss = 2
worker_indexer = 1

# Performance & Caching
cache_duration = 12
cache_auto_extend = false
use_indexed_cache = true
use_media_cache = true
use_file_cache = true
use_history_cache = true
searcher_size = 5000
move_buffer_size_kb = 1024
use_file_buffer_copy = false

# Scheduler
scheduler_disabled = false
use_cron_instead_of_interval = false

# Database
database_type = "sqlite"
# database_type = "mysql"
# database_dsn = "gmd:secret@tcp(192.168.1.10:3306)/gmd"
# imdb_database_dsn = "gmd:secret@tcp(192.168.1.10:3306)/gmd_imdb"
max_database_backups = 5
database_backup_stop_tasks = false

# File Operations
enable_file_watcher = true
disable_parser_string_match = false

# Indexer
failed_indexer_block_time = 5

# Movie Metadata Sources
movie_meta_source_imdb = true
movie_meta_source_tmdb = true
movie_meta_source_omdb = false
movie_meta_source_trakt = true

# Movie Alternate Titles
movie_alternate_title_meta_source_imdb = true
movie_alternate_title_meta_source_tmdb = true
movie_alternate_title_meta_source_trakt = true

# Series Metadata
serie_meta_source_tmdb = true
serie_meta_source_trakt = true
serie_alternate_title_meta_source_imdb = true
serie_alternate_title_meta_source_trakt = true

# Source Priority
movie_meta_source_priority = ["imdb", "tmdb", "trakt"]
movie_parse_meta_source_priority = ["imdb", "tmdb"]
movie_rss_meta_source_priority = ["imdb"]
music_meta_source_priority = ["musicbrainz", "acoustid", "lastfm", "discogs", "deezer"]

# Movie / TV API Keys
omdb_apikey = "your_omdb_key"
themoviedb_apikey = "your_tmdb_key"
trakt_client_id = "your_trakt_client_id"
trakt_client_secret = "your_trakt_client_secret"
trakt_redirect_url = "http://localhost:9090/"

# Music / Book / Audiobook API Keys
goodreads_apikey = ""
discogs_token = "your_discogs_token"
spotify_client_id = "your_spotify_client_id"
spotify_client_secret = "your_spotify_client_secret"
acoustid_apikey = "your_acoustid_key"
lastfm_apikey = "your_lastfm_key"
theaudiodb_api_key = ""

# API Rate Limiting
trakt_limiter_seconds = 1
trakt_limiter_calls = 20
tvdb_limiter_seconds = 1
tvdb_limiter_calls = 10
tmdb_limiter_seconds = 1
tmdb_limiter_calls = 20
omdb_limiter_seconds = 1
omdb_limiter_calls = 10
tvmaze_limiter_seconds = 1
tvmaze_limiter_calls = 10
plex_limiter_seconds = 1
plex_limiter_calls = 10
jellyfin_limiter_seconds = 1
jellyfin_limiter_calls = 10
musicbrainz_limiter_seconds = 1
musicbrainz_limiter_calls = 1
discogs_limiter_seconds = 60
discogs_limiter_calls = 60
acoustid_limiter_seconds = 1
acoustid_limiter_calls = 3
lastfm_limiter_seconds = 1
lastfm_limiter_calls = 5
itunes_limiter_seconds = 60
itunes_limiter_calls = 20
theaudiodb_limiter_seconds = 1
theaudiodb_limiter_calls = 2
deezer_limiter_seconds = 5
deezer_limiter_calls = 50

# API Request Timeouts (seconds)
omdb_timeout_seconds = 10
tmdb_timeout_seconds = 10
tvdb_timeout_seconds = 10
trakt_timeout_seconds = 10
tvmaze_timeout_seconds = 10
plex_timeout_seconds = 30
jellyfin_timeout_seconds = 30

# TLS Verification (false = secure, only set true for trusted local networks)
tmdb_disable_tls_verify = false
trakt_disable_tls_verify = false
omdb_disable_tls_verify = false
tvdb_disable_tls_verify = false
tvmaze_disable_tls_verify = false
plex_disable_tls_verify = false
jellyfin_disable_tls_verify = false

# Media Tools
ffprobe_path = ""
mediainfo_path = ""
use_mediainfo = false
use_media_fallback = true
metaflac_path = "metaflac"
fpcalc_path = "fpcalc"

# Archive Tools
unrar_path = ""
7zip_path = ""
unzip_path = ""
tar_path = ""
rclone_path = ""
rclone_config = ""

[imdbindexer]
indexed_types = ["movie", "tvMovie", "tvSeries"]
indexed_languages = ["DE", "US", "UK", '\N']
index_full = true
imdbid_size = 6000000
loop_size = 1000000
use_memory = false
use_cache = true
```

## Tips

1. **Start with Defaults**: Most default values work well, adjust based on your system
2. **Worker Tuning**: Increase workers on powerful systems, decrease on limited hardware
3. **Caching**: Enable caching options for better performance at cost of RAM usage
4. **IMDB Database**: Use full import for best metadata quality, limited import for less disk space
5. **API Keys**: Free tiers available for TMDB and OMDB, Trakt requires OAuth setup
6. **Rate Limiting**: Respect API limits to avoid being blocked — MusicBrainz enforces 1 req/sec strictly
7. **File Watcher**: Useful for development, may use extra RAM in production
8. **Metadata Priority**: Put fastest sources first for RSS scanning to minimize delay
9. **TLS Verification**: Only disable certificate verification on trusted local networks (e.g., local Plex/Jellyfin with self-signed certs)
10. **Audio Fingerprinting**: `fpcalc_path` and `acoustid_apikey` are both required for AcoustID music identification
