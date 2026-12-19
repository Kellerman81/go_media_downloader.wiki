Welcome to the go_media_downloader wiki!

![Library of the web interface](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-movies.png)

## Getting Started

**New users:** Start with the **[Installation Guide](https://github.com/Kellerman81/go_media_downloader/wiki/Install)** for step-by-step setup instructions for Windows, Linux, or Docker.

The easiest start is the **Setup Wizard** of the web interface: on the first start, open the one-time link from the console or container log (it signs you in and shows the generated `admin` password); later `http://server:9090/admin`, user `admin`, password = `webapikey`. The wizard creates media groups (also for photos and games), paths, an indexer, a download client and lists. Everything can also be configured in `config.toml` - this wiki describes all settings.

`config/config.example.toml` in the repository is a complete example: every section and setting with its description, the first entry of each section fully commented, later entries with just their values. `config/series.example.toml` is the same for a series file of a `seriesconfig` list (`[global]` defaults, a TVDB series, a daily show, title-only episodes and two scraper sites). Both are checked by the tests, so they match the current version.

## Configuration Steps

You can configure these in any order:

1. **[General](https://github.com/Kellerman81/go_media_downloader/wiki/General)** - Define general application settings (ports, workers, logging, caching)

2. **[Groups](https://github.com/Kellerman81/go_media_downloader/wiki/Groups)** - Define media groups (movies, series, music, books, audiobooks, pictures, games)

3. **[Paths](https://github.com/Kellerman81/go_media_downloader/wiki/Path)** - Configure download destinations and media storage locations

4. **[Lists](https://github.com/Kellerman81/go_media_downloader/wiki/Lists)** - Set up list sources (IMDB, Trakt, TMDB, Plex, Jellyfin, Rotten Tomatoes, Letterboxd, IRC, custom scrapers)

5. **[Qualities](https://github.com/Kellerman81/go_media_downloader/wiki/Qualities)** - Define quality profiles (resolution, codecs, audio formats)

6. **[Indexers](https://github.com/Kellerman81/go_media_downloader/wiki/Indexers)** - Configure indexers (Newznab/Torznab sources)

7. **[Regex](https://github.com/Kellerman81/go_media_downloader/wiki/Regex)** - Set up custom regex patterns for filtering releases

8. **[Downloader](https://github.com/Kellerman81/go_media_downloader/wiki/Downloader)** - Configure download clients (14 Usenet/torrent clients plus file download) and download state tracking

9. **[Scheduler](https://github.com/Kellerman81/go_media_downloader/wiki/Scheduler)** - Set up automated task schedules (searches, RSS, scanning)

10. **[Notification](https://github.com/Kellerman81/go_media_downloader/wiki/Notification)** - Configure notifications (19 services plus running a program) and notification events

11. **[Backup](https://github.com/Kellerman81/go_media_downloader/wiki/Backup)** - Copy new library files to cloud storages with rclone (S3, SFTP, FTP, WebDAV, Google Drive, OneDrive, Box, Azure), optionally removing them locally

12. **[API](https://github.com/Kellerman81/go_media_downloader/wiki/API)** - API endpoints and usage documentation

## Web Interface, Photos, Games and Apps

13. **[Web](https://github.com/Kellerman81/go_media_downloader/wiki/Web)** - Setup wizard, library and player, accounts, sharing, messages, statistics, testing tools and database management

14. **[Photos](https://github.com/Kellerman81/go_media_downloader/wiki/Photos)** - Picture groups: gallery by date, album, place and person, AI tagging with the Immich container, uploads

15. **[Games](https://github.com/Kellerman81/go_media_downloader/wiki/Games)** - Game groups: ROMs and PC games played in the browser, covers, wanted games

16. **[Comics](https://github.com/Kellerman81/go_media_downloader/wiki/Comics)** - Comic and manga groups like books: Comic Vine and AniList, search and download, the comic reader

17. **[Apps](https://github.com/Kellerman81/go_media_downloader/wiki/Apps)** - WebDAV, Jellyfin API, Subsonic, OPDS, DLNA, desktop player, TV mode, Chromecast and AirPlay

18. **[Sites](https://github.com/Kellerman81/go_media_downloader/wiki/Sites)** - Search YouTube, SoundCloud, Dailymotion and other sites, or the iTunes, Deezer and Spotify catalogs, and download into an import folder with yt-dlp

19. **[User Guide](https://github.com/Kellerman81/go_media_downloader/wiki/User-Guide)** - For everyone with an account: Library and player, Photos, Games, Calendar, Add Media and requests, My Account, apps. Accounts without the admin role see only this page in the web interface's help

## Optional AI and helper containers

* **Whisper** (spoken-language detection, karaoke lyrics) - [General → Spoken Language Detection](https://github.com/Kellerman81/go_media_downloader/wiki/General#spoken-language-detection-whisper)
* **Immich machine learning** (photo tags and faces) - [Photos → Settings](https://github.com/Kellerman81/go_media_downloader/wiki/Photos#settings-general)
* **Demucs vocal separation** (karaoke) - [General → Karaoke](https://github.com/Kellerman81/go_media_downloader/wiki/General#karaoke)
* **Headless Chrome** (scraper pages) - [General → Headless Chrome](https://github.com/Kellerman81/go_media_downloader/wiki/General#headless-chrome-chart-pages)

## Configuration Management

**Hot Reload:**
If you edit config.toml while the application is running, reload configuration with:
```
http://server:port/api/config/refresh?apikey=your_api_key
```

Or use the file watcher feature by enabling `enable_file_watcher = true` in general settings for automatic reload on config changes.

**Check Quality Priorities:**
View computed quality priorities for a media group:
```
http://server:port/api/quality/qualitytemplatename/groupname?apikey=your_api_key
```

## Web Interface

Open `http://server:port/admin` (default port: 9090) and log in as `admin` with your `webapikey` as password. See [Web](https://github.com/Kellerman81/go_media_downloader/wiki/Web).
