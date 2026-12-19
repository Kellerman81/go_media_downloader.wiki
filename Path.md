# Path Configuration

Paths define where media files are stored and how they should be processed. Paths are used for both media storage locations and import/download destinations.

## General Parameters

All paths require these parameters:

* **name**: Unique identifier for the path
* **path**: Absolute directory path for media storage
* **min_free_space_gb**: Reserve for the destination drive in GB. A positive value overrides the General setting for the path. Set it to `0` to inherit [General](General). The downloader checks the first library path of the group. The organizer checks the destination drive before cross-drive copies. Same-drive renames can continue.
* **storage_low_space_percent**: Free space in percent below which this folder gets a low-space **Storage alert** and incident (the storage check and the Storage Health page). Overrides `storage_low_space_percent` of [General](General), e.g. `2` for a big drive meant to stay nearly full (2 % of 20 TB is still 400 GB). `0` uses the General setting, `-1` switches the space alerts of this folder off (an unreachable folder is still reported). Default: `0`
* **storage_critical_space_percent**: The same for the critical alert; never above the folder's low limit. `0` uses the General setting, `-1` = never critical. Default: `0`

Use **Browse…** next to the Media Storage Directory (`path`), Presort Directory Path and Replaced Files Directory fields to select folders on the server; **Check Path** below the storage directory checks that the folder exists and is writable. Under File Permissions, select an owner, group, or public-access preset, or enter an octal mode in `set_chmod` and `set_chmod_folder`.

A path is used as a **library folder** (`data` of a media group), an **import folder** (`data_import`) or a **download folder** (`template_path_nzb` of a quality's indexer). The header of each path shows its uses as **Library**, **Import** and **Download** badges (hover for the groups and qualities). Every setting has badges for the uses it is read for, and **Folder use** shows only the settings of one use: a setting on a path used otherwise is ignored. A download path uses only its folder. The quality control settings (`check_runtime`, `delete_wrong_language`, `max_runtime_difference`, `delete_wrong_runtime`, `allowed_languages`, `detect_audio_language`, `audio_language_source`) count on both the import path and the library path the file goes to: a check is on when either path turns it on, and for `allowed_languages`, `max_runtime_difference` and `audio_language_source` the library path's value wins where both have one.

## File Extension Filters

Control which file types are processed and renamed.

**Replace with common extensions** replaces the entries in the selected extension list in the form. Review the list and save to apply it.

### Video Extensions

* **allowed_video_extensions**: Array of video file extensions to process and rename
  * Example: `['.avi', '.mkv', '.mp4', '.m4v', '.divx', '.mpg']`
* **allowed_video_extensions_no_rename**: Video files to copy but keep original names
  * Useful for already organized files

### Other Extensions

* **allowed_other_extensions**: Supplementary files to copy and rename (subtitles, NFO, etc.)
  * Example: `['.idx', '.sub', '.srt', '.nfo']`
* **allowed_other_extensions_no_rename**: Supplementary files to copy without renaming

### Audio Extensions (Music / Audiobooks)

* **allowed_audio_extensions**: Audio file extensions treated as main media files
  * Example: `['.mp3', '.flac', '.m4a', '.m4b', '.ogg', '.opus', '.wav', '.aac']`
* **allowed_audio_extensions_no_rename**: Audio files to copy but keep original names

### Book Extensions (Ebooks)

* **allowed_book_extensions**: Ebook file extensions treated as main media files
  * Example: `['.epub', '.pdf', '.mobi', '.azw', '.azw3', '.fb2', '.djvu']`
* **allowed_book_extensions_no_rename**: Book files to copy but keep original names
* **allowed_comic_extensions**: Comic files (main media files of comic groups). Default: empty (`.cbz`, `.cbr`, `.cb7`, `.pdf`, `.epub`)
* **allowed_comic_extensions_no_rename**: Comic files to copy but keep original names

## File Filtering

### Blocked Patterns

* **blocked**: Array of path/filename patterns to completely skip during scanning
  * Example: `["!old", "@Recycle", ".@__thumb", "sample"]`
  * Files matching these patterns are ignored entirely

### Disallowed Patterns

* **disallowed**: Array of patterns that prevent file organization but allow download
  * Example: `['codec.exe', 'setup.exe', '/codec/', 'password', 'cd1', 'cd2']`
  * Files are downloaded but not moved to organized location

### Automatic Cleanup

* **delete_disallowed**: Delete source folder if disallowed patterns are found (`true`/`false`)
  * **Warning**: Deletes the entire source folder!
  * Music and audiobooks: the album folder is deleted when its path or a file in it matches `disallowed`; the import folder itself never
* **delete_wrong_language**: Delete files with incorrect audio languages (`true`/`false`)
* **delete_wrong_runtime**: Delete files that fail runtime verification (`true`/`false`)
* **cleanup_size_mb**: Delete folders smaller than this size in MB
  * Applies to both source and target paths
  * Use to remove incomplete/sample files
  * `0` = don't delete based on size

## Size Requirements

### Search Size Limits (Source Path)

* **min_size**: Minimum release size in MB for indexer searches
  * Filters out samples and low-quality releases
  * `0` = no minimum
* **max_size**: Maximum release size in MB for indexer searches
  * Filters out bloated releases
  * `0` = no maximum

### Organization Size Limits (Target Path)

* **min_video_size**: Minimum video file size in MB for organization
  * Files smaller than this won't be organized
  * `0` = no minimum

## Runtime Verification

Verify that video file duration matches expected runtime from metadata.

* **check_runtime**: Enable runtime duration verification (`true`/`false`)
  * Uses ffprobe to check actual file duration
* **max_runtime_difference**: Maximum allowed difference in minutes
  * Example: `15` allows ±15 minutes from expected runtime
* **delete_wrong_runtime**: Delete files that fail runtime check (`true`/`false`)

**Note**: Runtime checking will skip multi-part releases (split into multiple files).

## Audio Language Filtering

Control which audio languages are acceptable.

* **allowed_languages**: Array of ISO 639-1/639-2 language codes
  * Example: `['eng', 'en', 'English', '']`
  * Include empty string `''` or `'und'` for files without language metadata (a track tagged `und` counts as untagged)
  * Uses ffprobe to detect audio tracks
* **delete_wrong_language**: Delete files without allowed audio languages (`true`/`false`)
* **detect_audio_language**: Identify audio tracks without a language tag (or tagged `und`) by listening, before the `allowed_languages` check (`true`/`false`, default `false`)
  * Needs `whisper_url` in `[general]` - see [Spoken Language Detection](General#spoken-language-detection-whisper) for the container and model to use
  * Only runs when `delete_wrong_language` is enabled and `allowed_languages` is set
  * With it enabled, `''` and `und` in `allowed_languages` only let a file through when its language really can't be determined; an untagged English track in a German-only path is rejected
* **audio_language_source**: What decides a track's language with `detect_audio_language` (default `tags`)
  * `tags`: the track's language tag counts; Whisper only listens to tracks without one (or tagged `und`). Fast, but a wrongly tagged track (tagged German, English spoken) passes
  * `whisper`: Whisper listens to every track and its result counts; the tag is only used when Whisper isn't sure or `whisper_url` can't be reached. Catches wrong tags, but sends three clips per track to Whisper
  * Audiobooks the same: the files' tags, or the book listened to first

### Audiobooks

The same settings check audiobooks: `allowed_languages` and `detect_audio_language` on the audiobook library path, `delete_wrong_language` on the import path. Unlike movies, the check also runs without `delete_wrong_language` when the import has `move_unprocessed` set.

* The check runs after a book has been matched, before it is tagged and moved
* The language tag of a file from the middle of the book is used if it has one
* Otherwise, with `detect_audio_language`, Whisper listens:
  * a single file (m4b): three clips at 25/50/70 % of its runtime
  * several files: one clip from the middle of each of three files spread over the book (chapter files are often too short for three clips each)
* **Wrong language:**
  * with `delete_wrong_language`: the book's audio files are deleted, and the rest of the folder goes to `move_unprocessed` under `wrong_language`
  * without it, with `move_unprocessed`: the whole book, audio included, is moved to `move_unprocessed` under `wrong_language` for a manual check
* **Unknown language** (no tag, no `whisper_url`, Whisper unsure or unreachable): the book is **not** rejected. Audio files rarely carry a language tag, so treating unknown as wrong would delete every book whenever Whisper is unavailable. `''` in `allowed_languages` is therefore not needed for audiobooks

## Quality Upgrade Control

Manage how quality upgrades are handled.

* **upgrade**: Upgrade searches for the media of this path (`true`/`false`). It counts on a media group's first data path (its library), like `upgrade_scan_interval`: `false` there switches the group's scheduled upgrade searches off (logged). New paths get `true`
  * When `true`, old files are removed when higher quality is imported
  * When `false`, keeps all versions
* **replace_lower**: Automatically replace existing files with higher quality versions (`true`/`false`)
  * When `true`, better quality releases replace lower quality existing files based on the quality profile
  * When `false`, duplicate files are kept or rejected based on other settings
  * Default: `false`
* **upgrade_scan_interval**: Days between upgrade searches per media item
  * Prevents excessive searching
  * `0` = check every time
* **missing_scan_interval**: Days between missing file searches per media item
  * Games: the days between searches of a wanted game (`0`: every 12 hours)
* **missing_scan_release_date_pre**: Days before/after release date to start searching
  * `0` = search immediately for all
  * Positive value = start X days before release
  * Prevents searching for unreleased media

## Presort/Staging Directory

Two-stage file organization for manual review before final placement.

* **use_presort**: Enable presort staging directory (`true`/`false`)
  * **Important**: Set `upgrade = false` when using presort!
* **presort_folder_path**: Absolute path to staging directory
  * Files are organized here first
  * Manually review and approve before final move
  * Prevents accidental overwrites

## Replaced File Archiving

Move replaced files to archive instead of deleting.

* **move_replaced**: Archive replaced files instead of deleting (`true`/`false`)
* **move_replaced_target_path**: Absolute path to archive directory
  * Replaced files are moved here with original structure
  * Useful for keeping backups of upgraded files

## File Permissions (Unix/Linux)

* **set_chmod**: File permissions in octal format (default: `0777`)
  * Example: `0644` for rw-r--r--
* **set_chmod_folder**: Directory permissions in octal format (default: `0777`)
  * Example: `0755` for rwxr-xr-x
* Both apply to organized media of every type, to imported games (files and new folders) and to uploaded pictures (Photos upload, PhotoSync, gallery uploads: the permissions of the library or upload folder the file goes to). Unset, games keep `0755` folders and pictures `0644` files.

## Example Configurations

### Basic Movie Path

```toml
[[paths]]
name = "movies_hd"
path = "/media/movies"
allowed_video_extensions = ['.mkv', '.mp4', '.avi', '.m4v']
allowed_other_extensions = ['.srt', '.sub', '.idx']
allowed_video_extensions_no_rename = []
allowed_other_extensions_no_rename = []
allowed_audio_extensions = []
allowed_audio_extensions_no_rename = []
allowed_book_extensions = []
allowed_book_extensions_no_rename = []
blocked = ["!old", "@Recycle", ".@__thumb", "sample"]
disallowed = ['codec.exe', 'setup.exe', '/codec/', 'password', 'cd1', 'cd2']
delete_disallowed = false
delete_wrong_language = false
delete_wrong_runtime = false
min_size = 500            # 500 MB minimum for searches
max_size = 15000          # 15 GB maximum for searches
min_video_size = 500      # 500 MB minimum for organization
upgrade = true
replace_lower = false
cleanup_size_mb = 100
allowed_languages = ['eng', 'en', 'English', '']
check_runtime = true
max_runtime_difference = 15
upgrade_scan_interval = 7
missing_scan_interval = 1
missing_scan_release_date_pre = 5
move_replaced = false
move_replaced_target_path = ""
use_presort = false
presort_folder_path = ""
set_chmod = 0644
set_chmod_folder = 0755
```

### Series Path with Language Filtering

```toml
[[paths]]
name = "series_en"
path = "/media/tv"
allowed_video_extensions = ['.mkv', '.mp4']
allowed_other_extensions = ['.srt']
allowed_video_extensions_no_rename = []
allowed_other_extensions_no_rename = []
blocked = ["!old", "sample", ".nzb"]
disallowed = ['cd1', 'cd2', 'password']
delete_disallowed = false
delete_wrong_language = true  # Delete non-English releases
delete_wrong_runtime = false
min_size = 100
max_size = 5000
min_video_size = 100
upgrade = true
cleanup_size_mb = 50
allowed_languages = ['eng', 'en', 'English', '']  # English only
check_runtime = true
max_runtime_difference = 10
upgrade_scan_interval = 14
missing_scan_interval = 1
missing_scan_release_date_pre = 0
move_replaced = true
move_replaced_target_path = "/media/tv_archive"
use_presort = false
presort_folder_path = ""
```

### Import Path with Presort

```toml
[[paths]]
name = "movies_import"
path = "/downloads/movies"
allowed_video_extensions = ['.mkv', '.mp4', '.avi']
allowed_other_extensions = ['.srt', '.nfo']
allowed_video_extensions_no_rename = []
allowed_other_extensions_no_rename = []
blocked = ["sample", "trailer"]
disallowed = ['codec', 'setup']
delete_disallowed = true  # Clean up bad downloads
delete_wrong_language = false
delete_wrong_runtime = false
min_size = 0
max_size = 0
min_video_size = 300
upgrade = false           # Don't auto-upgrade with presort
cleanup_size_mb = 25      # Remove tiny files
allowed_languages = ['eng', 'ger', 'deu', 'German', 'English', '']
check_runtime = true
max_runtime_difference = 20
upgrade_scan_interval = 0
missing_scan_interval = 0
missing_scan_release_date_pre = 0
move_replaced = false
move_replaced_target_path = ""
use_presort = true        # Enable manual review
presort_folder_path = "/media/movies_presort"
```

### Strict Quality Path

```toml
[[paths]]
name = "4k_movies"
path = "/media/movies_4k"
allowed_video_extensions = ['.mkv', '.mp4']  # High quality formats only
allowed_other_extensions = ['.srt']
allowed_video_extensions_no_rename = []
allowed_other_extensions_no_rename = []
blocked = ["!old", "sample"]
disallowed = ['cam', 'ts', 'screener', 'r5']  # Block low quality sources
delete_disallowed = true  # Remove low quality automatically
delete_wrong_language = true
delete_wrong_runtime = true
min_size = 10000          # 10 GB minimum (4K quality)
max_size = 80000          # 80 GB maximum
min_video_size = 10000
upgrade = true
cleanup_size_mb = 100
allowed_languages = ['eng', 'en', 'English', '']
check_runtime = true
max_runtime_difference = 10  # Strict runtime checking
upgrade_scan_interval = 30    # Check monthly for upgrades
missing_scan_interval = 7
missing_scan_release_date_pre = 14
move_replaced = true
move_replaced_target_path = "/media/movies_4k_archive"
use_presort = false
presort_folder_path = ""
```

### Music / Audiobook Path

```toml
[[paths]]
name = "music"
path = "/media/music"
allowed_video_extensions = []
allowed_other_extensions = []
allowed_audio_extensions = ['.mp3', '.flac', '.m4a', '.m4b', '.ogg', '.opus']
allowed_audio_extensions_no_rename = []
allowed_book_extensions = []
allowed_book_extensions_no_rename = []
blocked = ["sample", "@Recycle"]
disallowed = []
delete_disallowed = false
delete_wrong_language = false
delete_wrong_runtime = false
min_size = 0
max_size = 0
min_video_size = 0
upgrade = true
replace_lower = false
cleanup_size_mb = 0
allowed_languages = []
check_runtime = false
max_runtime_difference = 0
upgrade_scan_interval = 0
missing_scan_interval = 1
missing_scan_release_date_pre = 0
move_replaced = false
move_replaced_target_path = ""
use_presort = false
presort_folder_path = ""
```

### Ebook Path

```toml
[[paths]]
name = "ebooks"
path = "/media/books"
allowed_video_extensions = []
allowed_other_extensions = []
allowed_audio_extensions = []
allowed_audio_extensions_no_rename = []
allowed_book_extensions = ['.epub', '.pdf', '.mobi', '.azw3']
allowed_book_extensions_no_rename = []
blocked = ["sample", "@Recycle"]
disallowed = []
delete_disallowed = false
delete_wrong_language = false
delete_wrong_runtime = false
min_size = 0
max_size = 0
min_video_size = 0
upgrade = false
replace_lower = false
cleanup_size_mb = 0
allowed_languages = []
check_runtime = false
max_runtime_difference = 0
upgrade_scan_interval = 0
missing_scan_interval = 1
missing_scan_release_date_pre = 0
move_replaced = false
move_replaced_target_path = ""
use_presort = false
presort_folder_path = ""
```

## Linking Paths to Media Groups

Paths are linked through media group and quality configurations:

```toml
# In media group
[[media.movies.data]]
template_path = "movies_hd"  # Links to path by name

[[media.movies.data_import]]
template_path = "movies_import"  # Import/download destination

# In quality template
[[quality.indexers]]
template_indexer = "nzbgeek"
template_path_nzb = "movies_nzb"  # Folder for drone (file) downloads from this indexer
```

## Tips

1. **Start Permissive**: Begin with loose filters and tighten based on experience
2. **Test Presort**: Use presort for high-value collections to prevent mistakes
3. **Language Detection**: Include empty string `''` in allowed_languages for files without tags
4. **Size Limits**: Set realistic minimums to filter samples, reasonable maximums to avoid bloat
5. **Runtime Checking**: Useful for quality control but may reject valid multi-part releases
6. **Archive Replaced**: Enable `move_replaced` to keep history of upgrades
7. **Cleanup Size**: Set `cleanup_size_mb` high enough to not delete valid content
8. **Upgrade Intervals**: Balance freshness vs server load with scan intervals
9. **Permissions**: On shared systems, use appropriate chmod values
10. **Blocked vs Disallowed**: Use `blocked` to skip entirely, `disallowed` to download but not organize

## Common Patterns

### Disallowed Patterns

Block common problematic content:
```toml
disallowed = [
  'codec.exe', 'setup.exe', 'install.exe',  # Executables
  '/codec/', '\codec\', '/crack/', '/keygen/',  # Suspicious folders
  'password', 'pass.txt',  # Password files
  'cd1', 'cd2', 'part1', 'part2',  # Multi-part (if not wanted)
  'If_you_get_error', 'READ_ME'  # Spam files
]
```

### Blocked Patterns

Skip temporary/system files:
```toml
blocked = [
  "!old", "!backup",  # Archive folders
  "@Recycle", "@eaDir",  # Recycle bins
  ".@__thumb", ".AppleDouble", ".DS_Store",  # System files
  "sample", "trailer", "extras",  # Unwanted content
  ".nzb", ".torrent"  # Source files
]
```

### Language Codes

Common language configurations:
```toml
# English only
allowed_languages = ['eng', 'en', 'English', '']

# English and German
allowed_languages = ['eng', 'en', 'English', 'ger', 'deu', 'German', 'Deutsch', '']

# Multiple languages
allowed_languages = ['eng', 'en', 'fre', 'fr', 'spa', 'es', 'ita', 'it', '']
```
