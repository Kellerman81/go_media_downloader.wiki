# Quality Configuration

Quality profiles define what video quality, resolution, codec, and audio formats are acceptable for your media. Each profile can have multiple indexers with custom priority rules. For music and audiobook media types, additional audio-specific filtering options are available.

## General Parameters

All quality profiles require these parameters:

* **name**: Unique identifier for the quality profile

### Games

* **wanted_system**: Game systems wanted games may be added for, for the [[media.games]] groups using this profile (see [Games](Games#wanted-games)). The Add game dialog offers only these systems, and wanted games of other systems aren't searched. Use the system ids of the ROM folders: `nes`, `snes`, `n64`, `gb`, `gbc`, `gba`, `nds`, `psx`, `segaMD`, `segaMS`, `segaGG`, `segaCD`, `sega32x`, `segaSaturn`, `atari2600`, `lynx`, `pce`, `arcade`, `dos`, `windows`, … Empty: all systems. Example: `['snes', 'gba', 'psx', 'dos']`

## Quality Filtering Parameters

### Resolution Filtering

* **wanted_resolution**: Array of acceptable video resolutions
  * Empty array = allow all resolutions
  * Common values: `['2160p', '1080p', '720p', '576p', '480p']`
  * Example: `['2160p', '1080p']` for UHD and Full HD only

### Quality Level Filtering

* **wanted_quality**: Array of acceptable source quality types
  * Empty array = allow all quality levels
  * Common values: `['BluRay', 'WEB-DL', 'WEBRip', 'HDTV', 'DVD', 'SDTV']`
  * Example: `['BluRay', 'WEB-DL']` for highest quality sources only

### Audio Codec Filtering

* **wanted_audio**: Array of acceptable audio codecs
  * Empty array = allow all audio formats
  * Common values: `['DTS', 'AC3', 'AAC', 'FLAC', 'TrueHD', 'Atmos']`
  * Example: `['DTS', 'TrueHD', 'Atmos']` for high-quality audio only
  * Recommended: Leave empty to avoid skipping many releases

### Video Codec Filtering

* **wanted_codec**: Array of acceptable video codecs
  * Empty array = allow all video codecs
  * Common values: `['x264', 'x265', 'H.264', 'H.265', 'HEVC', 'AV1']`
  * Example: `['x265', 'HEVC']` for modern efficient encoding only
  * Recommended: Leave empty to avoid skipping many releases

## Upgrade/Cutoff Settings

Control when to stop searching for quality upgrades.

* **cutoff_resolution**: Resolution at which to stop searching for upgrades
  * Must be one of the resolutions listed in `wanted_resolution`
  * Set to highest quality to prevent excessive upgrading
  * Example: `'2160p'` to stop upgrading once 4K is achieved
  * **Must be set with `cutoff_quality`**

* **cutoff_quality**: Quality level at which to stop searching for upgrades
  * Must be one of the qualities listed in `wanted_quality`
  * Example: `'BluRay'` to stop upgrading once Blu-ray quality is achieved
  * **Must be set with `cutoff_resolution`**

## Search Behavior Options

Control how searches are performed for missing media.

### Title-Based Searching

* **search_for_title_if_empty**: Enable title-based searching when ID-based search yields no results (`true`/`false`). Also decides about indexers that can't search by ID at all (their caps list no `imdbid`/`tvdbid`, e.g. Jackett): with it their titles are searched, without it (and without `search_for_alternate_title_if_empty`) they are skipped.
  * Requires `backup_search_for_title = true`
  * Default: `false`

* **backup_search_for_title**: Enable title-based searches as backup to ID-based searches (`true`/`false`)
  * Music, audiobooks, books and comics are searched by title only: without it, their searches send no title query (only alternate titles)
  * Provides broader search coverage
  * May increase false positives
  * Default: `false`

### Alternate Title Searching

* **search_for_alternate_title_if_empty**: Enable alternate title searching when ID-based search yields no results (`true`/`false`)
  * Requires `backup_search_for_alternate_title = true`
  * Movies and series (searched by ID): when the ID search finds nothing and `search_for_title_if_empty` is off, only the alternate titles are searched (with `search_for_title_if_empty` both)
  * Useful for regional/translated titles
  * Default: `false`

* **backup_search_for_alternate_title**: Enable alternate title searches as backup (`true`/`false`)
  * Uses foreign language titles and aliases
  * Default: `false`

### Search Optimization

* **exclude_year_from_title_search**: Exclude release year from title-based searches (`true`/`false`)
  * Movies: title searches send `Title Year` (e.g. `1917 2019`); with this on, only the title. Other media types never add a year
  * Useful when indexers have inconsistent year information
  * May increase matches but also increases false matches
  * Default: `false`

* **check_until_first_found**: Stop searching after finding the first acceptable release (`true`/`false`)
  * When `true`: speeds up searches but may miss better quality
  * When `false`: all indexers searched to find best release (indexers queried in order)
  * Default: `false`

## Title/Year Verification

Verify that releases match expected metadata.

### Title Checking

* **check_title**: Verify that release titles match the expected media title (`true`/`false`)
  * Helps prevent wrong downloads
  * Recommended: `true`
  * Default: `false`

* **check_title_on_id_search**: Verify release titles even when searching by IMDB/TVDB ID (`true`/`false`)
  * Both ID and title must match for acceptance
  * More strict than `check_title` alone
  * Default: `false`

### Year Checking

* **check_year**: Verify that release years match the expected media year (`true`/`false`)
  * Prevents downloading releases from wrong years
  * Recommended: `true`
  * Default: `false`

* **check_year1**: Verify year with ±1 year tolerance (`true`/`false`)
  * More flexible for regional release date variations
  * Recommended: Consider enabling for flexibility
  * Default: `false`

## Title Cleaning for Search

Remove unwanted prefixes or suffixes from titles before searching.

* **title_strip_suffix_for_search**: Array of suffixes to remove from titles before searching
  * Examples: Year ranges, edition markers, format indicators
  * Empty array = search with original titles
  * Applies to title searches and title checks
  * Example: `['dc', 'repack', 'unrated', 'directors cut', 'THEATRICAL']`

* **title_strip_prefix_for_search**: Array of prefixes to remove from titles before searching
  * Examples: Uploader tags, articles
  * Empty array = search with original titles
  * Applies to title searches and title checks
  * Example: `['Uploader.presents', 'Uploader presents']`

## Priority Settings

Control which quality characteristics affect automatic release ranking.

* **use_for_priority_resolution**: Include video resolution in priority calculations (`true`/`false`)
  * Helps automatically prefer 4K over 1080p, etc.
  * Recommended: `true`
  * Default: `false`

* **use_for_priority_quality**: Include source quality in priority calculations (`true`/`false`)
  * Helps prefer BluRay over WEB-DL, WEB-DL over HDTV, etc.
  * Recommended: `true`
  * Default: `false`

* **use_for_priority_audio**: Include audio codec quality in priority calculations (`true`/`false`)
  * Helps prefer DTS, TrueHD, Atmos over basic codecs
  * Recommended: `false` (unless audio quality critical)
  * Default: `false`

* **use_for_priority_codec**: Include video codec efficiency in priority calculations (`true`/`false`)
  * May give preference to modern codecs (x265, HEVC, AV1)
  * Recommended: `false` (unless codec efficiency important)
  * Default: `false`

* **use_for_priority_other**: Include release metadata in priority calculations (`true`/`false`)
  * Affects REPACK, PROPER, EXTENDED, UNCUT releases
  * Helps prefer corrected releases and special editions
  * Recommended: `false` (unless enhanced versions wanted)
  * Default: `false`

* **use_for_priority_min_difference**: Minimum priority score difference required to trigger upgrade
  * Higher values = more selective upgrades, lower values = more aggressive
  * Typical values: `0-50` (0 = any improvement, 20 = significant improvement only)
  * Default: `0`

## Music / Audiobook Quality Settings

These settings apply to music and audiobook media types and control audio format filtering and priority.

### Audio Format Filtering

* **wanted_audio_formats**: Array of accepted audio formats for music/audiobooks
  * Use the Wanted Audio Formats dropdowns in Quality Preferences to select formats.
  * Empty array = allow all formats
  * Common values: `['flac', 'alac', 'wav', 'mp3', 'aac', 'ogg', 'opus', 'm4a', 'm4b']`
  * Example: `['flac', 'mp3']` to accept only FLAC and MP3

* **min_audio_bitrate**: Minimum audio bitrate in kbps to accept (`0` = no minimum). Music and audiobook releases naming a lower bitrate (`192kbps`) are rejected; releases naming none and lossless ones pass
  * Releases below this bitrate are rejected
  * Typical values: `128`, `192`, `256`, `320` for lossy; `0` for lossless (bitrate varies)
  * Default: `0`

* **delay_minutes**: Releases younger than this (publish date) are passed over until a later search - time for a fresh post to reach every Usenet server. Default: `0`
* **prefer_protocol**: `usenet` or `torrent` - when an item has acceptable releases of both, the preferred protocol is taken first, even with a lower priority; if all of them fail, the others are tried. Empty: no preference (default)
* **prefer_protocol_wait_hours**: With `prefer_protocol`: a release of the other protocol is only taken once the oldest such release of the item is this many hours old and no preferred one turned up; `0` takes it at once. Default: `0`

**Usenet and torrents with different clients:** in the quality's `[[quality.indexers]]`, give every indexer the download client of its protocol (`template_downloader`), e.g. the Usenet indexers SABnzbd or NZBGet and the torrent indexers qBittorrent. A release only goes to a client of its protocol: if its indexer's entry points to the wrong kind of client, the download is refused and the next release tried; when an indexer has no usable entry, the first entry with a fitting client is used. The **Config Check** lists entries that don't fit.

* **wait_for_cutoff_hours**: While the best acceptable release of an item is below the cutoff, the download waits until the oldest acceptable release is this many hours old, then takes the best one found; a release reaching the cutoff is downloaded at once. Default: `0`
* **min_seeders**: Torrent releases (torznab) reporting fewer seeders are rejected. Default: `0`
* **check_nzb_contents**: Before a Usenet release is sent, its NZB is read: a release without a size gets the NZB's (and must fit the path's size limits), a release containing a file of `blocked_release_files` is rejected and the next best one tried. Default: `false`
* **blocked_release_files**: Extensions that mark a fake release (`check_nzb_contents`). Default (empty): `.exe .lnk .scr .bat .cmd .vbs .js .msi .com .pif`
* **wait_for_home_release**: Movies: the scheduled missing search starts `home_release_days_before` days before the earliest digital or disc release (TMDB, filled when a movie is added or refreshed); a movie without those dates waits `theatrical_to_home_days` after its cinema release (0: no wait). RSS and manual searches aren't held back. Default: `false`
* **home_release_days_before**, **theatrical_to_home_days**: see above. Defaults: `0`
* **prefer_lossless**: Lossless releases (by their audio format, else FLAC, ALAC, WAV, APE, DSD or "lossless" in the name) get +50 priority, above every lossy release (`true`/`false`)
  * When `true`, FLAC/ALAC/WAV releases rank higher than MP3/AAC/OGG
  * Recommended: `true` for audiophile music libraries
  * Default: `false`

### Audio Priority Settings

* **use_for_priority_audio_format**: Include audio format (lossless vs lossy) in priority calculations (`true`/`false`)
  * When `true`, lossless formats (FLAC, ALAC, WAV) receive higher priority scores than lossy (MP3, AAC, OGG)
  * Recommended: `true` for music, where format quality matters
  * Default: `false`

* **use_for_priority_audio_bitrate**: Include audio bitrate in priority calculations (`true`/`false`)
  * When `true`, higher bitrates (320 kbps) rank above lower bitrates (128 kbps)
  * Useful when lossless is not available or file size is a concern
  * Recommended: `true` for music if not prioritising lossless exclusively
  * Default: `false`

## Quality Reordering System

Custom priority reordering rules for specific quality characteristics. Use this to override default priority calculations.

The **Quality Priorities** page of the web interface (`/admin/quality-priorities`) writes these rules for you: drag the entries of a profile into the order you want.

![Quality Priorities for a video profile](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/quality-priorities.png)

![Quality Priorities for a music profile](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/quality-priorities-music.png)

**General Advice:**
* Check `/api/quality/{name}/{config}` API endpoint for your effective priorities
* The qualities, their names, strings, regexes and default priorities are listed and edited on the **Qualities** page (Config Helpers → Qualities, see [Web](Web))

Quality reordering is configured as an array of reorder rules:

```toml
[[quality.reorder]]
name = "value"
type = "type"
new_priority = 100
```

### Reorder Single Quality

Assigns a new priority to a specific quality characteristic.

**Parameters:**
* **type**: Type of quality - one of `'resolution'`, `'quality'`, `'codec'`, `'audio'`
* **name**: Name of quality characteristic
  * For `type = "resolution"`: Single value like `'1080p'`, `'2160p'`, `'720p'`
  * For `type = "quality"`: Single value like `'BluRay'`, `'WEB-DL'`, `'HDTV'`
  * For `type = "codec"`: Single value like `'x265'`, `'HEVC'`, `'x264'`
  * For `type = "audio"`: Single value like `'DTS'`, `'AC3'`, `'AAC'`
  * Check database or SQL file for all possibilities
* **new_priority**: Custom priority value to assign (higher = higher priority)

**Example:**
```toml
[[quality.reorder]]
type = "resolution"
name = "1080p"
new_priority = 5400
```

### Reorder Quality Group (Position-Based)

Assigns a new priority multiplier to all qualities of a type.

**Parameters:**
* **type**: Static value: `'position'`
* **name**: Name of quality category to modify - one of `'resolution'`, `'quality'`, `'codec'`, or `'audio'`
* **new_priority**: Multiplier for the whole category - all priorities will be multiplied by this number

**Example:**
```toml
[[quality.reorder]]
type = "position"
name = "quality"
new_priority = 11
```

### Reorder Quality Combination

Assigns a new priority to a combination of resolution and quality.

**Parameters:**
* **type**: Static value: `'combined_res_qual'`
* **name**: Name of resolution and quality to modify separated by a comma (exactly one comma required)
  * Format: `'resolution,quality'`
  * Example: `'480p,bluray'`
  * Check database or SQL file for possibilities
* **new_priority**: Priority of the combination

**Example:**
```toml
[[quality.reorder]]
type = "combined_res_qual"
name = "480p,bluray"
new_priority = 110000000
```

## Quality Indexer Configuration

Each quality profile can have multiple indexers with custom settings. Indexers are queried in order, allowing you to define priority.

```toml
[[quality.indexers]]
template_indexer = "indexer_name"
template_downloader = "downloader_name"
# ... other settings ...
```

### Template References

* **template_indexer**: Indexer template name
  * Must match the `name` field of an indexers configuration
  * Controls API connection, authentication, search capabilities, rate limiting
  * Example: `'nzbgeek-hd'`

* **template_downloader**: Downloader template name
  * Must match the `name` field of a downloader configuration
  * Controls download client connection, authentication, categories
  * **Make sure to use the correct downloader type** - no torrent downloader for NZBs
  * Example: `'sabnzbd-movies'`

* **template_regex**: Regex template name
  * Must match the `name` field of a regex configuration
  * Controls release filtering patterns, group filtering, quality validation
  * Leave empty to disable regex filtering
  * Example: `'anime-regex'`

* **template_path_nzb**: NZB/torrent storage path template
  * Must match the `name` field of a paths configuration
  * Controls directory storage, file naming, cleanup policies
  * Used for drone downloader (also applies to torrents)
  * Example: `'nzb-storage'`

### Download Configuration

* **category_downloader**: Download category assignment
  * Specifies which category the download client should use
  * Common categories: `'Movies'`, `'TV'`, `'Anime'`, `'HD'`, `'4K'`, `'SD'`
  * Must match categories configured in download client
  * If a drone downloader is used, a subfolder will be created
  * Leave empty for download client's default category
  * Example: `'Movies'`

* **additional_query_params**: Additional URL parameters for indexer searches
  * Customization of indexer-specific search options
  * Will be added to the API URL
  * Format: `'&param1=value1&param2=value2'` (include leading &)
  * Examples:
    * `'&extended=1'` for extended search
    * `'&maxsize=6291456000'` for 6GB size limit (6 * 1024 * 1024 * 1024 bytes)
    * `'&minage=0&maxage=365'` for age limits in days
    * `'&season=complete'` for season pack preferences
  * Example: `'&extended=1&maxsize=5368709120'` for extended search with 5GB limit

### Which searches use the indexer

* **search_mode**: `all` (default; also empty), `manual`, `automatic` or `off` (Configuration → Quality: *Used By*)
  * `all`: every search
  * `manual`: only searches you start: the Search buttons of the web pages (Library, Search page, episodes), the REST API, and **Run now** in Job Management or on the Scheduler page. The scheduled searches (missing, upgrade, RSS, RSS seasons) skip it. Use it for an indexer with few API calls a day, or one you only want for a title the others don't find.
  * `automatic`: only the scheduled searches
  * `off`: no search uses it here (other quality profiles can still use the indexer)
  * The indexer itself must still be enabled (`enabled` of the indexer; for RSS also `rss_enabled`).
  * The card title of the entry shows the mode when it isn't `all`, e.g. *NZBgeek → SABnzbd (manual only)*.

### Quality/Indexer-Specific Filters

* **skip_empty_size**: Skip releases with empty size information (`true`/`false`)
  * When `true`: releases without size information are ignored
  * When `false`: releases with missing size are processed
  * Recommended: `true` for Usenet indexers, `false` for torrent trackers
  * Default: `false`

* **history_check_title**: Enable title-based duplicate checking (`true`/`false`)
  * When `false`: system checks if the download URL was already downloaded
  * When `true`: also checks for the release name
  * Helps prevent re-downloading same content from different URLs
  * May be helpful if you use multiple indexers
  * May increase processing time but improves duplicate detection
  * Default: `false`

* **categories_indexer**: Indexer categories to search
  * Comma-separated list (no spaces): `'2000,2010,2020'`
  * Only categories the indexer lists in its capabilities are sent; when it lists none of them, the indexer is skipped for this quality (see [Indexers](Indexers))
  * Common categories:
    * **Movies**: 2000 (Other), 2010 (Foreign), 2020 (SD), 2030 (HD), 2035 (HD-x265), 2040 (UHD), 2045 (3D), 2050 (BluRay), 2060 (WEB-DL)
    * **TV**: 5000 (Other), 5020 (Foreign), 5030 (SD), 5040 (HD), 5045 (UHD), 5050 (WEB-DL), 5060 (Sport), 5070 (Anime)
    * **Anime**: 5070 (TV), 2070 (Movies)
  * More categories = broader search but more API calls
  * Examples:
    * `'2030,2035,2040,2045'` for HD/UHD/3D movies
    * `'5040,5045,5050'` for HD/UHD TV shows

## Linking Quality Profiles to Media Groups

Quality profiles are linked to media groups in media configuration:

```toml
[[media]]
name = "movies_collection"
template_quality = "HD"  # Links to quality profile by name
# ... other media settings ...
```

You can also override quality per-list:

```toml
[[media.movies.lists]]
name = "High Priority List"
template_list = "Trakt_Popular"
template_quality = "4K"  # Override for this specific list
# ... other list settings ...
```

## Example Configurations

### Basic HD Quality Profile

```toml
[[quality]]
name = "HD"
wanted_resolution = ['480p', '720p', '1080p']
wanted_quality = ['hdtv', 'webdl', 'webrip', 'dvdrip', 'bluray']
wanted_codec = ['h264', 'h265']
wanted_audio = ['mp3', 'ac3']
cutoff_quality = 'bluray'
cutoff_resolution = '720p'
exclude_year_from_title_search = true
backup_search_for_title = true
backup_search_for_alternate_title = true
check_title = true
check_year = true
check_year1 = true
check_until_first_found = false
title_strip_suffix_for_search = [" dc", "repack", "unrated", "directors cut", "THEATRICAL"]
title_strip_prefix_for_search = ["Uploader.presents", "Uploader presents"]

  [[quality.reorder]]
  type = "resolution"
  name = "1080p"
  new_priority = 5400

  [[quality.reorder]]
  type = "position"
  name = "quality"
  new_priority = 11

  [[quality.reorder]]
  type = "combined_res_qual"
  name = "480p,bluray"
  new_priority = 110000000

  [[quality.indexers]]
  template_indexer = "nzbgeek"
  template_downloader = "en"
  template_regex = "en"
  template_path_nzb = "en movies nzb"
  category_downloader = "Movies"
  additional_query_params = "&extended=1&maxsize=6291456000"
  skip_empty_size = true
  history_check_title = true
  categories_indexer = "2030,2035,2040,2045"
```

### UHD 4K Quality Profile with Priority Reordering

```toml
[[quality]]
name = "4K"
wanted_resolution = ['2160p', '1080p']
wanted_quality = ['BluRay', 'WEB-DL']
wanted_audio = ['DTS', 'TrueHD', 'Atmos']
wanted_codec = ['x265', 'HEVC']
cutoff_resolution = '2160p'
cutoff_quality = 'BluRay'
search_for_title_if_empty = true
backup_search_for_title = true
backup_search_for_alternate_title = true
check_title = true
check_title_on_id_search = false
check_year = true
title_strip_suffix_for_search = ['(2020)', '(2021)', '- Extended Edition']
title_strip_prefix_for_search = ['The']
use_for_priority_resolution = true
use_for_priority_quality = true
use_for_priority_audio = true
use_for_priority_codec = false
use_for_priority_other = false
use_for_priority_min_difference = 20

  # Prefer x265 codec for space efficiency
  [[quality.reorder]]
  type = "codec"
  name = "x265"
  new_priority = 150

  # Prefer HEVC codec (same as x265)
  [[quality.reorder]]
  type = "codec"
  name = "HEVC"
  new_priority = 150

  # High priority for BluRay quality
  [[quality.reorder]]
  type = "quality"
  name = "BluRay"
  new_priority = 200

  # Primary indexer with strict filtering
  [[quality.indexers]]
  template_indexer = "nzbgeek-api"
  template_downloader = "sabnzbd-main"
  template_regex = "quality-filter"
  template_path_nzb = "nzb-storage"
  category_downloader = "movies-4k"
  additional_query_params = "&extended=1&maxsize=5368709120"
  skip_empty_size = true
  history_check_title = false
  categories_indexer = "2040,2050,2060"

  # Backup indexer for broader search
  [[quality.indexers]]
  template_indexer = "nzbindex-api"
  template_downloader = "sabnzbd-main"
  template_regex = "quality-filter"
  template_path_nzb = "nzb-storage"
  category_downloader = "movies-4k"
  skip_empty_size = false
  history_check_title = true
  categories_indexer = "2040,2050,2060"
```

### Anime Quality Profile

```toml
[[quality]]
name = "Anime"
wanted_resolution = ['1080p', '720p']
wanted_quality = ['BluRay', 'WEB-DL', 'HDTV']
wanted_audio = []  # Accept all audio
wanted_codec = []  # Accept all codecs
cutoff_resolution = '1080p'
cutoff_quality = 'BluRay'
search_for_title_if_empty = true
backup_search_for_title = true
backup_search_for_alternate_title = true
exclude_year_from_title_search = true  # Anime titles vary widely
check_title = false  # Anime titles vary widely
check_year = false   # Anime release dates inconsistent
use_for_priority_resolution = true
use_for_priority_quality = true
use_for_priority_min_difference = 5

  # Prefer 720p for anime (smaller files, good quality)
  [[quality.reorder]]
  type = "resolution"
  name = "720p"
  new_priority = 120

  [[quality.indexers]]
  template_indexer = "nyaa"
  template_downloader = "qbittorrent"
  template_regex = "anime_filter"
  template_path_nzb = ""
  category_downloader = "anime"
  skip_empty_size = false
  categories_indexer = "5070"
```

### Multi-Indexer Quality Profile

```toml
[[quality]]
name = "Multi-HD"
wanted_resolution = ['1080p', '720p']
wanted_quality = ['BluRay', 'WEB-DL', 'HDTV']
wanted_audio = ['DTS', 'AC3', 'AAC']
wanted_codec = ['x264', 'x265']
cutoff_resolution = '1080p'
cutoff_quality = 'BluRay'
search_for_title_if_empty = true
backup_search_for_title = true
check_title = true
check_year = true
use_for_priority_resolution = true
use_for_priority_quality = true
use_for_priority_min_difference = 15

  # Premium indexer with strict settings (queried first)
  [[quality.indexers]]
  template_indexer = "nzbgeek"
  template_downloader = "sabnzbd"
  template_regex = "strict_filter"
  template_path_nzb = "nzb-storage"
  category_downloader = "movies-hd"
  additional_query_params = "&extended=1"
  skip_empty_size = true
  history_check_title = true
  categories_indexer = "2030,2050,2060"

  # Alternative indexer (queried second)
  [[quality.indexers]]
  template_indexer = "nzbfinder"
  template_downloader = "sabnzbd"
  template_regex = "english_only"
  template_path_nzb = "nzb-storage"
  category_downloader = "movies-hd"
  skip_empty_size = true
  categories_indexer = "2030,2050"

  # Torrent fallback (queried last)
  [[quality.indexers]]
  template_indexer = "jackett-torrent"
  template_downloader = "qbittorrent"
  template_regex = "english_only"
  template_path_nzb = ""
  category_downloader = "movies"
  skip_empty_size = false
  categories_indexer = "2030,2040"
```

### Music / Audiobook Quality Profile

```toml
[[quality]]
name = "Music_Lossless"
wanted_resolution = []       # Not used for audio
wanted_quality = []          # Not used for audio
wanted_audio = []            # Not used for audio (use wanted_audio_formats instead)
wanted_codec = []            # Not used for audio
wanted_audio_formats = ['flac', 'alac', 'mp3']
min_audio_bitrate = 192      # Reject anything below 192 kbps
prefer_lossless = true
use_for_priority_audio_format = true
use_for_priority_audio_bitrate = true
use_for_priority_min_difference = 10
backup_search_for_title = true
backup_search_for_alternate_title = true
check_title = true

  [[quality.indexers]]
  template_indexer = "music-indexer"
  template_downloader = "sabnzbd"
  template_regex = ""
  category_downloader = "Music"
  skip_empty_size = false
  categories_indexer = "3000,3010,3030,3040"
```

## Tips

1. **Start Conservative**: Begin with restrictive filters, loosen as needed
2. **Test Priorities**: Use API endpoint to check effective priorities before deploying
3. **Multiple Indexers**: Configure primary and fallback indexers for better coverage (queried in order)
4. **Category Mapping**: Match indexer categories to your desired content
5. **Size Limits**: Use `additional_query_params` to set reasonable size limits
6. **Title Checking**: Enable `check_title` to prevent wrong downloads (recommended: `true`)
7. **Backup Searches**: Enable title/alternate title backups for hard-to-find media
8. **Cutoff Settings**: Set both cutoff_resolution and cutoff_quality to prevent excessive upgrading
9. **Codec Preference**: Use reordering to prefer modern codecs like x265/HEVC
10. **History Checking**: Enable `history_check_title` if using multiple indexers to prevent re-downloads
11. **Leave Codec/Audio Empty**: Consider leaving wanted_codec and wanted_audio empty to avoid skipping many releases

## Testing Quality Profiles

Use the API to test quality priority calculations:

**Quality Priority Check:**
```
GET http://server:port/api/quality/{quality_name}/{media_group}?apikey=your_key
```

Example:
```
http://localhost:9090/api/quality/HD/movies?apikey=mysecure
```

This shows how releases are ranked and which ones would be selected based on your priority settings.

**Database Reference:**

Check `schema/db/000001_initialize.up.sql` at the end for:
* All quality names and their default priorities
* Resolution names and default priorities
* Codec names and default priorities
* Audio names and default priorities
