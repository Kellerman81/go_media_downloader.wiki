# Installation and Setup Guide

This guide covers the initial installation and configuration of go_media_downloader on Windows, Linux, and Docker.

## Table of Contents

1. [Requirements](#requirements)
2. [Docker Installation](#docker-installation)
3. [Windows Installation](#windows-installation)
4. [Linux Installation](#linux-installation)
5. [First Run Configuration](#first-run-configuration)
6. [Post-Installation Setup](#post-installation-setup)
7. [Troubleshooting](#troubleshooting)
8. [Test System (Mock Server)](#test-system-mock-server)

## Requirements

### System Requirements

**Minimum:**
- CPU: 2 cores
- RAM: 2 GB
- Disk: 10 GB free space (more for media storage)
- Network: Internet connection for metadata and downloads

**Recommended:**
- CPU: 4+ cores
- RAM: 4+ GB
- Disk: SSD with 50+ GB for databases and caching
- Network: High-speed connection

### Software Requirements

**All Platforms:**
- SQLite support (built-in for binaries)

**Required Tools (included in Docker, manual install needed for binaries):**
- FFmpeg/FFprobe - Video metadata extraction
- MediaInfo - Alternative metadata extraction
- 7-Zip - Archive extraction (.zip, .7z, .tar, .gz, etc.)
- UnRAR - RAR archive extraction

**For Building from Source:**
- Go 1.26 or later (no C compiler needed: the SQLite driver is pure Go)
- Make

### API Keys Required

Before you start, obtain free API keys from:

1. **TMDb** (The Movie Database) - Optional
   - Sign up at https://www.themoviedb.org/
   - Get API key at https://www.themoviedb.org/settings/api

2. **OMDb** (Open Movie Database) - Optional
   - Get free key at http://www.omdbapi.com/apikey.aspx
   - Free tier: 1,000 requests/day

3. **Trakt** - Optional (for Trakt lists)
   - Trakt currently requires a paid account (Trakt VIP) for API access
   - Create app at https://trakt.tv/oauth/applications
   - Get Client ID and Client Secret

4. **TVDB** - Optional (for TV metadata)
   - Subscribe at https://thetvdb.com/subscribe
   - Get API key from profile

## Docker Installation

Docker is the **recommended** installation method for all platforms.

The Docker image includes all required tools (FFmpeg, MediaInfo, 7-Zip, UnRAR) pre-installed.

### Step 1: Install Docker

**Windows/Mac:**
- Download Docker Desktop from https://www.docker.com/products/docker-desktop

**Linux:**
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install docker.io docker-compose-v2

# Enable Docker service
sudo systemctl enable docker
sudo systemctl start docker

# Add user to docker group (logout/login required)
sudo usermod -aG docker $USER
```

### Step 2: Create Docker Compose File

Create a new directory and `docker-compose.yml` file:

**Linux/Mac:**
```bash
mkdir -p ~/go_media_downloader
cd ~/go_media_downloader
nano docker-compose.yml
```

**Windows (PowerShell):**
```powershell
New-Item -Path "$env:USERPROFILE\go_media_downloader" -ItemType Directory
cd $env:USERPROFILE\go_media_downloader
notepad docker-compose.yml
```

**Basic Configuration (Minimal Setup):**

```yaml
services:
  go_media_downloader:
    image: kellerman81/go_media_downloader:latest
    container_name: go_media_downloader
    restart: unless-stopped

    ports:
      - "9094:9090"  # Change 9094 to your preferred port

    volumes:
      - ./databases:/app/databases  # Database storage
      - ./logs:/app/logs            # Application logs
      - ./config:/app/config        # Configuration files
      - ./cache:/app/cache          # Covers, thumbnails, game players, streams (can grow to several GB)
      - ./backup:/app/backup        # Database and config backups
```

**Full Configuration (Production Setup):**

```yaml
services:
  go_media_downloader:
    image: kellerman81/go_media_downloader:latest
    container_name: go_media_downloader
    restart: unless-stopped

    ports:
      - "9094:9090"  # Host port 9094 maps to container port 9090

    volumes:
      # Required: Application data (auto-created on first run)
      - ./databases:/app/databases
      - ./logs:/app/logs
      - ./config:/app/config
      - ./cache:/app/cache          # covers, photo thumbnails, game players, HLS streams
      - ./backup:/app/backup        # database backups (max_database_backups), config.toml copies

      # Optional: Media storage locations (adjust to your paths)
      - /mnt/user/media/movies:/media/movies
      - /mnt/user/media/tv:/media/tv

      # Optional: Download client directories
      - /mnt/user/downloads:/downloads

    environment:
      # Set your timezone (affects scheduling)
      - TZ=America/New_York

    # Optional: Resource limits (recommended for systems with limited RAM)
    deploy:
      resources:
        limits:
          memory: 4G
        reservations:
          memory: 2G
```

**Docker Image Tags:**
- `latest` - Latest stable release (recommended)
- `latest_develop` - Development builds (bleeding edge, may be unstable)
- `v1.x.x` - Specific version tags

### Step 3: Initial Startup

**Start the container:**
```bash
docker compose up -d
```

**The first run will automatically:**
1. Create `config/config.toml` with default settings
2. Create `databases/` directory and initialize databases
3. Start building IMDB cache (takes 2-6 hours depending on system)

**Monitor the initial setup:**
```bash
docker compose logs -f
```

**Important:** The application performs intensive initial processing:
- IMDB cache build (downloads and indexes IMDB titles database)
- Initial metadata imports
- File scanning if media paths are configured

You should see log output like:
```
Building IMDB cache...
Importing feeds...
Getting metadata...
Scanning media files...
```

### Step 4: Configure Application

**Stop the container to edit configuration:**
```bash
docker compose stop
```

**Edit the configuration file:**
```bash
# Linux/Mac
nano config/config.toml

# Windows - navigate to config folder and edit with any text editor
```

**Minimum required changes:**
```toml
[general]
webapikey = "YOUR_SECURE_API_KEY_HERE"  # CHANGE THIS!
themoviedb_apikey = "YOUR_TMDB_API_KEY"
omdb_apikey = "YOUR_OMDB_API_KEY"
```

See [First Run Configuration](#first-run-configuration) section below for detailed config options.

**Restart the container:**
```bash
docker compose up -d
```

### Step 5: Access Web Interface

Open your browser to: `http://localhost:9094` (or your configured port)

**Login credentials:**
- Username: `admin`
- Password: Your `webapikey` from config.toml

**Verify installation:**
- Check **System** → **Jobs** to see IMDB cache building progress
- Check **System** → **Logs** for any errors
- Dashboard should show statistics once initial setup completes

### Docker Management Commands

**View logs:**
```bash
docker compose logs -f              # Follow logs in real-time
docker compose logs --tail=100      # Show last 100 lines
```

**Restart container:**
```bash
docker compose restart
```

**Stop container:**
```bash
docker compose stop
```

**Update to latest image:**
```bash
docker compose pull                 # Pull latest image
docker compose up -d                # Recreate container with new image
```

**Remove container (keeps data):**
```bash
docker compose down                 # Stops and removes container
# Data in ./config, ./databases, ./logs is preserved
```

**Backup your data:**
```bash
# Stop container first
docker compose stop

# Backup databases and config
tar -czf go_media_backup_$(date +%Y%m%d).tar.gz ./config ./databases

# Restart container
docker compose up -d
```

## Windows Installation

### Step 1: Download Binary

1. Go to https://github.com/Kellerman81/go_media_downloader/releases
2. Download `gomedia-windows-x64.zip` (latest release)
3. Extract to desired location (e.g., `C:\go_media_downloader`)

### Step 2: Install Required Tools

The application requires these tools for full functionality:

#### FFmpeg & FFprobe (Required for video metadata)

1. Download FFmpeg from https://www.gyan.dev/ffmpeg/builds/
2. Download the **ffmpeg-release-essentials.zip** (smaller) or **ffmpeg-release-full.zip** (complete)
3. Extract the archive
4. **Option A:** Add to PATH
   - Copy `ffmpeg.exe` and `ffprobe.exe` from `bin/` folder to `C:\Windows\System32`
   - Or add the `bin/` folder to your PATH environment variable
5. **Option B:** Place in application folder
   - Copy `ffmpeg.exe` and `ffprobe.exe` to the same folder as `gomedia.exe`
6. **Option C:** Specify custom path in `config.toml`
   ```toml
   [general]
   ffprobe_path = "C:\\path\\to\\ffmpeg\\bin"
   ```

#### MediaInfo (Required for video metadata)

1. Download MediaInfo CLI from https://mediaarea.net/en/MediaInfo/Download/Windows
2. Choose **CLI (Command Line Interface)** version
3. Extract the archive
4. **Option A:** Add to PATH
   - Copy `mediainfo.exe` to `C:\Windows\System32`
5. **Option B:** Place in application folder
   - Copy `mediainfo.exe` to the same folder as `gomedia.exe`
6. **Option C:** Specify custom path in `config.toml`
   ```toml
   [general]
   mediainfo_path = "C:\\path\\to\\mediainfo"
   ```

#### Archive Extraction Tools (Required for unpacking downloads)

**7-Zip (Handles .zip, .7z, .tar, .gz, .bz2, etc.)**

1. Download 7-Zip from https://www.7-zip.org/download.html
2. Install using the installer
3. **Option A:** Default installation (recommended)
   - Installs to `C:\Program Files\7-Zip\7z.exe`
   - Application will find it automatically
4. **Option B:** Specify custom path in `config.toml`
   ```toml
   [general]
   seven_zip_path = "C:\\Program Files\\7-Zip\\7z.exe"
   ```

**UnRAR (Handles .rar files)**

1. Download UnRAR from https://www.rarlab.com/rar_add.htm
2. Extract `UnRAR.exe` from the archive
3. **Option A:** Add to PATH
   - Copy `UnRAR.exe` to `C:\Windows\System32`
4. **Option B:** Place in application folder
   - Copy `UnRAR.exe` to the same folder as `gomedia.exe`
5. **Option C:** Specify custom path in `config.toml`
   ```toml
   [general]
   unrar_path = "C:\\path\\to\\UnRAR.exe"
   ```

**Verification:**

Open Command Prompt and verify installations:
```cmd
ffmpeg -version
ffprobe -version
mediainfo --version
7z --help
unrar --version
```

### Step 3: First Run

**Option A: Double-click** `gomedia.exe`

**Option B: Command Prompt**
```cmd
cd C:\go_media_downloader
gomedia.exe
```

The application will:
- Create `config/config.toml` with defaults
- Initialize databases in `databases/`
- Start web server on port 9090

### Step 4: Configure as Windows Service (Optional)

Using NSSM (Non-Sucking Service Manager):

1. Download NSSM from https://nssm.cc/download
2. Install service:
```cmd
nssm install GoMediaDownloader "C:\go_media_downloader\gomedia.exe"
nssm set GoMediaDownloader AppDirectory "C:\go_media_downloader"
nssm set GoMediaDownloader DisplayName "Go Media Downloader"
nssm set GoMediaDownloader Start SERVICE_AUTO_START
nssm start GoMediaDownloader
```

## Linux Installation

### Step 1: Download Binary

```bash
# Choose your architecture
# For x86_64:
wget https://github.com/Kellerman81/go_media_downloader/releases/latest/download/gomedia-linux-x64.zip

# For ARM64:
wget https://github.com/Kellerman81/go_media_downloader/releases/latest/download/gomedia-linux-arm64.zip

# For ARM7 (Raspberry Pi):
wget https://github.com/Kellerman81/go_media_downloader/releases/latest/download/gomedia-linux-arm7.zip

# Extract
unzip gomedia-linux-*.zip
cd gomedia-linux-*
```

### Step 2: Install Required Tools

The application requires these tools for full functionality:

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install ffmpeg mediainfo p7zip-full unrar ca-certificates
```

**Arch Linux:**
```bash
sudo pacman -S ffmpeg mediainfo p7zip unrar
```

**RHEL/CentOS/Fedora:**
```bash
# Enable EPEL repository for additional packages
sudo dnf install epel-release
sudo dnf install ffmpeg mediainfo p7zip p7zip-plugins unrar ca-certificates
```

**Alpine Linux (for Docker alpine-based images):**
```bash
apk add --no-cache ffmpeg mediainfo p7zip unrar
```

**Tool Descriptions:**
- `ffmpeg` - Video/audio processing and metadata extraction (includes ffprobe)
- `mediainfo` - Alternative metadata extraction tool
- `p7zip-full` / `p7zip` - Archive extraction (.zip, .7z, .tar, .gz, .bz2, etc.)
- `unrar` - RAR archive extraction
- `ca-certificates` - SSL/TLS certificates for HTTPS connections

**Verification:**
```bash
ffmpeg -version
ffprobe -version
mediainfo --version
7z --help
unrar --version
```

### Step 3: Make Executable

```bash
chmod +x gomedia
```

### Step 4: Create Directory Structure

```bash
sudo mkdir -p /opt/go_media_downloader
sudo cp gomedia /opt/go_media_downloader/
sudo mkdir -p /opt/go_media_downloader/{config,databases,logs}
sudo chown -R $USER:$USER /opt/go_media_downloader
```

### Step 5: First Run

```bash
cd /opt/go_media_downloader
./gomedia
```

### Step 6: Configure as systemd Service (Recommended)

Create `/etc/systemd/system/go_media_downloader.service`:

```ini
[Unit]
Description=Go Media Downloader
After=network.target

[Service]
Type=simple
User=YOUR_USERNAME
Group=YOUR_GROUP
WorkingDirectory=/opt/go_media_downloader
ExecStart=/opt/go_media_downloader/gomedia
Restart=always
RestartSec=10

# Security hardening
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=read-only
ReadWritePaths=/opt/go_media_downloader /path/to/media /path/to/downloads

[Install]
WantedBy=multi-user.target
```

Enable and start:
```bash
sudo systemctl daemon-reload
sudo systemctl enable go_media_downloader
sudo systemctl start go_media_downloader
sudo systemctl status go_media_downloader
```

View logs:
```bash
sudo journalctl -u go_media_downloader -f
```

## First Run Configuration

### Step 1: Edit config.toml

The config file is auto-created at `config/config.toml` on first run.

**Critical settings to change immediately:**

```toml
[general]
webapikey = "CHANGE_THIS_TO_SECURE_KEY"  # IMPORTANT!
webport = "9090"  # Change if port conflicts
time_zone = "America/New_York"  # Your timezone

# API Keys - REQUIRED
themoviedb_apikey = "YOUR_TMDB_API_KEY"
omdb_apikey = "YOUR_OMDB_API_KEY"

# Optional API Keys
trakt_client_id = "YOUR_TRAKT_CLIENT_ID"
trakt_client_secret = "YOUR_TRAKT_CLIENT_SECRET"
```

### Step 2: Configure Paths

Add your media storage locations:

```toml
[[path]]
name = "Movies_HD"
path = "/media/movies"  # Linux/Docker
# path = "D:\\Movies"   # Windows

[[path]]
name = "TV_Shows"
path = "/media/tv"
```

### Step 3: Configure Download Client

Example for qBittorrent:

```toml
[[downloader]]
name = "qBittorrent"
downloadertype = "qbittorrent"
url = "http://localhost:8080"
username = "admin"
password = "adminpass"
```

See [Downloader](Downloader) wiki page for other clients.

### Step 4: Restart Application

**Docker:**
```bash
docker-compose restart
```

**Windows Service:**
```cmd
nssm restart GoMediaDownloader
```

**Linux systemd:**
```bash
sudo systemctl restart go_media_downloader
```

**Manual:**
- Stop the application (Ctrl+C)
- Restart: `./gomedia` or `gomedia.exe`

## Post-Installation Setup

### Step 1: Access Web Interface

Navigate to: `http://localhost:9090` (or your configured port)

**Login:**
- Username: `admin`
- Password: Your `webapikey` from config.toml

### Step 2: Configure Quality Profiles

1. Go to **Configuration** → **Qualities**
2. Create quality profiles for your preferences
3. Example profiles:
   - `HD-1080p` - 1080p with good codecs
   - `4K-HDR` - 2160p HDR
   - `SD-480p` - Lower quality for archival

See [Qualities](Qualities) wiki page for details.

### Step 3: Configure Media Groups

1. Go to **Configuration** → **Groups**
2. Create groups for movies and TV series
3. Link quality profiles, paths, and download clients

See [Groups](Groups) wiki page for details.

### Step 4: Add Lists

1. Go to **Configuration** → **Lists**
2. Add list sources (IMDB, Trakt, TMDB, Plex, Jellyfin)
3. Configure filters (min rating, genres, etc.)

See [Lists](Lists) wiki page for details.

### Step 5: Configure Indexers

1. Go to **Configuration** → **Indexers**
2. Add Newznab/Torznab indexers (NZBGeek, Jackett, Prowlarr, etc.)
3. Test connections

See [Indexers](Indexers) wiki page for details.

### Step 6: Set Up Schedulers

1. Go to **Configuration** → **Scheduler**
2. Configure automated tasks (RSS, searches, scans)
3. Use cron generator tool for complex schedules

See [Scheduler](Scheduler) wiki page for details.

### Step 7: Initial Data Import

The application will automatically:
1. **Build IMDB database** (first run - may take 2-6 hours)
   - Downloads and processes IMDB title database
   - Required for metadata matching
   - Progress shown in logs

2. **Import lists** (based on scheduler)
   - Pulls movies/shows from configured lists
   - Gets metadata from TMDb, OMDb, TVDB
   - Creates entries in database

3. **Scan media files** (if paths configured)
   - Scans existing media directories
   - Matches files to database entries
   - Updates quality and file information

**Monitor progress:**
- **Docker**: `docker-compose logs -f`
- **Linux**: `tail -f /opt/go_media_downloader/logs/app.log`
- **Windows**: Check `logs\app.log` in application directory
- **Web UI**: Go to **System** → **Jobs** to see running tasks

## Troubleshooting

### Application Won't Start

**Check logs:**
- Docker: `docker-compose logs`
- Linux: `sudo journalctl -u go_media_downloader`
- Windows: Check `logs\app.log`

**Common issues:**
1. **Port already in use**
   - Change `webport` in config.toml
   - Check: `netstat -an | grep 9090` (Linux/Mac)
   - Check: `netstat -an | findstr 9090` (Windows)

2. **Database locked**
   - Only one instance can run at a time
   - Kill existing process or restart system

3. **Permission denied**
   - Linux: Ensure user has write access to directories
   - Docker: Check volume mount permissions

### Can't Access Web Interface

1. **Check if service is running:**
   ```bash
   # Docker
   docker ps

   # Linux
   sudo systemctl status go_media_downloader

   # Windows
   tasklist | findstr gomedia
   ```

2. **Check firewall:**
   ```bash
   # Linux - allow port 9090
   sudo ufw allow 9090

   # Windows Firewall
   # Add inbound rule for port 9090
   ```

3. **Verify port configuration:**
   - Check `webport` in config.toml matches browser URL

### IMDB Database Build Stuck

**Symptoms:**
- CPU high for hours
- Large database file (imdb.db) growing slowly

**Solutions:**
1. **Be patient** - First build takes 2-6 hours depending on system
2. **Check disk space** - Needs 5+ GB for IMDB database
3. **Monitor logs** - Look for progress messages
4. **Restart if truly stuck** - Delete `databases/imdb.db` and restart

### No Search Results

**Check:**
1. **Indexers configured** - At least one Newznab/Torznab indexer
2. **Indexer credentials** - Test via web UI
3. **API limits** - Check indexer rate limits
4. **Quality profiles** - Ensure quality profile has indexers assigned
5. **Logs** - Look for indexer errors

### Download Client Not Working

**Verify:**
1. **Download client running** - qBittorrent, NZBGet, etc.
2. **URL correct** - Include http:// and port
3. **Credentials** - Username/password correct
4. **Network access** - Can reach download client from app
5. **Test connection** - Use web UI test button

### High Memory Usage

**Normal behavior:**
- IMDB cache: 2-4 GB RAM
- Active searches: 1-2 GB RAM

**Reduce memory:**
1. **Disable caching:**
   ```toml
   use_media_cache = false
   use_file_cache = false
   ```

2. **Reduce workers:**
   ```toml
   worker_metadata = 2
   worker_search = 2
   worker_indexer = 2
   ```

3. **Increase cache cleanup:**
   ```toml
   cache_duration = 4h
   ```

### File Permissions (Linux/Docker)

**Set correct ownership:**
```bash
# Find your user/group ID
id

# Docker - set PUID/PGID in docker-compose.yml
environment:
  - PUID=1000
  - PGID=1000

# Linux - chown directories
sudo chown -R $USER:$USER /opt/go_media_downloader
sudo chown -R $USER:$USER /path/to/media
```

## Test System (Mock Server)

`pkg/mockserver` in the source code is a stand-in for every outside service: the metadata services (TMDB, TheTVDB, OMDb, TVmaze, Trakt; OpenLibrary, Goodreads, Audible, Audnex; MusicBrainz with the Cover Art Archive, AcoustID, Last.fm, Discogs, Deezer, TheAudioDB, iTunes; AniList, Comic Vine, IGDB, TheGamesDB, ScreenScraper; OpenSubtitles; Nominatim for photo places), the media servers (Plex, Jellyfin, Emby), the indexers (Newznab and Torznab), the download clients (SABnzbd, NZBGet, qBittorrent, Transmission/Vuze, Deluge, rTorrent, aria2) and the notification services (Pushover, Pushbullet, Telegram, Join, Prowl, Pushcut, Pushsafer, Simplepush, SendGrid, Mailgun, ntfy, Gotify, Apprise, Discord, Slack, webhook, Signal and mail). With it, a test install searches, downloads, organizes and notifies like a live system, without accounts, API keys or real downloads. Use it with a separate test install, never with your real configuration and database.

**Start the mock server** (needs Go, see [Software Requirements](#software-requirements)):

```bash
cd pkg/mockserver
go run . -downloads /tmp/gmd-mock/downloads
```

| Option | Default | Meaning |
|---|---|---|
| `-addr` | `127.0.0.1:9800` | Address of the mock server and its page |
| `-smtp` | `127.0.0.1:2525` | Mail server for the `sendmail` notification (empty: off) |
| `-downloads` | empty | Folder the download clients write finished downloads to, as `<category>/<release>/` (empty: they only report them) |
| `-sample` | empty | A video file copied as the content of finished video downloads (empty: a small placeholder; the organizer needs a real video to import) |
| `-complete` | `20s` | How long a download takes |
| `-example-config` | | Prints the config.toml entries for all mocked services and exits |

**Start go_media_downloader against it** with the environment variable `GMD_MOCK_SERVER`:

```bash
GMD_MOCK_SERVER=http://127.0.0.1:9800 ./go_media_downloader
```

Every outgoing request then goes to the mock server (requests to `127.0.0.1` and `localhost` excepted); the log shows a warning at startup. Services with a fixed address (TMDB, Pushover, Slack, ...) answer under their real host name. Services you name by host in the config are given `<name>.mock` host names: `sabnzbd.mock`, `qbittorrent.mock`, `indexer.mock` (NZBs), `torznab.mock` (magnet links), `gotify.mock`, `ntfy.mock`, `webhook.mock`, `signal.mock`, `plex.mock`, `jellyfin.mock`, `emby.mock`, ... `./mockserver -example-config` prints the [general] settings (API keys, media server addresses, watched sync) and a [[downloader]], [[indexers]], [[notification]] and [[paths]] entry for each, ready to copy into the test config.

**What it knows:** an invented catalog with the same ids at every service: movies `tt7700001` to `tt7700005` (TMDB ids 770001 to 770005) and series `tt7700101` to `tt7700103` (TMDB and TheTVDB ids 770101 to 770103) with seasons, episodes and air dates around today. Books: "The Mock Manuscript" by Ada Placeholder (OpenLibrary, Goodreads); audiobooks: "The Mock Recording" by Parker Example (Audible, Audnex, with chapters); music: the album "Placeholder Sessions" by The Mock Ensemble (every music service); comics: the manga "Stub Hunter" and "Placeholder Quest" (AniList, on the list of user `mock`) and "Mock Saga" (Comic Vine); games: "Super Mock World" (SNES; IGDB, ScreenScraper) and "Stub Quest" (Sega Genesis; TheGamesDB). OpenSubtitles has a subtitle for every movie and episode, Nominatim names every position Mockhausen or Placeholder City. Plex, Jellyfin and Emby hold the catalog's movies and series, with the first movie and Mockville S01E01 watched, and remember what the app changes (watched state, favorites, the Plex watchlist, playlists, library refreshes). The indexers offer every catalog title in five qualities; any other search (books, music, audiobooks, comics, games) gets releases named after the search. Covers and images are placeholder pictures.

**A test run:** add a catalog movie in Add Media (search "Mock Heist"), search it, and watch it go to the download client, finish after `-complete`, and be organized from the `-downloads` folder (a [[paths]] entry for that folder as the group's `data_import`). The page `http://127.0.0.1:9800/_mock` lists the messages, downloads and requests that arrived; requests to services the mock doesn't know are marked red. `/_mock/messages`, `/_mock/downloads` and `/_mock/requests` give the same as JSON, `/_mock/mediaservers` the state of the media servers; the button on the page clears everything.

## Getting Help

**Resources:**
- **Wiki**: https://github.com/Kellerman81/go_media_downloader/wiki
- **Issues**: https://github.com/Kellerman81/go_media_downloader/issues
- **Logs**: Always check application logs first

**When reporting issues:**
1. Include log excerpts (sanitize API keys!)
2. Specify installation method (Docker/Windows/Linux)
3. Include config.toml relevant sections (sanitize passwords!)
4. Describe expected vs actual behavior

## Next Steps

After installation:
1. Review [General](General) settings
2. Configure [Groups](Groups) for your media
3. Set up [Lists](Lists) for automatic imports
4. Configure [Qualities](Qualities) for your preferences
5. Add [Indexers](Indexers) for searches
6. Set up [Scheduler](Scheduler) for automation
7. Explore [Web](Web) interface features

**Recommended reading order:**
1. [General](General) - Application settings
2. [Paths](Path) - Storage configuration
3. [Qualities](Qualities) - Quality profiles
4. [Groups](Groups) - Media organization
5. [Lists](Lists) - Content sources
6. [Indexers](Indexers) - Search providers
7. [Downloader](Downloader) - Download clients
8. [Scheduler](Scheduler) - Automation
