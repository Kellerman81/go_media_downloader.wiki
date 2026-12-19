# Media Group Configuration

Media groups define separate collections of movies or TV series with their own quality settings, paths, lists, and automation rules. You can create multiple groups for different purposes (e.g., English movies, German movies, anime series).

In the web interface: **Configuration → Media** (`/admin/config/media`).

![Media configuration](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/config-media.png)

Use the Media form dropdowns for `ignore_template_lists`, `replace_template_lists`, and `add_found_list`. Choices come from the lists in the same media group, including names entered in the current form. Select MusicBrainz values for `allowed_release_types` and `mb_media_formats` in the data and import settings. To set `move_unprocessed`, use **Browse…** to pick a folder on the server.

## General Parameters

All media groups require these core parameters:

* **name**: Unique identifier for this media group across all groups
* **subtitle_languages**: Movies and series: after a file was imported, a subtitle of each of these languages (ISO 639-1, e.g. `["en", "de"]`) that isn't beside it yet is downloaded from OpenSubtitles.com (`opensubtitles_api_key` in [General](General)). Default: `[]`
* **intro_video**: Full path of a video the player shows before each movie or episode of the group that starts from its beginning (not when resuming, casting or over AirPlay); **Skip intro** ends it. Use a format browsers play as it is (MP4 with H.264 and AAC). Several videos: `,` plays them one after another, `|` picks one of them at random each time (missing files are left out), e.g. `/intros/trailer1.mp4|/intros/trailer2.mp4,/intros/cinema.mp4` - a random trailer, then the cinema intro; **Skip intro** skips all of them. Default: empty (none)
* **display_name**: Name accounts see for the group on the Library, Photos and Games pages, in the Calendar and in the apps (Jellyfin, DLNA, …), e.g. `Filme (Deutsch)` instead of `movie_DE`; the admin pages keep the name. Default: empty (the name)
* **disable_download**, **disable_share**, **disable_file_delete**: switch downloading, share links and the Library's *Delete with the files* off for this group (movies, series, music, audiobooks, books, comics), for every account including admins. Downloads means the Library's Download buttons and menus, download share links and the downloads of the Jellyfin, Subsonic and Audiobookshelf apps; playing stays. An account without the download or share right (Users) can't use it in any group - the group switch can only take a right away. Removing entries from the lists keeps working without deleting files; existing share links keep working until they expire. Default: `false`
* **precache**: caches the *Precache Media Files* job builds ahead for this group instead of on demand (`covers`, `subs`, `sprites`, `photos`, `gamecovers`, `karaoke` - which ones depends on the group type). **Karaoke takes a lot of space:** it keeps an instrumental of every song of the group from the separation service (`karaoke_separation_url`), about as much space as the music itself. Set a retention for `karaoke` in `cache_keep_days` ([General](General)) so the ones not played are removed again; the configuration page shows this warning under the setting of music groups. Default: empty (on demand)
* **archive_path**: folder that [Stale Media](Web#stale-media) (Library Tasks) moves this group's entries to (movies, series, music, audiobooks). The entry's folder keeps its place below the group's data path. It may be on another disk or share: the files are copied, checked and then removed. Empty: Stale Media only offers delete. Default: empty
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
  * The Media form offers language and region codes in a dropdown.
  * Common codes: `['US', 'GB', 'DE', 'JP', 'FR', 'ES']` (IMDb and Trakt write the United Kingdom as `GB`; `UK` is read as `GB`)
  * **Important**: Alternate titles are shared across all groups using these codes
  * Example: `['US', 'GB']`

* **structure**: Enable automatic file organization and renaming after download (`true`/`false`)
  * When `true`: files are organized using the `naming` template
  * When `false`: files remain in download location
  * Default: `false`

* **search_missing_incremental**: Number of missing items to search per incremental scan
  * Limits API calls to indexers
  * Higher = faster completion but more API load
  * Example: `20`, `50`, `100`
  * Default: `20`

* **search_upgrade_incremental**: Number of items to check for upgrades per incremental scan (the incremental upgrade searches; the missing ones take `search_missing_incremental`). Default: `20`
  * Controls upgrade search batch size
  * Example: `20`, `50`, `100`
  * Default: `20`

* **audible_region**: Audible marketplace region for audiobook metadata lookups
  * Valid values: `us`, `uk`, `ca`, `au`, `de`, `fr`, `it`, `es`, `in`, `jp`
  * Default: `us`
  * Only relevant for audiobook media types

## Media Storage Paths (data)

Define where organized media files are stored. At least one data path is required.

**Parameters:**

* **template_path**: Path configuration template name
  * Must match the `name` field of a paths configuration
  * Example: `'movies_hd'`, `'series_storage'`

* **add_found**: Auto-add discovered media to wanted list (`true`/`false`)
  * When `true`: media found during filesystem scans is automatically tracked
  * Books not in the database yet are looked up on OpenLibrary by the title and author of the file name (`Author - Title.epub`) and added; comics on Comic Vine / AniList (see [Comics](Comics))
  * Default: `false`

* **add_found_list**: List name to add discoveries to (required if `add_found = true`)
  * Must match a list name in this media group's `lists` configuration
  * Example: `'Found_Movies'`

* **enable_unpacking**: Auto-unpack archives during organization (`true`/`false`)
  * Supported formats: RAR, ZIP, 7Z, TAR, TAR.GZ, TAR.BZ2, TAR.XZ, GZIP, BZIP2, XZ
  * Requires archive tools configured in general settings
  * Default: `false`

* **write_rename_log**: Write a `_rename_log.txt` into the target folder after organization (`true`/`false`)
  * Logs original and new filenames for all moved files (media, subtitles, NFOs, etc.)
  * Default: `false`

### Audio/Music/Audiobook Options (data)

* **embed_art**: Download and embed cover art into audio file tags during organization (`true`/`false`)
  * Fetches cover URL stored in the database and embeds it into MP3 (ID3v2 APIC), FLAC (picture block), or OGG files
  * Default: `false`

* **embed_lyrics**: Fetch and embed plain-text lyrics into audio file tags during organization (`true`/`false`)
  * Sources tried in order: LyricsOVH → LRCLIB (both free, no API key required)
  * Written to `USLT` frame (MP3) or `LYRICS` Vorbis comment (FLAC/OGG)
  * Lyrics are not stored in the database — re-fetched on each re-tag
  * Default: `false`

* **skip_series_track_match**: Disable chapter/track count matching for audiobooks that belong to a series (`true`/`false`)
  * Useful for series (e.g., Die drei Fragezeichen) where download file count differs from Audible chapter count
  * Default: `false`

* **allow_alternative_releases**: Search MusicBrainz for alternative releases when the DB edition does not match local files (`true`/`false`)
  * If no files are attached to the existing release it is replaced; otherwise a new release is added
  * Requires `add_found_list` to specify which list to add new releases to
  * Default: `false`

* **allowed_release_types**: Filter which MusicBrainz release types are added during artist/series discovery
  * If empty, all release types are allowed
  * Common values: `Album`, `Single`, `EP`, `Compilation`, `Broadcast`, `Other`
  * Example: `["Album", "Compilation"]`

* **mb_media_formats**: Restrict discovery to releases where all discs match these MusicBrainz medium format names
  * Empty list accepts all formats
  * Common values: `"CD"`, `"Vinyl"`, `"Digital Media"`, `"Cassette"`, `"Blu-ray"`
  * Example: `["CD"]` — only discover CD releases

* **allow_all_formats_when_structuring**: Skip the `mb_media_formats` filter when structuring already-downloaded files (`true`/`false`)
  * Allows Vinyl, Cassette, and other non-standard formats to be matched and imported during structuring
  * Default: `false`

* **discover_series_albums**: Discover and add other albums in the same MusicBrainz release group when a Various Artists album is imported (`true`/`false`)
  * Default: `false`

### Track Matching Tolerances (data)

These settings control how strictly audio track runtimes must match during import matching.

* **per_track_tolerance_seconds**: Runtime diff in seconds that receives no length penalty (default: `0` = beets defaults of 10 s grace / 30 s max)
  * When `per_track_tolerance_seconds_max` is also set: diffs between the two values get a graduated penalty; diffs above max are hard-rejected
  * When `per_track_tolerance_seconds_max` is `0`: acts as a hard cutoff

* **per_track_tolerance_seconds_max**: Hard runtime cutoff per track in seconds — pairs above this are excluded from matching (default: `0`)
  * Only effective when `per_track_tolerance_seconds` > 0

* **max_total_difference_seconds**: Maximum total runtime difference in seconds allowed during import matching (default: `0` = per-track tolerance × track count)

* **allow_missing_tracks**: Accept a release although some of its tracks have no local file (`true`/`false`)
  * Default: `false` (every track of the release must be present)
  * Local files without a track in the release need `allow_extra_tracks`

* **allow_extra_tracks**: Accept a release although some local files have no track in it, e.g. bonus tracks (`true`/`false`)
  * Default: `false` (every local file must match a track)

* **allow_count_mismatch_if_total_match**: Turn on `allow_missing_tracks` and `allow_extra_tracks` for a release when (`true`/`false`)
  * its artist and album (author and title for audiobooks) match the tags, track-count penalties left out (within `medium_rec_thresh`), and
  * the total local runtime matches the release's total within `max_total_difference_seconds`, or `per_track_tolerance_seconds` (default 3 s) × the release's track count
  * Useful for releases cut into a different number of files with the same content
  * Default: `false`

* **replace_embedded_chapters**: For an audiobook held in one MP4 file (m4b/m4a), replace its chapter list with the book's chapters when they are cut differently (`true`/`false`)
  * Chapters that match the book's 1:1 (same count, lengths within the per-track tolerance) always get the book's chapter titles, whatever this is set to
  * `true`: the file gets the book's chapters, with their titles and their start times scaled to the file's runtime. A file without chapters gets them too
  * `false`: the file keeps its chapter cuts, and each chapter is titled after the book chapter it starts in, the same way files cut differently than the chapters are named
  * The rename log says which of these happened
  * Default: `false`

* **exceed_tolerance_if_total_match**: When per-track runtime matching fails, only fall back to standard sort if the total runtime is within tolerance (`true`/`false`)
  * Default: `false` (always falls back to standard sort)

### Track Distance Weights (data)

These weights control how the importer scores candidate tracks when matching a local file against a MusicBrainz release. Each factor produces a **distance value between 0.0 (perfect match) and 1.0 (completely different)**, and the weight determines how much that factor counts toward the final score.

**String distance** (used for titles and artists) measures how many characters need to be added, removed, or changed to turn one string into another, normalised to a 0–1 scale. "Dark Knight" vs "The Dark Knight" is a small distance; "Dark Knight" vs "Bohemian Rhapsody" is a large distance.

The final match score is a weighted average across all factors. A candidate with a lower total score is a better match. The weight values are relative to each other — what matters is their ratio, not their absolute size.

**Practical effect of raising or lowering a weight:**

| Weight | Higher value | Lower value |
|---|---|---|
| `track_title_weight` | Title similarity matters more — tracks with different titles are penalised harder | Title differences are forgiven more easily |
| `track_index_weight` | Track number / position matters more — a track at position 3 that the DB expects at position 5 is penalised harder | Track order matters less (useful for compilations with inconsistent numbering) |
| `track_length_weight` | Runtime match matters more — tracks with different durations are penalised harder | Runtime differences are forgiven more easily (useful when rips vary in silence or fade) |
| `track_artist_weight` | Artist match on VA albums matters more — wrong track artist is penalised harder | Artist differences forgiven (useful for VA albums with inconsistent tagging) |
| `track_id_weight` | When a MusicBrainz recording ID matches exactly, the track gets a large bonus pulling total score down | Exact ID matches carry less weight; other factors dominate |

**Common adjustments:**
- Audiobooks: raise `track_index_weight` (chapter order is reliable) and lower `track_title_weight` (chapter titles often vary between sources)
- Music compilations: lower `track_index_weight` if track order differs between editions
- Raise `track_id_weight` to strongly prefer candidates where the exact MusicBrainz recording is confirmed
- Set any weight to `0` to use the built-in default for that factor

Override the default distance weights used when matching tracks. `0` = use built-in default.

* **track_title_weight**: Weight for track title string distance (default: `3.0` music / `1.0` audiobook)
* **track_index_weight**: Weight for track number equality (default: `1.0` music / `3.0` audiobook)
* **track_length_weight**: Weight for track runtime distance (default: `2.0` music / `3.0` audiobook)
* **track_artist_weight**: Weight for track artist distance — Various Artists albums only (default: `2.0`)
* **track_id_weight**: Weight for MusicBrainz recording ID match (default: `5.0`)

### Album Match Thresholds (data and data_import)

* **strong_rec_thresh**: Album candidates with a weighted distance below this value count as a strong match and are accepted automatically (default `0.04`; `0` = default)
* **medium_rec_thresh**: Album candidates with a distance above this value are rejected before track matching (default `0.30`; `0` = default). Raise to be more permissive, lower to be stricter

**Example:**
```toml
[[media.movies.data]]
template_path = "movies_hd"
add_found = false
enable_unpacking = false
write_rename_log = false
```

## Import Paths (data_import)

Define where to scan for existing media files to import and organize.

**Parameters:**

* **template_path**: Path configuration template name for import source
  * Must match the `name` field of a paths configuration
  * Example: `'movies_import'`, `'downloads'`

* **enable_unpacking**: Auto-unpack archives during import (`true`/`false`)
  * Default: `false`

* **move_unprocessed**: Folder for imports that could not be organized (optional)
  * Unprocessable folders are moved to `<move_unprocessed>/<reason>/<original folder>/`
  * Reasons: `no_match`, `small_file`, `no_list`, `unwanted_title`, `wrong_runtime`, `wrong_language`, `lower_quality`, `organize_failed`, `naming_failed`
  * `lower_quality`: the library already has the item in equal or better quality
  * The download history of the release is set to `rejected` with the reason, and - except for `lower_quality` - the item is searched again (see [Download state tracking](Downloader#download-state-tracking))
  * The web interface's **Match Tester** can test and organize the folders in these reason folders
  * Empty: folders stay where they are

* A single file of the library can also be converted by hand: **Convert** in its Library details (see [Web](Web)).
* **convert_video** (movies, series, picture groups): convert videos before they are organized. Templates:
  * `h264`, `h264_1080p`, `h264_720p` (x264, CRF 20)
  * `h265`, `h265_2160p`, `h265_1080p`, `h265_720p` (x265, CRF 22)
  * `av1`, `av1_1080p` (SVT-AV1, CRF 30)
  * `_2160p`, `_1080p` and `_720p` scale larger videos down to that height; smaller ones are never scaled up.
  * Movies and series become Matroska (`.mkv`) with every audio and subtitle track copied, so the path's `allowed_video_extensions` must contain `.mkv`. Picture groups get MP4 with AAC sound for the browser.
* **convert_audio** (music, audiobooks): convert audio files before they are matched. Templates:
  * `flac`, `mp3_320`, `mp3_v0` (VBR V0), `aac_256` (`.m4a`), `opus_128`, `ac3_640`
  * Tags are copied, and so is the cover for FLAC, MP3 and M4A. The path's `allowed_audio_extensions` must contain the new extension.
* **convert_image** (picture groups): convert new pictures of the upload folder before the photo scan. Templates:
  * `jpg`, `jpg_3840` and `jpg_1920` (larger pictures scaled to that longest side), `png`
  * The picture is turned upright. A JPEG keeps date, camera, position and the XMP data (tags, persons); a PNG keeps no metadata.
* **Own and changed templates:** the **Conversion** configuration page (Configuration → Conversion, `[[conversion]]` in `config.toml`) adds templates and changes built-in ones. An entry with the name and kind of a built-in template replaces it (**Change** next to a built-in one copies its settings into a new entry); removing the entry brings the built-in one back. Other names add templates, which `convert_video`, `convert_audio` and `convert_image` then offer. Settings of an entry:
  * `name`: letters, digits, `_` and `-`; `kind`: `video`, `audio` or `image`
  * `ffmpeg_args`: the encoder arguments, separated by spaces (values can't contain spaces), e.g. `-c:v libx265 -preset slow -crf 20 -tag:v hvc1` or `-c:a libmp3lame -b:a 256k`. The program adds input, stream selection, scaling and output.
  * `codec`: the result's codec as ffprobe names it; files already in it (and small enough) are left alone
  * `extension`: the converted file's extension for audio and images (`.mp3`, `.jpg`, ...); videos always become `.mkv` (picture groups `.mp4`)
  * `extensions` (images): extensions of pictures already in the format, e.g. `['.jpg', '.jpeg']`
  * `max_height` (videos), `max_side` (images): larger files are scaled down to it, 0 keeps the size
  * Entries with an empty name or arguments or an unknown kind are reported when the configuration is loaded and not used; of two entries with the same name and kind the first counts.
* **convert_from**: convert only files of these formats. Use codecs as ffprobe names them (`h264`, `hevc`, `mpeg4`, `mpeg2video`, `vc1`, `wmv3`, `vp9`, `flac`, `alac`, `mp3`, `aac`, `wmav2`, …) or extensions without the dot (`avi`, `wmv`, `heic`, `png`, …). Empty: every file not already in the target format.
* **convert_originals**: the folder the originals are moved to after a conversion. Empty: they are deleted. Keep this folder outside the media and picture folders, or the originals are found again.

How conversion works:
* A file already in the target codec is left alone. With a size template it also has to fit that size: `h265_1080p` skips a 1080p H.265 video but scales down a 4K one. A FLAC is not converted again to FLAC, and an MP3 is not converted to `mp3_320` whatever its bitrate.
* One conversion runs at a time, and the organizer waits for it. Files below the path's `min_video_size` and folders with a `blocked` or `disallowed` word are skipped.
* A failed conversion leaves the original in place and logs why. That file is not tried again until it changes or the program restarts.
* The program needs ffmpeg with the encoder, either beside `ffprobe_path` or in PATH. The **Config Check** (Conversion) reports unknown templates and extensions the path doesn't take.
* Picture uploads written in the last 30 seconds wait for a scan shortly afterwards, so an upload still in progress over WebDAV isn't converted half-written.

**Example:**
```toml
[[media.movies.data_import]]
template_path = "movies_import"
enable_unpacking = true
move_unprocessed = "/downloads/unprocessed"
convert_video = "h265_1080p"
convert_from = ["mpeg4", "wmv3", "vc1", "h264"]
convert_originals = "/downloads/originals"
```

A changed built-in and an own template:
```toml
[[conversion]]
name = "h265_1080p"
kind = "video"
codec = "hevc"
max_height = 1080
ffmpeg_args = "-c:v libx265 -preset slow -crf 20 -tag:v hvc1"

[[conversion]]
name = "mp3_256"
kind = "audio"
extension = ".mp3"
codec = "mp3"
ffmpeg_args = "-c:a libmp3lame -b:a 256k"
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

* **display_name**: Name accounts see for the list in the Library's list filter, e.g. `Watchlist` instead of `trakt_watchlist_EN`. Default: empty (the name)

* **add_found**: The list import (feeds job) adds the entries of the list's source by itself (`true`/`false`)
  * `false`: the job leaves the list alone; **Library Tasks → List Review** shows what the source holds and adds entries one by one
  * Default: `false` when missing in the file; lists the setup wizard or the config form create get `true`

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

Configure which notifications are sent for which events of this media group. The services themselves are defined in [Notification](Notification).

**Parameters:**

* **template_notification**: Name of a `[[notification]]` entry
  * Example: `'pushover'`, `'telegram'`, `'csv_log'`

* **event**: Event that triggers this notification
  * `'added_download'` - a release was sent to a download client
  * `'added_data'` - a file was organized into the library without replacing anything
  * `'upgraded_data'` - an organized file replaced older files
  * `'added_to_list'` - an entry was added to one of this group's lists (list import, `add_found`, manual add)
  * `'added_to_db'` - a new movie/series/book/audiobook/album was added to the database

* **title**: Title/subject (Go template, see "Notification Templates" below)
  * Example: `'New Movie added in {{.Configuration}}'`

* **message**: Message body (Go template); several lines are fine (a multi-line field on the Media page, a `'''…'''` string in config.toml). It is sent as text, also by mail notifications
  * Example: `'{{.Title}} - moved from {{.SourcePath}} to {{.Targetpath}}'`

* **replaced_prefix**: Text put before each replaced file in `.Replaced`
  * Example: `'Upgraded from: '`

**Example:**
```toml
[[media.movies.notification]]
template_notification = "pushover"
event = "added_data"
title = "New Movie added in {{.Configuration}}"
message = "{{.Title}} - moved from {{.SourcePath}} to {{.Targetpath}}{{if .Replaced}} Replaced: {{range .Replaced}}{{.}},{{end}}{{end}}"

[[media.movies.notification]]
template_notification = "csv_log"
event = "added_data"
message = "{{.Time}};{{.Title}};{{.Year}};{{.Imdb}};{{.SourcePath}};{{.Targetpath}};{{range .Replaced}}{{.}},{{end}}"
```

## Picture and Game Groups

Besides movies, series, music, books and audiobooks there are two more group types, which only need `name`, `data` and (optionally) `data_import`:

* **`[[media.pictures]]`**: picture folders for the Photos page - `data` are the folders (scanned with all subfolders, which are the albums), `data_import` the upload folder. Accounts see a group when `picture_<name>` is among their media groups. See **[Photos](Photos)**.
* **`[[media.games]]`**: game collections for the Games page - `data` are ROM folders and folders of zipped games, `data_import` where downloads of wanted games arrive, `template_quality` the indexers and download client for wanted games. Accounts see a group when `game_<name>` is among their media groups. See **[Games](Games)**.

Quality (except for wanted games), scheduler, lists and naming aren't used by these groups.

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

`title` and `message` are Go templates. The available fields depend on the event.

### Variables for `added_download` Event

* **{{.Dbmovie.Title}}**, **{{.Dbmovie.Year}}**, **{{.Dbmovie.ImdbID}}** - movie
* **{{.Dbserie.Seriename}}**, **{{.Dbserieepisode.Season}}**, **{{.Dbserieepisode.Episode}}**, **{{.Dbserieepisode.Identifier}}**, **{{.Dbserieepisode.Title}}** - series episode
* **{{.Dbbook.Title}}**, **{{.Dbaudiobook.Title}}**, **{{.Dbalbum.Title}}** - book, audiobook, album
* **{{.Nzb.NZB.Title}}** - release name
* **{{.Nzb.NZB.Size}}** - release size in bytes
* **{{.Quality.Name}}** - quality profile
* **{{.IndexerCfg.Name}}** - indexer the release came from
* **{{.Downloader}}** - name of the downloader it was sent to
* **{{.Category}}** - category/label in the client
* **{{.Targetfile}}** - file name used for the download
* **{{.Time}}** - timestamp

### Variables for `added_data` and `upgraded_data` Events

* **{{.Title}}** - media title
* **{{.Year}}** - release year
* **{{.Season}}**, **{{.Episode}}**, **{{.Identifier}}**, **{{.EpisodeTitle}}**, **{{.Series}}** - series
* **{{.Imdb}}**, **{{.Tvdb}}** - IDs
* **{{.Configuration}}** - media group name
* **{{.SourcePath}}** - original file location
* **{{.Targetpath}}** - final organized location
* **{{.OldName}}**, **{{.NewName}}** - file name before and after renaming
* **{{.Source.Resolution}}**, **{{.Source.Quality}}**, **{{.Source.Codec}}**, **{{.Source.Audio}}** - parsed release information
* **{{.Replaced}}** - list of replaced files (each prefixed with `replaced_prefix`)
* **{{.Time}}** - timestamp
* **{{.Dbmovie...}}**, **{{.Dbserie...}}**, **{{.DbserieEpisode...}}**, **{{.Dbbook...}}**, **{{.Dbaudiobook...}}**, **{{.Dbalbum...}}**, **{{.Dbtrack...}}**, **{{.Author...}}**, **{{.Artist...}}** - the full database rows

### Variables for `added_to_list` and `added_to_db` Events

* **{{.Title}}**, **{{.Year}}**
* **{{.Identifier}}** - IMDb ID, TVDB ID, ISBN-13, ASIN or MusicBrainz release ID depending on the type
* **{{.Imdb}}**, **{{.Tvdb}}**
* **{{.List}}** - the list the entry was added to (empty for `added_to_db`)
* **{{.Configuration}}** - media group name
* **{{.Type}}** - `movie`, `serie`, `book`, `audiobook` or `album`
* **{{.Event}}** - `added_to_list` or `added_to_db`
* **{{.Time}}** - timestamp
* **{{.Dbmovie...}}**, **{{.Dbserie...}}**, **{{.Dbbook...}}**, **{{.Dbaudiobook...}}**, **{{.Dbalbum...}}** - the database row of the matching type

### Notification Examples

**Pushover (Human-Readable):**
```toml
[[media.movies.notification]]
template_notification = "pushover"
event = "added_data"
title = "New Movie: {{.Title}} ({{.Year}})"
message = "Added to {{.Configuration}} library\nQuality: {{.Source.Resolution}} {{.Source.Quality}}\nPath: {{.Targetpath}}"
```

**CSV Log (Data Export):**
```toml
[[media.movies.notification]]
template_notification = "csv_log"
event = "added_data"
message = "{{.Time}};{{.Title}};{{.Year}};{{.Imdb}};{{.SourcePath}};{{.Targetpath}};{{range .Replaced}}{{.}},{{end}}"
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

**Download started:**
```toml
[[media.movies.notification]]
template_notification = "telegram"
event = "added_download"
title = "Downloading {{.Dbmovie.Title}}"
message = "{{.Nzb.NZB.Title}} via {{.IndexerCfg.Name}} -> {{.Downloader}}"
```

**New list entry:**
```toml
[[media.series.notification]]
template_notification = "ntfy"
event = "added_to_list"
title = "New series on {{.List}}"
message = "{{.Title}} ({{.Year}}) - TVDB {{.Tvdb}}"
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
metadata_title_languages = ["US", "GB"]
structure = true
search_missing_incremental = 20
search_upgrade_incremental = 20
audible_region = "us"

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
  message = "{{.Title}} - moved from {{.SourcePath}} to {{.Targetpath}}{{if .Replaced}} Replaced: {{range .Replaced}},{{.}}{{end}}{{end}}"

  [[media.movies.notification]]
  template_notification = "csv_log"
  event = "added_data"
  message = "{{.Time}};{{.Title}};{{.Year}};{{.Imdb}};{{.SourcePath}};{{.Targetpath}};{{range .Replaced}}{{.}},{{end}}"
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
metadata_title_languages = ["US", "GB"]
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
metadata_title_languages = ["US", "GB"]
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
metadata_title_languages = ["US", "GB"]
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

## Comic groups

`[[media.comics]]` groups take the same keys as book groups (data, data_import, lists, quality, scheduler, naming); see **[Comics](Comics)**.
