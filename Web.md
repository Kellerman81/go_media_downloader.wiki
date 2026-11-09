# Web Interface

The web interface is the main way to set up and run go_media_downloader: a setup wizard, configuration forms with connection tests, pages to add and find media, monitoring, testing tools and a database browser.

## Accessing the Web Interface

1. Set the port and API key in `config.toml` (or later in the web interface):
   ```toml
   [general]
   webport = "9090"
   webapikey = "your_secure_api_key"
   ```
2. Start the application and open `http://<server>:9090/api/admin`
3. Log in:
   * Username: `admin`
   * Password: the `webapikey` (or `admin` while no key is set - set one!)

**Login and sessions:**
* Sessions last 24 hours. **Remember me** on the login form keeps you logged in for 30 days (deleting `config/remember.key` signs out every remembered browser).
* After 5 failed logins from one IP address, further attempts are blocked for 30 seconds, doubling up to 15 minutes.
* All changing requests are protected by a CSRF token.
* The REST API (`/api/...` outside `/api/admin`) uses `?apikey=<webapikey>` instead of the login, and is disabled while no key is set.

## Navigation Structure

The sidebar groups the pages into:

### Configuration
* **Setup Wizard**
* General, IMDB, Media, Downloader, Lists, Indexers, Paths, Notifications, Regex, Quality, Scheduler
* **Series Config** - edit the series TOML files

### Database
* Browse and edit every table (dropdown of all tables)

### Management
* **Queue**, **Scheduler**, **Stats**, **Statistics Dashboard**
* **Wanted**, **Calendar**
* **Add Movies / Series / Books / Audiobooks / Music**
* **Job Management**, **Debug Statistics**, **Database Maintenance**
* **Search & Download**, **Notification Test**, **Log Viewer**
* **Feed Parser**, **Folder Organizer**
* **Test Parsing**, **Test Metadata**, **Trakt Authenticate**, **Test Naming**

### Match Tester (BETA)
* **Album**, **Movie**, **Series**, **Book** match testers

### Tools
* **Media Cleanup**, **Missing Episodes**, **Log Analysis**
* **Storage Health**, **Service Health**, **API Testing**
* **Quality Reorder**, **Regex Tester**, **Naming Generator**, **Cron Generator**

## Dashboard

**Location:** `/api/admin`

* **Getting started** checklist: download client, indexer, paths, add media, and optionally lists and notifications. It shrinks to a one-line "Setup complete" banner once the required steps are done.
* **Library cards**: movies (total, missing, with files), episodes, and albums, books and audiobooks when those media types are configured; the queue with running jobs. The cards refresh automatically.
* **Recent downloads** with their download state (progress while downloading, the client's message as tooltip) and **Coming up** (next scheduled jobs).
* **Where to find what**: links to the most used pages.

## Setup Wizard

**Location:** `/api/admin/wizard`

Guides through a first configuration in seven optional steps:

1. **Media groups** - Movies, Series, Music, Audiobooks, Books
2. **Storage paths** - library path and optional import path per group, with a path check
3. **Indexer** - Newznab/Torznab, with connection test
4. **Download client** - with connection test (`drone` saves files without a client)
5. **Lists**
6. **Finalize groups** - attaches the lists and creates a quality profile and regex filter per group
7. **Finish**

While the configuration still contains only the initial placeholders, `/api/admin` opens the wizard once per session. **Skip wizard** hides it.

## Finding and Adding Media

### Add Media

**Location:** `/api/admin/metadata-search/{movies,series,books,audiobooks,music}`

* **Movies / Series**: search by title, choose list and quality profile, add. A **Manual Entry** form adds items by ID.
* **Books / Audiobooks**: tabs *Single*, *Full Author*, *Selected* and *Manual Entry*. Searches OpenLibrary (and Goodreads when configured).
* **Music**: tabs *Single Album*, *Full Artist* (with release type/format filters), *Selected Albums* and *Series/Compilation*, using the configured music providers.

The list dropdowns show the lists of the configured media groups. Adding an item raises the `added_to_list` (and for new titles `added_to_db`) [notification events](Notification#notification-events).

### Wanted

**Location:** `/api/admin/wanted`

Everything that is still missing - one tab per type (Movies, Episodes, Albums, Books, Audiobooks) with a count badge. Each tab has a text search, a **media group** filter and a **list** filter, and is paginated. **Search** on a row starts a search for that item. Lists that are disabled or not used by any media group are marked. Upgrade candidates are shown in Statistics → Library Quality.

### Calendar

**Location:** `/api/admin/calendar`

Month and day view of releases of movies, series episodes, albums and audiobooks. **Export to Calendar (iCal)** downloads `media_calendar.ics` with the events from 30 days back to 180 days ahead. The export needs the login session, so calendar apps cannot subscribe to the URL directly - download the file from the browser.

### Search & Download

**Location:** `/api/admin/searchdownload`

Search the indexers yourself: choose the search type (movies, series, music, books, audiobooks - as RSS or search, plus episode search), the media group, a result limit and whether to search by title, pick the item (and season/episode), see the releases with their quality decision and download one directly.

### Missing Episodes

**Location:** `/api/admin/missing-episodes`

Finds gaps in series by season, series status, specials and age window; can start downloads for the found episodes.

## Configuration Pages

**Location:** `/api/admin/config/<type>`

Forms for every configuration section (General, IMDB, Media, Downloader, Lists, Indexers, Paths, Notifications, Regex, Quality, Scheduler). Each field shows the description from the configuration; saving writes `config.toml`; download clients and indexers are reloaded right away.

**Templates:** the Downloader, Indexers, Notifications and Lists pages have a **Template** dropdown that pre-fills type, URL and default port for a service (all download clients, Newznab/Torznab/Jackett/Prowlarr/NZBHydra2 and others, about 20 notification services, Trakt/Plex/Jellyfin/Rotten Tomatoes/Letterboxd/IMDB lists). Fields you still have to fill in (host, API key, credentials) are highlighted.

**Connection tests** (nothing is saved, 10 seconds timeout):
* **Downloader** - connects and logs in to the client
* **Indexers** - fetches the Newznab/Torznab capabilities with URL, API key and custom fields
* **Notifications** - checks the service; webhooks get a test message; CSV checks that the folder is writable
* **Lists** - fetches Trakt lists, checks Plex/Jellyfin watchlist access, the IMDB CSV file, Rotten Tomatoes/Letterboxd URLs
* **Paths** - shows whether the folder exists and is readable/writable

**Series Config** (`/api/admin/seriesconfig`): pick a series TOML file from the config folder and add, edit or delete its entries, with a helper for scraper settings.

## Monitoring

### Queue
**Location:** `/api/admin/grid/queue` - running and waiting jobs (queue, job, added, started) with **Cancel**.

### Scheduler
**Location:** `/api/admin/grid/scheduler` - all scheduled jobs with status (running, stopped, idle), last and next run; **Add to queue** runs one now, **Stop**/**Start** pauses it.

### Statistics Dashboard

**Location:** `/api/admin/statistics`

* **Library breakdown** - summary cards and details per configured media type, storage and system
* **Activity & library health**
  * **Download Activity** - downloads per time frame (last hour/day/week/month/year) as chart, per media type and indexer, repeat downloads and the most re-downloaded items (a hint for releases that never import)
  * **Wanted Backlog** - missing items by age and per list, time until the first download
  * **Library Quality** - upgrade candidates
* **System & providers** - job runtimes, workers, HTTP requests, metadata providers, notifications, downloaders

### Download States

Every release sent to a download client is tracked (added → downloading → completed → processed, or failed / removed / rejected; see [Download state tracking](Downloader#download-state-tracking)). The states are shown in the history tables of the database browser (`movie_histories`, `serie_episode_histories`, `album_histories`, `book_histories`, `audiobook_histories` - columns `download_state`, `download_progress`, `download_message`, `download_client`, with a filter on the state) and on the dashboard's recent downloads.

### Debug Statistics
**Location:** `/api/admin/debugstats` - runtime, memory, garbage collector, worker and queue statistics; **Force Garbage Collection**.

### Log Viewer
**Location:** `/api/admin/logviewer` - the last lines of `logs/downloader.log`, filtered by level, with auto-refresh every 5 seconds.

### Log Analysis
**Location:** `/api/admin/log-analysis` - analyses the log over a time range (1 hour to 30 days): error patterns, performance, access patterns, system health and stack traces.

### Storage Health / Service Health
* **Storage Health** (`/api/admin/storage-health`) - free space, permissions and I/O speed of the media paths with configurable thresholds and a continuous monitor
* **Service Health** (`/api/admin/service-health`) - checks IMDB, Trakt, indexers, notifications and the metadata APIs (OMDB, TVDB, TMDB, book, audiobook and music providers)

## Tools & Features

### 1. Cron Generator

**Location:** `/api/admin/crongen`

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

**API Endpoint:**
* `POST /api/admin/crongen/validate` - Validate cron expression

### 2. Naming Generator

**Location:** `/api/admin/naming-generator`

Advanced template generator for file naming and notifications.

**Data Types:**

**Parser Type** - For media file naming templates:
* Used in media group `naming` configuration
* Generates file and folder names

**Notification Type** - For notification messages:
* Used in media group notification configuration
* Generates notification content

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

### 3. Quality Reorder

**Location:** `/api/admin/quality-reorder`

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
* `GET /api/admin/quality-reorder` - Get current quality rules
* `POST /api/admin/quality-reorder` - Update quality rules
* `POST /api/admin/quality-reorder/add-rule` - Add new rule
* `POST /api/admin/quality-reorder/reset-rules` - Reset defaults
* `GET /api/admin/quality-profile-rules` - Get profile rules

### 4. Test Parsing

**Location:** `/api/admin/testparse`

Test file name parsing against configured regex patterns.

**Purpose:** Validate that release names are correctly parsed to extract quality information.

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

**Location:** `/api/admin/namingtest`

Test naming templates with sample data before deploying to production.

**Purpose:** Preview how naming templates will format actual files.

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

**Location:** `/api/admin/moviemetadata`

Look up one title at a provider and see the returned fields - to check API keys and what a provider knows about a title.

* Choose the **media type** (movie, series, episode, book, audiobook, music) and the **provider**:
  * Movies/series/episodes: TMDB, OMDb, Trakt, TVDB, TVmaze and **IMDb (local database)**
  * Books and audiobooks: OpenLibrary, Goodreads, Audnex, Audible
  * Music: MusicBrainz, Discogs, Deezer, iTunes, Last.fm, TheAudioDB
* Enter the ID the provider expects (the label says which) - **Use test value** fills in a known example
* The IMDb provider reads the local IMDb database (`init_imdb`). Episodes need `tvEpisode` in `[imdbindexer] indexed_types`.
* The **app lookup** runs the application's own metadata update for an item and can optionally write the result to the database (**Update DB**)

### 7. Trakt Authentication

**Location:** `/api/admin/traktauth`

Connects the application to your Trakt account (needed for private lists and removing entries from lists):

1. **Get authorization URL** and open it, approve access on Trakt
2. Paste the code and **store** it - the token is saved in `config/trakt_token.json`
3. Token status, **Refresh token**, **Revoke token** and **Test API** are on the same page

API: `GET /api/trakt/authorize`, `GET /api/trakt/token/:code`, `GET /api/trakt/user/:user/:list`

### 8. Match Tester (BETA)

**Location:** `/api/admin/matchtester?kind=album|movie|serie|book`

Runs the import matcher **read-only** over the folders of an import path (`data_import`) or a `move_unprocessed` reason folder. For each entry it shows every candidate (database and providers) with its match distance, the rename plan and the quality decision. Select entries and a candidate to organize them. Album folders (music, audiobooks) are one entry each; movie, series and book folders get one entry per media file. Folders are tested a page at a time.

### 9. Feed Parser

**Location:** `/api/admin/feedparse`

Dry run of a list import: choose the media group, list and feed type and see which entries would be added. Nothing is written.

### 10. Folder Organizer

**Location:** `/api/admin/folderstructure`

Organize one folder by hand with a media group and path templates, optional runtime check, deleting wrong-language files and a manual ID. Use **dry run** first - organizing moves and renames files.

### 11. Regex Tester

**Location:** `/api/admin/regex-tester`

Test a release name against the regex configurations, the quality patterns or the global scan patterns.

### 12. Notification Test

**Location:** `/api/admin/pushovertest`

Send a message with your own title and text through any configured notification (all types).

### 13. Media Cleanup

**Location:** `/api/admin/media-cleanup`

Scans for orphaned files, duplicates, broken database links and empty directories (by media type, minimum file size and paths).

### 14. API Testing

**Location:** `/api/admin/api-testing`

Test the API key, run quick actions (debug stats, queue, configurations, database backup), start jobs, and call any API endpoint or search.

## Job Management

**Location:** `/api/admin/jobmanagement`

Start a job by hand: choose the **media group** (movies, series, music, books, audiobooks), the **job type** - only the jobs that exist for that media type are offered (e.g. `data`, `feeds`, missing/upgrade searches, RSS, metadata refresh, `checkmissing`, `checkreachedflag`, `clearhistory`) - and optionally a **list** from the dropdown of the group's lists. **Start Job** puts it into the queue.

## Database Management

**Location:** `/api/admin/database/<table>` (table dropdown in the sidebar)

* Paged table of every database table with per-table filters (e.g. title, year, list, quality, download state)
* **Add Record**, **Edit Record** and **Delete** per row
* Table-specific actions per row, e.g. **View Files**, start a search for a list entry, refresh metadata
* Foreign-key columns link to the referenced row
* File tables show size (GB), runtime (min), bitrate (kbps) and audio languages

## Database Maintenance

**Location:** `/api/admin/dbmaintenance`

* Integrity check, backup, vacuum
* Fill IMDB data, clear cache
* Preview and delete orphaned rows
* Preview and apply a root path repair (music, audiobooks, books)
* Remove old job history (days to keep)
* Clear a table or delete a record by ID (destructive - make a backup first)

Automatic backups and checks are configured in the scheduler (`interval_database_backup`, `interval_database_check`).

## Tips

1. **Back up** with Database Maintenance before larger changes
2. Use the **connection tests** on the configuration pages before saving
3. Use **Test Parsing**, **Test Naming** and the **Match Tester** to understand why something isn't found or organized
4. Check **Statistics → Download Activity** for items downloaded again and again - their downloads never import
5. Set a strong `webapikey` - it is the login password and the API key
