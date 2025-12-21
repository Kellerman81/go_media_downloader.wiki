# General Configuration

General settings control application behavior, logging, workers, metadata sources, and external API integration.

## General Section

Application-wide settings for web interface, logging, workers, and performance.

### Web Interface

* **webport**: Port for web interface and API (as string, e.g., `"9090"`)
* **webapikey**: API authentication key for all API endpoints
* **web_portal_enabled**: Enable/disable web interface (default: `true`)
* **disable_swagger**: Disable Swagger API documentation (default: `false`)

### Logging

* **log_level**: Logging verbosity (`debug`, `info`, `warning`, `error`)
* **db_log_level**: Database query logging level (warning: `debug` is very slow)
* **log_file_size**: Maximum log file size in MB before rotation
* **log_file_count**: Number of rotated log files to keep
* **log_compress**: Compress old log files (default: `false`)
* **log_to_file_only**: Disable console output, log to file only (default: `false`)
* **log_colorize**: Enable colored console output (default: `false`)
* **time_format**: Timestamp format (`RFC3339`, `ISO8601`, `Unix`, `UnixMilli`, `UnixMicro`, `UnixNano`)
* **time_zone**: Timezone for timestamps (`local`, `utc`, or IANA timezone like `America/New_York`)

### Worker Pools

Control parallel processing for different task types:

* **worker_metadata**: Parallel metadata lookup jobs (default: `4`)
* **worker_files**: Parallel file scanning jobs (default: `2`)
* **worker_parse**: Parallel file parsing jobs (default: `2`)
* **worker_search**: Parallel search operations (default: `2`)
* **worker_rss**: Parallel RSS processing jobs (default: `2`)
* **worker_indexer**: Parallel indexer queries (default: `1`)
* **concurrent_scheduler**: Concurrent scheduler jobs (default: `2`)

### Performance & Caching

* **cache_duration**: Cache expiration time in hours (default: `6`)
* **cache_auto_extend**: Reset cache expiry on access (default: `false`)
* **use_indexed_cache**: Enable O(1) hash-based cache lookups (default: `false`)
* **use_media_cache**: RAM caching for media metadata (default: `false`)
* **use_file_cache**: RAM caching for file listings (default: `false`)
* **use_history_cache**: RAM caching for download history (default: `false`)
* **searcher_size**: Initial buffer size for search results (default: `100`)
* **move_buffer_size_kb**: File copy/move buffer size in KB (default: `10`)
* **use_file_buffer_copy**: Enable buffered file copying (default: `false`)
* **disable_variable_cleanup**: Keep variables in memory instead of cleanup (default: `false`)

### Scheduler

* **scheduler_disabled**: Disable all scheduled tasks globally (default: `false`)
* **use_cron_instead_of_interval**: Convert interval schedules to cron internally (default: `false`)

### Database

* **max_database_backups**: Maximum number of database backup files to retain (default: `5`)
* **database_backup_stop_tasks**: Pause tasks during database backup (default: `false`)

### File Operations

* **enable_file_watcher**: Auto-reload config.toml on file changes (may use more RAM) (default: `false`)
* **use_godir**: Use alternative file scanner if files aren't found (default: `false`)

### Indexer Behavior

* **failed_indexer_block_time**: Minutes to block indexer after error (default: `5`)

### Parsing

* **disable_parser_string_match**: Use regex-only parsing instead of string matching (default: `false`)

## Metadata Sources

Configure which metadata APIs to use for movies and TV series.

### Movie Metadata Sources

Enable/disable different metadata providers:

* **movie_meta_source_imdb**: Use local IMDB database (recommended: `true`)
* **movie_meta_source_tmdb**: Use The Movie Database API (has most info, recommended: `true`)
* **movie_meta_source_omdb**: Use Open Movie Database API (optional if IMDB enabled)
* **movie_meta_source_trakt**: Use Trakt API (recommended: `true`)

### Movie Alternate Titles

Enable/disable alternate title lookups:

* **movie_alternate_title_meta_source_imdb**: IMDB alternate titles
* **movie_alternate_title_meta_source_tmdb**: TMDB alternate titles (recommended)
* **movie_alternate_title_meta_source_omdb**: OMDB alternate titles
* **movie_alternate_title_meta_source_trakt**: Trakt alternate titles

### Series Metadata Sources

* **serie_meta_source_tmdb**: Use TMDB for series metadata
* **serie_meta_source_trakt**: Use Trakt for series (has episode runtime, recommended)
* **serie_alternate_title_meta_source_imdb**: IMDB alternate titles for series
* **serie_alternate_title_meta_source_trakt**: Trakt alternate titles for series

### Source Priority

Define which sources take precedence (first in array has highest priority):

* **movie_meta_source_priority**: Priority for movie metadata (e.g., `["imdb", "tmdb", "trakt"]`)
* **movie_parse_meta_source_priority**: Priority for file parsing (e.g., `["imdb", "tmdb"]`)
* **movie_rss_meta_source_priority**: Priority for RSS scanning (keep minimal for speed, e.g., `["imdb"]`)

## External API Configuration

### API Keys

* **omdb_apikey**: Your OMDB API key (get from https://www.omdbapi.com)
* **themoviedb_apikey**: Your TMDB API key (get from https://www.themoviedb.org)
* **trakt_client_id**: Trakt API client ID
* **trakt_client_secret**: Trakt API client secret

### API Rate Limiting

Configure rate limits for external APIs:

**Trakt:**
* **trakt_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **trakt_limiter_calls**: Calls allowed per window (default: `20`)

**TVDB:**
* **tvdb_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **tvdb_limiter_calls**: Calls allowed per window (default: `10`)

**TMDB:**
* **tmdb_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **tmdb_limiter_calls**: Calls allowed per window (default: `20`)

**OMDB:**
* **omdb_limiter_seconds**: Rate limit window in seconds (default: `1`)
* **omdb_limiter_calls**: Calls allowed per window (default: `10`)

## Media Analysis Tools

### FFprobe/FFmpeg

* **ffprobe_path**: Directory containing ffprobe executable (leave empty to use system PATH)
  * Linux: Install via package manager (`apt-get install ffmpeg`)
  * Windows: Download from https://www.gyan.dev/ffmpeg/builds/
  * Executable must be named `ffprobe` or `ffprobe.exe`

### MediaInfo

* **mediainfo_path**: Path to MediaInfo executable
* **use_mediainfo**: Use MediaInfo instead of ffprobe (default: `false`)
* **use_media_fallback**: Use MediaInfo as fallback if ffprobe fails (default: `false`)

### Archive Extraction

Paths to archive extraction tools:

* **unrar_path**: Path to unrar executable
* **7zip_path**: Path to 7-Zip executable
* **unzip_path**: Path to unzip executable
* **tar_path**: Path to tar executable

## IMDB Indexer Configuration

Configure the local IMDB database import.

### Parameters

* **indexed_types**: Types to import into IMDB cache
  * Options: `movie`, `tvMovie`, `short`, `tvSeries`, `tvEpisode`, `video`, `videoGame`, `tvSpecial`, `tvMiniSeries`
  * Warning: `tvEpisode` creates a large cache file
* **indexed_languages**: Country codes for alternate titles to import (e.g., `["DE", "US", "UK", '\N']`)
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
indexed_languages = ["DE", "US", "UK", '\N']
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
disable_swagger = false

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
concurrent_scheduler = 2

# Performance & Caching
cache_duration = 6
cache_auto_extend = false
use_indexed_cache = true
use_media_cache = true
use_file_cache = true
use_history_cache = true
searcher_size = 100
move_buffer_size_kb = 10
use_file_buffer_copy = false

# Scheduler
scheduler_disabled = false
use_cron_instead_of_interval = false

# Database
max_database_backups = 5
database_backup_stop_tasks = false

# File Operations
enable_file_watcher = true
use_godir = false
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
movie_alternate_title_meta_source_omdb = false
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

# API Keys
omdb_apikey = "your_omdb_key"
themoviedb_apikey = "your_tmdb_key"
trakt_client_id = "your_trakt_client_id"
trakt_client_secret = "your_trakt_client_secret"

# API Rate Limiting
trakt_limiter_seconds = 1
trakt_limiter_calls = 20
tvdb_limiter_seconds = 1
tvdb_limiter_calls = 10
tmdb_limiter_seconds = 1
tmdb_limiter_calls = 20
omdb_limiter_seconds = 1
omdb_limiter_calls = 10

# Media Tools
ffprobe_path = ""
mediainfo_path = ""
use_mediainfo = false
use_media_fallback = true

# Archive Tools
unrar_path = ""
7zip_path = ""
unzip_path = ""
tar_path = ""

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
6. **Rate Limiting**: Respect API limits to avoid being blocked
7. **File Watcher**: Useful for development, may use extra RAM in production
8. **Metadata Priority**: Put fastest sources first for RSS scanning to minimize delay
