# Scheduler Configuration

Schedulers define when automated tasks run. You can use interval-based or cron-based scheduling for different task types.

## General Parameters

* **name**: Unique identifier for the scheduler
  * **Required**: A scheduler named `Default` must exist!

## Scheduling Format

You can use either **interval** or **cron** format for each task type. Both can be combined - if both are set, both will trigger.

### Interval Format

Time-based intervals: `"<number><unit>"`
* **m** = minutes (e.g., `"15m"` = every 15 minutes)
* **h** = hours (e.g., `"8h"` = every 8 hours)
* **d** = days (e.g., `"3d"` = every 3 days)

In the Scheduler page, enter a number and choose minutes, hours, or whole days. Choose **— not set —** or delete the number to clear an interval. Saved compound intervals open under **Existing custom interval**. Choose **— not set —** to clear a compound interval. The form saves the same `interval_*` strings in TOML. Cron expressions are edited separately.

**Note**: Intervals are based on start time, not specific times of day.

### Cron Format

Standard cron expression: `"seconds minutes hours days month day_of_week"`

**Examples:**
* `"0 0 2 * * *"` - Every day at 2:00 AM
* `"0 */15 * * * *"` - Every 15 minutes
* `"0 0 */8 * * *"` - Every 8 hours
* `"0 0 5 * * sat"` - Every Saturday at 5:00 AM
* `"0 0 0 1 * *"` - First day of each month at midnight

**Advanced Cron:**
* Ranges: `12-14` (hours 12 through 14)
* Multiple: `2,11,20` (at 2, 11, and 20)
* Steps: `*/3` (every 3 units)
* Special: `7#4` (fourth Sunday), `7L` (last Sunday)

**Cron Testers:**
* https://www.jstoolset.com/cron
* https://crontab.guru (limited to traditional 5-field format)

## Scheduled Task Types

Each task has both `interval_*` and `cron_*` variants. Leave empty to disable.

### List/Feed Management

**Feed Import and Refresh:**

* **interval_feeds** / **cron_feeds**: Import new items from configured lists
  * Checks IMDB, Trakt, Plex, Jellyfin, TMDB lists
  * Recommended: `"1d"` or `"0 0 2 * * *"` (daily at 2 AM)

* **interval_feeds_refresh_movies** / **cron_feeds_refresh_movies**: Incremental movie metadata refresh
  * Updates metadata for recently added movies
  * Recommended: `"6h"` or `"0 0 */6 * * *"`

* **interval_feeds_refresh_movies_full** / **cron_feeds_refresh_movies_full**: Full movie metadata refresh
  * Updates all movie metadata from sources
  * Recommended: `"7d"` or `"0 0 3 */7 * *"` (weekly)

* **interval_feeds_refresh_series** / **cron_feeds_refresh_series**: Incremental series metadata refresh
  * Updates metadata for recently added series
  * Recommended: `"6h"`

* **interval_feeds_refresh_series_full** / **cron_feeds_refresh_series_full**: Full series metadata refresh
  * Updates all series metadata
  * Recommended: `"7d"`

* **interval_feeds_refresh_books** / **interval_feeds_refresh_audiobooks** / **interval_feeds_refresh_music** (and **cron_feeds_refresh_books** / **cron_feeds_refresh_audiobooks** / **cron_feeds_refresh_music**): Metadata refresh of the 100 least recently updated books, audiobooks or albums
  * Runs for every media group of that type; read from the `Default` scheduler
  * Recommended: `"1d"`

* **interval_feeds_refresh_books_full** / **interval_feeds_refresh_audiobooks_full** / **interval_feeds_refresh_music_full** (and **cron_feeds_refresh_books_full** / **cron_feeds_refresh_audiobooks_full** / **cron_feeds_refresh_music_full**): Full metadata rebuild of all books, audiobooks or albums
  * Recommended: `"7d"`

### Indexer Searches

**Missing Content:**

* **interval_indexer_missing** / **cron_indexer_missing**: Incremental missing search (ID-based)
  * Searches by IMDB ID or TVDB ID only
  * Faster, fewer API calls
  * Recommended: `"40m"` or `"0 */40 * * * *"`

* **interval_indexer_missing_title** / **cron_indexer_missing_title**: Incremental missing search (with titles)
  * Searches by ID and title
  * More thorough but more API calls
  * Recommended: `"90m"` or `"0 */90 * * * *"`

* **interval_indexer_missing_full** / **cron_indexer_missing_full**: Full missing search (ID-based)
  * Searches all missing items by ID
  * Intensive, use sparingly
  * Recommended: `"7d"` or `"0 0 9 */7 * *"` (weekly)

* **interval_indexer_missing_full_title** / **cron_indexer_missing_full_title**: Full missing search (with titles)
  * Most thorough, most API calls
  * Recommended: `"14d"` or `"0 0 9 3,17 * *"` (twice monthly)

**Upgrade Searches:**

* **interval_indexer_upgrade** / **cron_indexer_upgrade**: Incremental upgrade search (ID-based)
  * Searches for quality upgrades by ID
  * Recommended: `"60m"` or `"0 0 * * * *"` (hourly)

* **interval_indexer_upgrade_title** / **cron_indexer_upgrade_title**: Incremental upgrade search (with titles)
  * Searches for upgrades by ID and title
  * Recommended: `"3h"` or `"0 0 */3 * * *"`

* **interval_indexer_upgrade_full** / **cron_indexer_upgrade_full**: Full upgrade search (ID-based)
  * Searches all items for upgrades by ID
  * Recommended: `"14d"`

* **interval_indexer_upgrade_full_title** / **cron_indexer_upgrade_full_title**: Full upgrade search (with titles)
  * Most thorough upgrade search
  * Recommended: `"30d"` or `"0 0 8 4 * *"` (monthly on 4th)

**RSS Monitoring:**

* **interval_indexer_rss** / **cron_indexer_rss**: RSS feed monitoring
  * Checks indexer RSS feeds for new releases
  * Recommended: `"15m"` or `"0 */15 * * * *"`

* **interval_indexer_rss_seasons** / **cron_indexer_rss_seasons**: RSS search for series season packs
  * Recommended: `"12h"`

* **interval_indexer_rss_seasons_all** / **cron_indexer_rss_seasons_all**: Season pack search over all seasons
  * Resource intensive - recommended: `"7d"`

* **interval_indexer_rss_artists** / **cron_indexer_rss_artists**: Search missing albums by artist (one search finds several albums)
* **interval_indexer_rss_artists_upgrade** / **cron_indexer_rss_artists_upgrade**: Search album upgrades by artist
* **interval_indexer_rss_authors** / **cron_indexer_rss_authors**: Search missing books/audiobooks by author
* **interval_indexer_rss_authors_upgrade** / **cron_indexer_rss_authors_upgrade**: Search book/audiobook upgrades by author
  * Recommended: `"12h"` for missing, `"24h"` for upgrades

### Download Tracking

* **interval_download_check** / **cron_download_check**: Check the state of the downloads sent to download clients
  * Asks every client with open downloads for state and progress, marks failed downloads and makes their items searchable again (see [Download state tracking](Downloader#download-state-tracking))
  * Empty (with an empty cron) uses the default of `"2m"`; `"off"` switches it off
  * Not recorded in the job history

### File Scanning

* **interval_scan_data** / **cron_scan_data**: Scan media folders for new/changed files
  * Full scan of organized media directories
  * Recommended: `"1h"` or `"0 0 * * * *"` (hourly)

* **interval_scan_data_missing** / **cron_scan_data_missing**: Check for missing files
  * Verifies media still exists on disk
  * Recommended: `"1d"` or `"0 0 2 * * *"` (daily at 2 AM)

* **interval_scan_data_import** / **cron_scan_data_import**: Scan import folders for new files
  * Processes download/import directories
  * Recommended: `"15m"` or `"0 */15 * * * *"`

* **interval_scan_data_flags** / **cron_scan_data_flags**: Process files flagged for reprocessing, upgrading or fixing
  * Recommended: `"6h"` to `"12h"`

### System Maintenance

* **interval_imdb** / **cron_imdb**: IMDB database refresh
  * Downloads and rebuilds local IMDB database
  * Can take 3-10+ minutes depending on system
  * Recommended: `"3d"` or `"0 0 4 */3 * *"` (every 3 days)

* **interval_database_backup** / **cron_database_backup**: Database backup
  * Creates backup in `/Backup/` directory
  * Recommended: `"8h"` or `"0 0 */8 * * *"`

* **interval_database_check** / **cron_database_check**: Database integrity check
  * Verifies database is not corrupted
  * **Application shuts down if errors detected!**
  * Recommended: `"4h"` or `"0 0 */4 * * *"`

* **interval_cache_refresh** / **cron_cache_refresh**: Cache refresh
  * Clears and rebuilds internal caches
  * Recommended: `"6h"`

* **interval_movie_collections** / **cron_movie_collections**: Checks the monitored TMDB collections (Library movie dialog: *Add new movies automatically*) for new movies and adds them to the collection's list
  * Empty (with an empty cron) uses the default of `"1d"`; `"off"` switches it off

* **interval_file_cache_cleanup** / **cron_file_cache_cleanup**: Cleans the cover and subtitle cache: removes cached covers and episode thumbnails of entries no list has any more, and converted subtitles of removed or replaced files (everything is rebuilt when needed)
  * Empty (with an empty cron) uses the default of `"1d"`; `"off"` switches it off

### Jobs with a default interval

These jobs run by themselves while they have something to do, at the default below. Set an interval or a cron to change it, `"off"` (on the Scheduler page: unit *off — Switched off*) to stop the job. They are read from the scheduler named `Default` only.

* **interval_watched_sync** / **cron_watched_sync**: Sync Watched State with Plex, Jellyfin, Emby and Trakt, while `watched_sync_user` is set. Default `"6h"`
* **interval_storage_check** / **cron_storage_check**: Check Storage: free space and reachability of the data and import folders, sends the **Storage alert** ([General](General)). Default `"6h"`
* **interval_photo_scan** / **cron_photo_scan**: Scan Photos, while picture groups exist ([Photos](Photos)). Default `"12h"`
* **interval_game_scan** / **cron_game_scan**: Scan Games, while game groups exist ([Games](Games)). Default `"12h"`
* **interval_age_ratings** / **cron_age_ratings**: Fill Age Ratings from TMDB, while a TMDB key is set. Default `"6h"`
* **interval_game_downloads** / **cron_game_downloads**: Games: Downloads and Covers, while game groups exist. Default `"30m"`
* **interval_precache** / **cron_precache**: Precache Media Files, while a group uses precaching. Default `"30m"`
* **interval_exports** / **cron_exports**: Run Exports: looks for exports whose own interval is over, while an export has one ([Exports](Lists#exports)). Default `"15m"`
* **interval_backups** / **cron_backups**: Run Backups, while a backup target is enabled ([Backup](Backup)). Default `"1h"`
* **interval_suggestions** / **cron_suggestions**: Find Suggestions, while `suggestions_enabled` is on ([Suggestions](Web#suggestions)). Default `"1d"`

## Example Configurations

### Default Scheduler (Balanced)

```toml
[[scheduler]]
name = "Default"

# List/Feed Management
interval_feeds = "1d"
interval_feeds_refresh_movies = "6h"
interval_feeds_refresh_movies_full = "7d"
interval_feeds_refresh_series = "6h"
interval_feeds_refresh_series_full = "7d"

# Indexer Searches - Missing
interval_indexer_missing = "40m"
interval_indexer_missing_title = "90m"
interval_indexer_missing_full = "7d"
interval_indexer_missing_full_title = "14d"

# Indexer Searches - Upgrades
interval_indexer_upgrade = "60m"
interval_indexer_upgrade_title = "3h"
interval_indexer_upgrade_full = "14d"
interval_indexer_upgrade_full_title = "30d"

# RSS Monitoring
interval_indexer_rss = "15m"

# File Scanning
interval_scan_data = "1h"
interval_scan_data_missing = "1d"
interval_scan_data_import = "15m"

# System Maintenance
interval_imdb = "3d"
interval_database_backup = "8h"
interval_database_check = "4h"
interval_cache_refresh = "6h"
```

### Cron-Based Scheduler (Scheduled Times)

```toml
[[scheduler]]
name = "Default"

# List/Feed Management - Daily at specific times
cron_feeds = "0 0 2 * * *"                    # 2 AM daily
cron_feeds_refresh_movies = "0 0 */6 * * *"   # Every 6 hours
cron_feeds_refresh_movies_full = "0 0 3 */7 * *"  # Weekly at 3 AM
cron_feeds_refresh_series = "0 0 */6 * * *"
cron_feeds_refresh_series_full = "0 0 3 */7 * *"

# Indexer Searches - Missing
cron_indexer_missing = "0 */40 * * * *"        # Every 40 minutes
cron_indexer_missing_title = "0 */90 * * * *"  # Every 90 minutes
cron_indexer_missing_full = "0 0 9 */7 * *"    # Weekly at 9 AM
cron_indexer_missing_full_title = "0 0 9 3,17 * *"  # 3rd and 17th at 9 AM

# Indexer Searches - Upgrades
cron_indexer_upgrade = "0 0 * * * *"           # Hourly
cron_indexer_upgrade_title = "0 0 */3 * * *"   # Every 3 hours
cron_indexer_upgrade_full = "0 0 8 */14 * *"   # Every 14 days at 8 AM
cron_indexer_upgrade_full_title = "0 0 8 4 * *"  # 4th of month at 8 AM

# RSS Monitoring
cron_indexer_rss = "0 */15 * * * *"            # Every 15 minutes

# File Scanning
cron_scan_data = "0 0 * * * *"                 # Hourly
cron_scan_data_missing = "0 0 2 * * *"         # 2 AM daily
cron_scan_data_import = "0 */15 * * * *"       # Every 15 minutes

# System Maintenance
cron_imdb = "0 0 4 */3 * *"                    # Every 3 days at 4 AM
cron_database_backup = "0 0 */8 * * *"         # Every 8 hours
cron_database_check = "0 0 */4 * * *"          # Every 4 hours
cron_cache_refresh = "0 0 */6 * * *"           # Every 6 hours

# Leave intervals empty when using cron
interval_feeds = ""
interval_feeds_refresh_movies = ""
# ... etc
```

### Light Scheduler (Minimal Resource Usage)

```toml
[[scheduler]]
name = "Light"

# Minimal list refresh
interval_feeds = "2d"
interval_feeds_refresh_movies = "12h"
interval_feeds_refresh_movies_full = "30d"
interval_feeds_refresh_series = "12h"
interval_feeds_refresh_series_full = "30d"

# Minimal indexer searches
interval_indexer_missing = "2h"
interval_indexer_missing_title = ""           # Disabled
interval_indexer_missing_full = "14d"
interval_indexer_missing_full_title = ""      # Disabled

interval_indexer_upgrade = "4h"
interval_indexer_upgrade_title = ""           # Disabled
interval_indexer_upgrade_full = "30d"
interval_indexer_upgrade_full_title = ""      # Disabled

# Less frequent RSS
interval_indexer_rss = "30m"

# Standard file scanning
interval_scan_data = "2h"
interval_scan_data_missing = "2d"
interval_scan_data_import = "30m"

# Standard maintenance
interval_imdb = "7d"
interval_database_backup = "12h"
interval_database_check = "8h"
interval_cache_refresh = "12h"
```

### Aggressive Scheduler (Maximum Coverage)

```toml
[[scheduler]]
name = "Aggressive"

# Frequent list updates
interval_feeds = "12h"
interval_feeds_refresh_movies = "3h"
interval_feeds_refresh_movies_full = "3d"
interval_feeds_refresh_series = "3h"
interval_feeds_refresh_series_full = "3d"

# Very frequent searches
interval_indexer_missing = "20m"
interval_indexer_missing_title = "45m"
interval_indexer_missing_full = "3d"
interval_indexer_missing_full_title = "7d"

interval_indexer_upgrade = "30m"
interval_indexer_upgrade_title = "90m"
interval_indexer_upgrade_full = "7d"
interval_indexer_upgrade_full_title = "14d"

# Very frequent RSS
interval_indexer_rss = "10m"

# Frequent file scanning
interval_scan_data = "30m"
interval_scan_data_missing = "12h"
interval_scan_data_import = "10m"

# More frequent maintenance
interval_imdb = "1d"
interval_database_backup = "4h"
interval_database_check = "2h"
interval_cache_refresh = "3h"
```

## Per-List Scheduler Override

You can override the scheduler for specific lists in media group configuration:

```toml
[[media.movies.lists]]
name = "Priority List"
template_list = "Trakt_Popular"
template_quality = "HD"
template_scheduler = "Aggressive"  # Use different scheduler for this list
```

## Disabling Schedulers

To disable all scheduled tasks globally, set in general configuration:
```toml
[general]
scheduler_disabled = true
```

To disable a specific task, leave both `interval_*` and `cron_*` empty:
```toml
interval_indexer_upgrade_full_title = ""
cron_indexer_upgrade_full_title = ""
```

## Tips

1. **Start Conservative**: Begin with longer intervals, reduce as needed
2. **Use Cron for Daily Tasks**: Better for specific times (e.g., night backups)
3. **Use Intervals for Frequent Tasks**: Simpler for short periods (15m, 1h)
4. **Balance Load**: Spread intensive tasks across different times
5. **Monitor API Usage**: Adjust search intervals to respect indexer limits
6. **RSS is Critical**: Keep RSS intervals short (10-15m) for new releases
7. **Incremental First**: Use incremental searches more frequently than full
8. **Title Searches Cost More**: ID-only searches use fewer API calls
9. **Import Folders**: Match import scan interval to download client completion times
10. **IMDB Refresh**: Can be slow on HDD, use longer intervals

## Task Dependencies

Some tasks depend on others completing first:
* **Feed refresh** should complete before **indexer searches**
* **Data import** should run before **data scan**
* **IMDB refresh** should complete before **feed imports** (if using IMDB filters)

Stagger these appropriately with cron scheduling.

## Resource Considerations

**Heavy Tasks** (use longer intervals):
* `*_full` and `*_full_title` searches (many API calls)
* `interval_imdb` (disk I/O intensive)
* `cron_feeds_refresh_*_full` (API intensive)

**Light Tasks** (can run frequently):
* `interval_indexer_rss` (minimal API calls)
* `interval_scan_data_import` (local file system only)
* `interval_database_check` (quick unless errors found)

**API Rate Limited** (respect limits):
* All `indexer_*` tasks count against indexer rate limits
* All `feeds_refresh_*` tasks count against metadata API limits

## Cron Expression Examples

```toml
# Every 15 minutes
"0 */15 * * * *"

# Every hour at :00
"0 0 * * * *"

# Every 3 hours
"0 0 */3 * * *"

# Daily at 2 AM
"0 0 2 * * *"

# Every weekday at 9 AM
"0 0 9 * * mon-fri"

# Every Saturday at 5 AM
"0 0 5 * * sat"

# First day of month at midnight
"0 0 0 1 * *"

# Every 10th and 25th at 3 AM
"0 0 3 10,25 * *"

# Between 12 PM and 5 PM, every 15 minutes, only Saturday
"0 */15 12-16 * * sat"

# Fourth Sunday of month at 11 AM
"0 0 11 * * 7#4"

# Last Sunday of month at 11 AM
"0 0 11 * * 7L"
```

**Day of Week Values:**
* 0 or 7 = Sunday
* 1 = Monday
* 2 = Tuesday
* 3 = Wednesday
* 4 = Thursday
* 5 = Friday
* 6 = Saturday
