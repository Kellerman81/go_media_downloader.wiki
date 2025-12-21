# Media Group Configuration

Media groups define separate collections of movies or TV series with their own quality settings, paths, lists, and automation rules. You can create multiple groups for different purposes (e.g., English movies, German movies, anime series).

## General Parameters

All media groups require these core parameters:

* **name**: Unique identifier for this media group across all groups
  * Must be unique among both movie and series groups
  * Example: `'EN'`, `'Movies_HD'`, `'Anime'`

* **default_quality**: Fallback quality level when parsing fails to detect release quality
  * Example: `'sdtv'`, `'hdtv'`, `'webdl'`

* **default_resolution**: Fallback resolution when parsing fails to detect resolution
  * Example: `'360p'`, `'480p'`, `'720p'`

* **naming**: File/folder naming template using Go template syntax
  * See "Naming Templates" section below for details
  * Example: `'{{.Dbmovie.Title}} ({{.Dbmovie.Year}})/{{.Dbmovie.Title}} ({{.Dbmovie.Year}}) [{{.Source.Resolution}} {{.Source.Quality}}]'`

* **template_quality**: Default quality profile for this group
  * Must match the `name` field of a quality configuration
  * Example: `'HD'`, `'4K'`, `'SD'`

* **template_scheduler**: Default scheduler for this group
  * Must match the `name` field of a scheduler configuration
  * Leave empty to use no scheduler
  * Example: `'Default'`, `'Aggressive'`

* **metadata_language**: Primary language code for metadata API calls
  * ISO 639-1 codes: `'en'`, `'de'`, `'fr'`, `'es'`, `'ja'`, etc.
  * Recommended: Use English (`'en'`) for maximum compatibility
  * Example: `'English'`, `'en'`

* **metadata_title_languages**: Array of language/region codes for alternate title import
  * Common codes: `['US', 'UK', 'DE', 'JP', 'FR', 'ES']`
  * **Important**: Alternate titles are shared across all groups using these codes
  * Example: `['US', 'UK']`

* **structure**: Enable automatic file organization and renaming after download (`true`/`false`)
  * When `true`: files are organized using the `naming` template
  * When `false`: files remain in download location
  * Default: `false`

* **search_missing_incremental**: Number of missing items to search per incremental scan
  * Limits API calls to indexers
  * Higher = faster completion but more API load
  * Example: `20`, `50`, `100`
  * Default: `20`

* **search_upgrade_incremental**: Number of items to check for upgrades per incremental scan
  * Controls upgrade search batch size
  * Example: `20`, `50`, `100`
  * Default: `20`

## Media Storage Paths (data)

Define where organized media files are stored. At least one data path is required.

**Parameters:**

* **template_path**: Path configuration template name
  * Must match the `name` field of a paths configuration
  * Example: `'movies_hd'`, `'series_storage'`

* **add_found**: Auto-add discovered media to wanted list (`true`/`false`)
  * When `true`: media found during filesystem scans is automatically tracked
  * Default: `false`

* **add_found_list**: List name to add discoveries to (required if `add_found = true`)
  * Must match a list name in this media group's `lists` configuration
  * Example: `'Found_Movies'`

* **enable_unpacking**: Auto-unpack archives during organization (`true`/`false`)
  * Supported formats: RAR, ZIP, 7Z, TAR, TAR.GZ, TAR.BZ2, TAR.XZ, GZIP, BZIP2, XZ
  * Requires archive tools configured in general settings
  * Default: `false`

**Example:**
```toml
[[media.movies.data]]
template_path = "movies_hd"
add_found = false
enable_unpacking = false
```

## Import Paths (data_import)

Define where to scan for existing media files to import and organize.

**Parameters:**

* **template_path**: Path configuration template name for import source
  * Must match the `name` field of a paths configuration
  * Example: `'movies_import'`, `'downloads'`

* **enable_unpacking**: Auto-unpack archives during import (`true`/`false`)
  * Default: `false`

**Example:**
```toml
[[media.movies.data_import]]
template_path = "movies_import"
enable_unpacking = true
```

## External Lists (lists)

Define external list integrations for automatic media discovery.

**Parameters:**

* **name**: Unique name within this media group
  * Use unique names to match in database
  * Don't use same name for series and movies
  * Example: `'EN Movies'`, `'Trakt Watchlist'`

* **enabled**: Enable/disable this list configuration (`true`/`false`)
  * Default: `false`

* **add_found**: Auto-add discovered media to this list (`true`/`false`)
  * When `true`: media from this list is automatically tracked
  * Default: `false`

* **template_list**: List source configuration template name
  * Must match the `name` field of a lists configuration
  * Example: `'Movies'`, `'IMDB_Watchlist'`, `'Trakt_Popular'`

* **template_quality**: Override quality profile for items from this list
  * Must match the `name` field of a quality configuration
  * Overrides the media group's default `template_quality`
  * Leave empty to use media group default
  * Example: `'4K'`, `'HD'`

* **template_scheduler**: Override scheduler for this list's automated tasks
  * Must match the `name` field of a scheduler configuration
  * Overrides the media group's default `template_scheduler`
  * Leave empty to use media group default
  * Example: `'Aggressive'`, `'Light'`

* **ignore_template_lists**: Array of other list names to ignore entries from
  * Prevents duplicate tracking across multiple lists
  * If media exists in an ignored list, it will be skipped
  * Example: `['Other_List', 'Duplicate_Source']`

* **replace_template_lists**: Array of other list names whose entries this list overrides
  * If media exists in a replaced list, it will be upgraded to this list's quality
  * Useful for quality progression workflows
  * Example: `['SD_Watchlist', 'Lower_Quality']`

**Example:**
```toml
[[media.movies.lists]]
name = "EN Movies"
enabled = true
add_found = false
template_list = "Movies"
template_quality = "HD"
template_scheduler = "Default"
ignore_template_lists = []
replace_template_lists = ["EN Watchlist"]
```

## Notifications (notification)

Configure notifications for specific media events.

**Parameters:**

* **template_notification**: Notification service template name
  * Must match the `name` field of a notification configuration
  * Example: `'pushover'`, `'discord'`, `'csv_log'`

* **event**: Event type triggering this notification
  * Supported events:
    * `'added_download'` - Media successfully downloaded and added to library
    * `'added_data'` - Media manually added or imported without replacing existing
    * `'upgraded_data'` - Media added that replaces/upgrades existing files
  * Example: `'added_data'`

* **title**: Notification title/subject (supports template variables)
  * See "Notification Templates" section below
  * Example: `'New Movie added in {{.Configuration}}'`

* **message**: Notification message body (supports template variables)
  * See "Notification Templates" section below
  * Example: `'{{.Title}} - moved from {{.InputNotifier.SourcePath}} to {{.InputNotifier.Targetpath}}'`

* **replaced_prefix**: Text prefix for replaced file notifications
  * Optional text shown before replaced file names
  * Example: `'Upgraded from: '`, `'[REPLACED] '`

**Example:**
```toml
[[media.movies.notification]]
template_notification = "pushover"
event = "added_data"
title = "New Movie added in {{.Configuration}}"
message = "{{.Title}} - moved from {{.InputNotifier.SourcePath}} to {{.InputNotifier.Targetpath}}{{if .Replaced}} Replaced: {{range .Replaced}}{{.}},{{end}}{{end}}"

[[media.movies.notification]]
template_notification = "csv_log"
event = "added_data"
message = "{{.InputNotifier.Time}};{{.Title}};{{.Year}};{{.Imdb}};{{.InputNotifier.SourcePath}};{{.InputNotifier.Targetpath}};{{range .Replaced}}{{.}},{{end}}"
```

## Naming Templates

File and folder naming uses Go template syntax with available fields.

### Template Syntax Basics

* **{{.Field}}** - Renders a field value
* **{{if .Condition}}...{{else}}...{{end}}** - Conditional logic (else is optional)
* **{{range .Array}}...{{end}}** - Loop over array
* **{{printf "%02s" .Value}}** - Format with printf (e.g., zero-padding)

### Movie Naming Variables

* **{{.Dbmovie.Title}}** - Movie title from database
* **{{.Dbmovie.Year}}** - Release year
* **{{.Dbmovie.ImdbID}}** - IMDB ID
* **{{.Dbmovie.Runtime}}** - Runtime in minutes
* **{{.Dbmovie.Genres}}** - Genre list
* **{{.Dbmovie.Rating}}** - Rating/certification
* **{{.Dbmovie.VoteAverage}}** - Average vote score
* **{{.Source.Resolution}}** - Video resolution (1080p, 2160p, 720p, etc.)
* **{{.Source.Quality}}** - Source quality (BluRay, WEB-DL, HDTV, etc.)
* **{{.Source.Codec}}** - Video codec (x265, x264, HEVC, etc.)
* **{{.Source.Audio}}** - Audio codec (DTS, AC3, AAC, etc.)
* **{{.Source.Proper}}** - Boolean: is proper release
* **{{.Source.Extended}}** - Boolean: is extended edition
* **{{.Source.Repack}}** - Boolean: is repack
* **{{.Source.Imdb}}** - IMDB ID from release

### Series Naming Variables

* **{{.Dbserie.Seriename}}** - Series name from database
* **{{.DbserieEpisode.Season}}** - Season number (string)
* **{{.DbserieEpisode.Episode}}** - Episode number (string - for single episode)
* **{{.DbserieEpisode.Title}}** - Episode title
* **{{range .Episodes}}E{{printf "%02d" .}}{{end}}** - Episode numbers for multi-episode releases
* **{{.Dbserie.ImdbID}}** - IMDB ID
* **{{.Dbserie.ThetvdbID}}** - TVDB ID
* **{{.Source.Resolution}}** - Video resolution
* **{{.Source.Quality}}** - Source quality
* **{{.Source.Codec}}** - Video codec
* **{{.Source.Audio}}** - Audio codec
* **{{.Source.Proper}}** - Is proper release
* **{{.Source.Tvdb}}** - TVDB ID from release

### Common Naming Patterns

**Movie Examples:**
```toml
# Basic: "The Matrix (1999)/The Matrix (1999) [1080p BluRay]"
naming = "{{.Dbmovie.Title}} ({{.Dbmovie.Year}})/{{.Dbmovie.Title}} ({{.Dbmovie.Year}}) [{{.Source.Resolution}} {{.Source.Quality}}]"

# Detailed: "Avatar (2009)/Avatar (2009) [2160p BluRay x265 DTS] (tt0499549)"
naming = "{{.Dbmovie.Title}} ({{.Dbmovie.Year}})/{{.Dbmovie.Title}} ({{.Dbmovie.Year}}) [{{.Source.Resolution}} {{.Source.Quality}} {{.Source.Codec}} {{.Source.Audio}}] ({{.Source.Imdb}})"

# With proper/extended tags
naming = "{{.Dbmovie.Title}} ({{.Dbmovie.Year}})/{{.Dbmovie.Title}} ({{.Dbmovie.Year}}) [{{.Source.Resolution}} {{.Source.Quality}}{{if eq .Source.Proper true}} PROPER{{end}}{{if eq .Source.Extended true}} EXTENDED{{end}}]"
```

**Series Examples:**
```toml
# Basic: "Breaking Bad/Season 01/Breaking Bad S01E01 [1080p WEB-DL]"
naming = "{{.Dbserie.Seriename}}/Season {{printf \"%02s\" .DbserieEpisode.Season}}/{{.Dbserie.Seriename}} S{{printf \"%02s\" .DbserieEpisode.Season}}E{{printf \"%02d\" .DbserieEpisode.Episode}} [{{.Source.Resolution}} {{.Source.Quality}}]"

# With episode title: "The Wire/Season 01/The Wire S01E01 - The Target [720p BluRay]"
naming = "{{.Dbserie.Seriename}}/Season {{printf \"%02s\" .DbserieEpisode.Season}}/{{.Dbserie.Seriename}} S{{printf \"%02s\" .DbserieEpisode.Season}}E{{printf \"%02d\" .DbserieEpisode.Episode}} - {{.DbserieEpisode.Title}} [{{.Source.Resolution}} {{.Source.Quality}}]"

# Multi-episode: "Game of Thrones/Season 01/Game of Thrones S01E01E02 [1080p WEB-DL x264]"
naming = "{{.Dbserie.Seriename}}/Season {{printf \"%02s\" .DbserieEpisode.Season}}/{{.Dbserie.Seriename}} S{{printf \"%02s\" .DbserieEpisode.Season}}{{range .Episodes}}E{{printf \"%02d\" .}}{{end}} [{{.Source.Resolution}} {{.Source.Quality}} {{.Source.Codec}}]"
```

### Template Functions

* **printf** - Format strings with C-style printf
  * `{{printf "%02s" .Season}}` - Zero-pad season to 2 characters
  * `{{printf "%02d" .Episode}}` - Zero-pad episode to 2 digits
* **html** - HTML encode text
* **urlquery** - URL encode text
* **not** - Boolean NOT
* **or** - Boolean OR
* **and** - Boolean AND
* **len** - Length of array/string

**Note**: Multiple consecutive spaces and empty brackets are automatically removed from final names.

## Notification Templates

Notification messages support different template variables depending on the event type.

### Variables for `added_download` Event

* **{{.Dbmovie.Title}}** / **{{.Dbserie.Seriename}}** - Media title
* **{{.Quality}}** - Quality profile name
* **{{.SearchActionType}}** - Search type: `'missing'`, `'upgrade'`, `'rss'`
* **{{.Category}}** - Download category
* **{{.Targetfile}}** - Target file path
* **{{.Time}}** - Timestamp

### Variables for `added_data` Event

* **{{.Title}}** - Media title
* **{{.Year}}** - Release year (movies)
* **{{.Season}}** - Season number (series)
* **{{.Episode}}** - Episode number (series)
* **{{.EpisodeTitle}}** - Episode title (series)
* **{{.Imdb}}** - IMDB ID
* **{{.Tvdb}}** - TVDB ID
* **{{.Configuration}}** - Media group name
* **{{.InputNotifier.SourcePath}}** - Original file location
* **{{.InputNotifier.Targetpath}}** - Final organized location
* **{{.Time}}** - Timestamp
* **{{.Replaced}}** - Array of replaced file paths
* **{{range .Replaced}}{{.}},{{end}}** - Iterate replaced files
* **{{.ReplacedPrefix}}** - Configured replaced prefix text

### Variables for `upgraded_data` Event

Same as `added_data` event (this is triggered when files are replaced).

### Notification Examples

**Pushover (Human-Readable):**
```toml
[[media.movies.notification]]
template_notification = "pushover"
event = "added_data"
title = "New Movie: {{.Title}} ({{.Year}})"
message = "Added to {{.Configuration}} library\nQuality: {{.Source.Resolution}} {{.Source.Quality}}\nPath: {{.InputNotifier.Targetpath}}"
```

**CSV Log (Data Export):**
```toml
[[media.movies.notification]]
template_notification = "csv_log"
event = "added_data"
message = "{{.InputNotifier.Time}};{{.Title}};{{.Year}};{{.Imdb}};{{.InputNotifier.SourcePath}};{{.InputNotifier.Targetpath}};{{range .Replaced}}{{.}},{{end}}"
```

**Discord with Replacements:**
```toml
[[media.series.notification]]
template_notification = "discord"
event = "upgraded_data"
title = "Series Upgraded: {{.Title}}"
message = "**{{.Title}}** S{{.Season}}E{{.Episode}} - {{.EpisodeTitle}}\nQuality: {{.Source.Resolution}} {{.Source.Quality}}{{if .Replaced}}\n\nReplaced files:{{range .Replaced}}\n- {{.}}{{end}}{{end}}"
replaced_prefix = "[UPGRADE] "
```

## Complete Configuration Examples

### Basic Movies Group

```toml
[[media.movies]]
name = "EN"
default_quality = "sdtv"
default_resolution = "360p"
naming = "{{.Dbmovie.Title}} ({{.Dbmovie.Year}})/{{.Dbmovie.Title}} ({{.Dbmovie.Year}}) [{{.Source.Resolution}} {{.Source.Quality}} {{.Source.Codec}} {{.Source.Audio}}{{if eq .Source.Proper true}} proper{{end}}{{if eq .Source.Extended true}} extended{{end}}] ({{.Source.Imdb}})"
template_quality = "HD"
template_scheduler = "Default"
metadata_language = "English"
metadata_title_languages = ["US", "UK"]
structure = true
search_missing_incremental = 20
search_upgrade_incremental = 20

  [[media.movies.data]]
  template_path = "en movies"

  [[media.movies.data_import]]
  template_path = "en movies import"
  enable_unpacking = true

  [[media.movies.lists]]
  name = "EN Movies"
  enabled = true
  add_found = false
  template_list = "Movies"
  template_quality = "HD"
  template_scheduler = "Default"
  ignore_template_lists = []
  replace_template_lists = ["EN Watchlist"]

  [[media.movies.notification]]
  template_notification = "pushover"
  event = "added_data"
  title = "New Movie added in {{.Configuration}}"
  message = "{{.Title}} - moved from {{.InputNotifier.SourcePath}} to {{.InputNotifier.Targetpath}}{{if .Replaced}} Replaced: {{range .Replaced}},{{.}}{{end}}{{end}}"

  [[media.movies.notification]]
  template_notification = "csv_log"
  event = "added_data"
  message = "{{.InputNotifier.Time}};{{.Title}};{{.Year}};{{.Imdb}};{{.InputNotifier.SourcePath}};{{.InputNotifier.Targetpath}};{{range .Replaced}}{{.}},{{end}}"
```

### Basic Series Group

```toml
[[media.series]]
name = "EN"
default_quality = "sdtv"
default_resolution = "480p"
naming = "{{.Dbserie.Seriename}}/Season {{.DbserieEpisode.Season}}/{{.Dbserie.Seriename}} S{{printf \"%02s\" .DbserieEpisode.Season}}{{range .Episodes}}E{{printf \"%02d\" .}}{{end}} [{{.Source.Resolution}} {{.Source.Quality}} {{.Source.Codec}} {{.Source.Audio}}{{if eq .Source.Proper true}} proper{{end}}] ({{.Source.Tvdb}})"
template_quality = "HD_Series"
template_scheduler = "Default"
metadata_language = "en"
metadata_title_languages = ["US", "UK"]
structure = true
search_missing_incremental = 20
search_upgrade_incremental = 20

  [[media.series.data]]
  template_path = "en series"

  [[media.series.data_import]]
  template_path = "en series import"

  [[media.series.lists]]
  name = "EN Series"
  enabled = true
  add_found = false
  template_list = "SeriesEN"
  template_quality = "HD_Series"
```

### Multi-Quality Movies Workflow

```toml
# SD Quality Group
[[media.movies]]
name = "Movies_SD"
default_quality = "sdtv"
default_resolution = "480p"
naming = "{{.Dbmovie.Title}} ({{.Dbmovie.Year}})/{{.Dbmovie.Title}} ({{.Dbmovie.Year}}) [{{.Source.Resolution}} {{.Source.Quality}}]"
template_quality = "SD"
template_scheduler = "Default"
metadata_language = "en"
metadata_title_languages = ["US", "UK"]
structure = true
search_missing_incremental = 50
search_upgrade_incremental = 50

  [[media.movies.data]]
  template_path = "movies_sd"

  [[media.movies.lists]]
  name = "SD_Watchlist"
  enabled = true
  add_found = true
  add_found_list = "SD_Watchlist"
  template_list = "IMDB_Watchlist"
  template_quality = "SD"

# HD Quality Group (replaces SD)
[[media.movies]]
name = "Movies_HD"
default_quality = "hdtv"
default_resolution = "720p"
naming = "{{.Dbmovie.Title}} ({{.Dbmovie.Year}})/{{.Dbmovie.Title}} ({{.Dbmovie.Year}}) [{{.Source.Resolution}} {{.Source.Quality}} {{.Source.Codec}}]"
template_quality = "HD"
template_scheduler = "Aggressive"
metadata_language = "en"
metadata_title_languages = ["US", "UK"]
structure = true
search_missing_incremental = 20
search_upgrade_incremental = 20

  [[media.movies.data]]
  template_path = "movies_hd"

  [[media.movies.lists]]
  name = "HD_Priority"
  enabled = true
  add_found = false
  template_list = "Trakt_Popular"
  template_quality = "HD"
  replace_template_lists = ["SD_Watchlist"]  # Upgrade from SD

  [[media.movies.notification]]
  template_notification = "pushover"
  event = "upgraded_data"
  title = "Movie Upgraded: {{.Title}}"
  message = "Upgraded to {{.Source.Resolution}} {{.Source.Quality}}"
  replaced_prefix = "[REPLACED] "
```

### Anime Series with Custom Settings

```toml
[[media.series]]
name = "Anime"
default_quality = "hdtv"
default_resolution = "720p"
naming = "{{.Dbserie.Seriename}}/{{.Dbserie.Seriename}} - {{printf \"%02d\" .DbserieEpisode.Episode}} [{{.Source.Resolution}}]"
template_quality = "Anime_Quality"
template_scheduler = "Default"
metadata_language = "ja"
metadata_title_languages = ["JP", "US"]
structure = true
search_missing_incremental = 30
search_upgrade_incremental = 10

  [[media.series.data]]
  template_path = "anime"
  add_found = true
  add_found_list = "Anime_Discovered"

  [[media.series.data_import]]
  template_path = "anime_import"
  enable_unpacking = false

  [[media.series.lists]]
  name = "Anime_Seasonal"
  enabled = true
  add_found = true
  template_list = "Anime_Seasonal_RSS"
  template_quality = "Anime_Quality"

  [[media.series.lists]]
  name = "Anime_Discovered"
  enabled = true
  add_found = false
  template_list = ""  # Manual list (no external source)
  template_quality = "Anime_Quality"

  [[media.series.notification]]
  template_notification = "discord"
  event = "added_download"
  title = "New Anime Episode"
  message = "{{.Dbserie.Seriename}} - Episode {{.DbserieEpisode.Episode}}\n{{.Source.Resolution}} {{.Source.Quality}}"
```

## Tips

1. **Unique Names**: Keep media group names unique across movies and series
2. **Metadata Language**: Use English (`'en'`) for maximum metadata availability
3. **Structure Flag**: Set `structure = true` to enable automatic organization
4. **Incremental Limits**: Adjust search incremental values based on library size and API limits
5. **Multiple Notifications**: Configure different notifications for different events
6. **Quality Progression**: Use `replace_template_lists` for automatic quality upgrades
7. **Template Testing**: Test naming templates before deploying to production
8. **Zero-Padding**: Use `printf` for proper season/episode numbering (S01E01 vs S1E1)
9. **Empty Brackets**: System automatically removes empty brackets from final names
10. **Archive Support**: Enable `enable_unpacking` if you download compressed releases

## Common Workflows

### Simple Single-Quality Setup
- One movies group with one quality profile
- One series group with one quality profile
- Direct downloads without upgrades

### Multi-Language Setup
- Separate groups for each language (EN, DE, FR, etc.)
- Language-specific metadata and alternate titles
- Per-language quality profiles and indexers

### Quality Progression Workflow
- SD group for initial downloads
- HD group that replaces SD (`replace_template_lists`)
- 4K group that replaces HD
- Automatic upgrades via scheduler

### Family/Kids Workflow
- Separate groups for family content
- Genre filtering in lists
- Conservative quality settings to save bandwidth
- Notification to family members

### Discovered Content Workflow
- Enable `add_found` on data paths
- Automatic tracking of manually added files
- Quality upgrades for discovered content
- CSV logging for audit trail
