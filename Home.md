Welcome to the go_media_downloader wiki!

![Library of the web interface](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-movies.png)

## Getting Started

**New users:** Start with the **[Installation Guide](https://github.com/Kellerman81/go_media_downloader/wiki/Install)** for step-by-step setup instructions for Windows, Linux, or Docker.

The easiest start is the **Setup Wizard** of the web interface (`http://server:9090/api/admin`, user `admin`, password = `webapikey`), which creates media groups, paths, an indexer, a download client and lists. Everything can also be configured in `config.toml` - this wiki describes all settings.

## Configuration Steps

You can configure these in any order:

1. **[General](https://github.com/Kellerman81/go_media_downloader/wiki/General)** - Define general application settings (ports, workers, logging, caching)

2. **[Groups](https://github.com/Kellerman81/go_media_downloader/wiki/Groups)** - Define media groups (movies and/or TV series collections)

3. **[Paths](https://github.com/Kellerman81/go_media_downloader/wiki/Path)** - Configure download destinations and media storage locations

4. **[Lists](https://github.com/Kellerman81/go_media_downloader/wiki/Lists)** - Set up list sources (IMDB, Trakt, TMDB, Plex, Jellyfin, Rotten Tomatoes, Letterboxd, IRC, custom scrapers)

5. **[Qualities](https://github.com/Kellerman81/go_media_downloader/wiki/Qualities)** - Define quality profiles (resolution, codecs, audio formats)

6. **[Indexers](https://github.com/Kellerman81/go_media_downloader/wiki/Indexers)** - Configure indexers (Newznab/Torznab sources)

7. **[Regex](https://github.com/Kellerman81/go_media_downloader/wiki/Regex)** - Set up custom regex patterns for filtering releases

8. **[Downloader](https://github.com/Kellerman81/go_media_downloader/wiki/Downloader)** - Configure download clients (14 Usenet/torrent clients plus file download) and download state tracking

9. **[Scheduler](https://github.com/Kellerman81/go_media_downloader/wiki/Scheduler)** - Set up automated task schedules (searches, RSS, scanning)

10. **[Notification](https://github.com/Kellerman81/go_media_downloader/wiki/Notification)** - Configure notifications (19 services plus running a program) and notification events

11. **[API](https://github.com/Kellerman81/go_media_downloader/wiki/API)** - API endpoints and usage documentation

## Web Interface

12. **[Web](https://github.com/Kellerman81/go_media_downloader/wiki/Web)** - Setup wizard, adding and finding media, statistics, testing tools and database management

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

Open `http://server:port/api/admin` (default port: 9090) and log in as `admin` with your `webapikey` as password. See [Web](https://github.com/Kellerman81/go_media_downloader/wiki/Web).
