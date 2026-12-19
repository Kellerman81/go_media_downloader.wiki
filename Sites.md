# External Sites

Search other sites and download from them into a media group's import folder, with [yt-dlp](https://github.com/yt-dlp/yt-dlp). The admin page is **Library Tasks → External Sites** (`/admin/sites`); the sites are set up under **Configuration → External Sites** or as `[[sites]]` entries in `config.toml`.

A site is one of two kinds:

* **A site searched by yt-dlp**: `search_url` with `{query}`. yt-dlp lists what the site finds (title, channel, length, thumbnail); **Download** fetches the chosen one. Works for the sites yt-dlp can search (see [Search URL](#search-url) below): YouTube, SoundCloud, Dailymotion, Google Video, Bilibili, Niconico, ... Results too short to be the whole entry are listed last and marked *too short* (trailers, reviews, clips): shorter than 70 % of the entry's length when the search comes from the Library and the length is known, else shorter than an hour on a movie site. After the list appears, each result gets its best resolution and its audio languages (for example *720p* and *Hindi*), three results at a time, because yt-dlp needs a few seconds per video. A language badge is yellow when none of the video's languages is in the media group's `allowed_languages`. The language is what the uploader claims: a re-upload often names the wrong one.
* **A music catalog** (`metadata`): `itunes` or `deezer` (no keys) or `spotify` (an app's `spotify_client_id` and `spotify_client_secret` in [General](General)). The catalog gives the track's title, artist, album, year, number and cover; **Download** searches the audio with `audio_search` (by default the first YouTube result for *artist - title audio*), saves it as *Artist/Album/NN - Title* and writes the catalog's tags and the cover into the file (`cover.jpg` next to it too). Only for `media_type = "music"`.

Downloads run as a background job on the Data queue (*Download &lt;site&gt;: &lt;title&gt;*), one after the other. The **Downloads** section of the External Sites page shows them; see [Downloads](#downloads) below. The file goes to the **first import folder** (`data_import`) of the site's media group; afterwards the group's `structure` job runs, which imports it like any other file in that folder (the import's naming, conversion and matching apply). A group without an import folder can't be used. Videos are named like a release, so the import sees their resolution, quality and source: *Title/Title [id] 1080p WEB-DL-YouTube.mkv* (the height as yt-dlp got it, WEB-DL, and the site's name without spaces or special characters as the release group; without a known height just *WEB-DL-YouTube*). Music from a site is saved as *Channel/Title.m4a*, audiobooks as *Title/Title [id].m4a*.

The site's audio language is not written into the file: yt-dlp would copy the uploader's claim (a re-upload of an English movie often says Hindi), and with `audio_language_source = "tags"` and `delete_wrong_language` the import would delete the file for it. The audio is marked unknown (`und`) instead. The import then lets it through when `allowed_languages` contains `''` or `'und'`, or identifies the language by listening when `detect_audio_language` is on (see [Path](Path)).

**From the Library**: an admin sees **External sites** in the details of a missing movie, series, album or audiobook (and a globe button on each missing episode) when a site of its media type exists. It opens the same search, prefilled with the entry (*Title Year*, *Artist Album*, *Author Title*, *Series S01E02*). **Download** saves into the import folder of the **entry's** media group (not the site's), named after the entry (*Title (Year)/Title (Year) 1080p WEB-DL-YouTube.mkv*, *Artist - Album*, *Series S01E02 1080p WEB-DL-YouTube.mkv*), so the import matches it to the entry; catalog tracks keep the catalog's names.

No DRM: yt-dlp refuses protected streams (Spotify's audio, Netflix, Disney+, Apple Music, ...), and nothing here asks it otherwise. Spotify and Apple are used for their catalog data only. Download only what you may download.

yt-dlp must be installed (`ytdlp_path` in [General](General), default: `yt-dlp` from `PATH`), with ffmpeg for merging video and audio and for extracting audio. Sites change often: keep yt-dlp current (`yt-dlp -U`, or the package manager's newest version). The Docker image contains yt-dlp (the newest release when the image was built) and Deno, the JavaScript runtime yt-dlp needs for YouTube; `yt-dlp -U` in the container updates it until the container is recreated. Outside Docker, install Deno too, or YouTube may miss formats.

## Downloads

The **Downloads** section below the search on the External Sites page shows every download started there or from the Library. It updates every 3 seconds.

* **Downloads waiting and running**: title (linked to the page on the site) and channel, site, the media type and group it goes into, and the state:
  * *Waiting*: its turn hasn't come yet.
  * The download: a progress bar with size, speed and time left, as yt-dlp reports them.
  * *Processing*: yt-dlp merges video and audio, extracts the audio, or the file gets tagged.
  * *Importing*: the group's `structure` job runs. It takes the download's folder right away (a folder with files newer than a minute is otherwise left for the next run, since it may still be written).
* **Cancel** removes a waiting download from the queue or stops a running one. yt-dlp keeps its unfinished files in a hidden temporary folder (`.ytdlp-…`) inside the import folder. That folder is deleted after every download, finished or not, so a cancelled or failed download leaves nothing behind for the import. A download cancelled while it is being imported stays in the import folder.
* **Download history**: the last 50 downloads, with when they were added, title and channel, site, the media type and group, who started them, how long they took, and the result:
  * *imported*, with the files written and the library folder the import moved them to.
  * *not imported*: downloaded, but the import left it in the import folder, with the reason (no list entry matched, the runtime doesn't fit, the library already has a file at least as good, the group has `structure` off, ...). When the import didn't get to it (for example, another import of the group was running), the next run of the group's `structure` job takes it.
  * *deleted by the import*, with the reason (for example, a wrong audio language with `delete_wrong_language`).
  * *failed*, with yt-dlp's error, or the import's error when the import itself failed.
  * *cancelled*.
  * *interrupted*: the program stopped while the download was waiting or running.
* **Clear history** deletes the history; waiting and running downloads stay.

The history is kept in the `site_downloads` table of the database (migration 72).

## Settings (`[[sites]]`)

The configuration page (Settings → External Sites) groups the settings: **Site**, **Video** and **Subtitles** (shown for movie and series sites), **Audio** (shown for music and audiobook sites), **Login** and **Advanced**. The simple settings are selections; Format and Extra Arguments are for whoever knows yt-dlp's options.

**Site**

* **name**: unique name, shown in the site list.
* **media_type**: `movie`, `series` (video), `music` or `audiobook` (audio only).
* **media_group**: name of a media group of that type (e.g. `EN` for the movie group EN); the page offers only the groups of the chosen media type. Its first `data_import` folder gets the downloads.
* **search_url**: what yt-dlp gets for a search; `{query}` becomes the search text (URL-encoded in an address). A search prefix such as `ytsearch20:{query}` (YouTube, 20 results) or a search page's address; see [Search URL](#search-url). Not used with `metadata`.
* **metadata**: `itunes`, `deezer` or `spotify` to search that catalog instead (see above). Default: empty.
* **audio_search**: where a catalog track's audio comes from; `{artist}`, `{title}` and `{album}` are filled in and the first result is taken. Default: `ytsearch1:{artist} - {title} audio`.

**Video** (movie and series)

* **max_resolution**: highest height to download: `2160`, `1440`, `1080`, `720`, `480` or `360`. A video only offered in higher ones comes in its lowest. Default: `0` (the best there is).
* **video_codec**: codec to prefer: `h264` (plays on every device and TV), `h265`, `vp9`, `av1` (smallest, newer devices). A video without it comes in the next one. Default: empty (the best the site has).
* **audio_codec**: sound codec to prefer: `aac` (plays everywhere) or `opus`. Default: empty.
* **container**: file type: `mkv` (default; takes every codec and subtitle) or `mp4` (plays on more devices; best with h264 and aac).
* **audio_tracks**: which sound tracks of a video with several (e.g. YouTube's dubbed tracks):
  * empty (default): the main track. Its language is marked unknown, so the import's `allowed_languages` and `detect_audio_language` decide (uploaders often claim a wrong one).
  * `language`: the first language of `audio_languages` the video has, else the main track.
  * `languages`: a track of each language of `audio_languages` the video has (the first 4), else the main track.
  Chosen tracks keep their language in the file.
* **audio_languages**: the languages (ISO 639-1, e.g. `de`, `en`) of `audio_tracks`, the first one first.

**Subtitles** (movie and series)

* **subtitles**: which of the site's subtitles go into the video file: empty = all (default), `languages` = those of `subtitle_languages`, `none`.
* **subtitle_languages**: e.g. `["de", "en"]`; a language also takes its regional ones (`en`: `en-US`, `en-GB`).
* **auto_subtitles**: also take the site's generated subtitles (YouTube's automatic captions) for languages without real ones. With all subtitles that can be over 100 languages: use it with `subtitles = "languages"`. Default: `false`.

**Audio** (music and audiobook)

* **audio_format**: file type: `m4a` (default; usually no re-encoding from YouTube), `mp3`, `opus`, `flac`, `alac`, `wav` (lossless containers: the sound stays as lossy as the site sends it), `aac`, `vorbis` or `best` (as the site sends it).
* **audio_quality**: bitrate when the file type needs a conversion: `best`, `320K`, `256K`, `192K`, `128K`. Default: empty (yt-dlp's default).

**Login** (used for searches and downloads)

* **cookies_file**: a `cookies.txt` (Netscape format) exported from a browser that is logged in to the site, e.g. with the browser extension "Get cookies.txt LOCALLY". Needed for age-restricted, members-only or private videos. In Docker a path inside the container, e.g. `/config/cookies.txt`; yt-dlp writes renewed cookies back into it.
* **username**, **password**: an account for the sites whose login yt-dlp knows (e.g. Vimeo, Niconico). YouTube and most big sites don't allow that anymore: use `cookies_file` there.

**Advanced**

* **format**: yt-dlp's format selection (`-f`), instead of the one built from audio_tracks; max_resolution, video_codec, audio_codec and container still sort the choice. E.g. `bv*[height<=1080]+ba/b[height<=1080]`.
* **args**: more yt-dlp arguments, one per entry, e.g. `["--limit-rate", "5M"]`. They come after the ones the settings make, so they win where both set the same.

```toml
[[sites]]
name = "YouTube"
search_url = "ytsearch20:{query}"
media_type = "movie"
media_group = "EN"
max_resolution = 1080
video_codec = "h264"
container = "mp4"
audio_tracks = "language"
audio_languages = ["de", "en"]
subtitles = "languages"
subtitle_languages = ["de", "en"]
cookies_file = "/config/cookies.txt"

[[sites]]
name = "Deezer songs"
metadata = "deezer"
media_type = "music"
media_group = "Music"
audio_format = "mp3"
audio_quality = "320K"
```

The configuration check names entries whose settings don't fit: an unknown media type, catalog or choice, a catalog for another media type than music, a `search_url` without `{query}`, a media group that doesn't exist for the type, `audio_tracks` or `subtitles = "languages"` without languages, a username without password (or the other way round), a `cookies_file` that can't be read.

## Search URL

`search_url` is either a **search prefix** or the address of a **search page**; `{query}` is replaced by the search text. Configuration → External Sites shows the same list under the sites.

**Search prefixes.** The prefix names the site, the number after it how many results: `ytsearch20:{query}` searches YouTube for the text and lists the first 20 results. Without a number (`ytsearch:{query}`) only the first result comes back; `all` (`ytsearchall:{query}`) lists everything the site gives, which is slow. The search shows at most 25 results.

| Prefix | Searches | Example |
|---|---|---|
| `ytsearch` | YouTube | `ytsearch20:{query}` |
| `scsearch` | SoundCloud | `scsearch20:{query}` |
| `gvsearch` | Google Video (videos of many sites) | `gvsearch20:{query}` |
| `yvsearch` | Yahoo Video | `yvsearch20:{query}` |
| `bilisearch` | Bilibili | `bilisearch20:{query}` |
| `nicosearch` | Niconico (`nicosearchdate`: newest first) | `nicosearch20:{query}` |
| `rkfnsearch` | Rokfin | `rkfnsearch20:{query}` |
| `prxstories` | PRX stories (public radio; `prxseries`: series) | `prxstories20:{query}` |

**Search pages.** The address of a site's search page with `{query}` where the text goes (it is URL-encoded). Only for sites whose search pages yt-dlp can read:

| Site | search_url |
|---|---|
| YouTube (with YouTube's filters in the URL) | `https://www.youtube.com/results?search_query={query}` |
| YouTube Music | `https://music.youtube.com/search?q={query}` |
| Dailymotion | `https://www.dailymotion.com/search/{query}/videos` |
| Niconico | `https://www.nicovideo.jp/search/{query}` |

`yt-dlp --list-extractors` lists what the installed yt-dlp knows (names ending in `:search` or `:search_url`). A site without one (Vimeo, Bandcamp, PeerTube, ...) can't be searched here. For music by artist and album use a catalog (`metadata`) instead.