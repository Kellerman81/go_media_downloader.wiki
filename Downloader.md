# Downloader Configuration

Downloaders are the clients that handle actual file downloads. go_media_downloader supports both Usenet (NZB) and torrent download clients.

## General Parameters

All downloaders require these parameters:

* **name**: Unique identifier for the downloader
* **type**: Downloader client type
* **enabled**: Enable or disable this downloader (`true`/`false`)

## Supported Downloader Types

1. **Drone** - Direct file downloader (saves NZB/torrent files to directory)
2. **SABnzbd** - Popular Usenet/NZB downloader
3. **NZBGet** - Efficient Usenet/NZB downloader
4. **qBittorrent** - Torrent client (v4.1+ required)
5. **Transmission** - Lightweight torrent client
6. **Deluge** - Full-featured torrent client
7. **rTorrent** - Advanced torrent client with ruTorrent web UI

## Drone (File Downloader)

Saves NZB or torrent files directly to a directory instead of sending to a download client. Useful for manual downloading or integration with other tools.

**Configuration:**
- No additional parameters required
- Download paths configured in quality templates

**Example:**
```toml
[[downloader]]
name = "file_downloader"
type = "drone"
enabled = true
```

## NZBGet

Sends NZB files directly to NZBGet for downloading.

**Parameters:**
* **hostname**: NZBGet server address in format `server:port`
* **username**: NZBGet username
* **password**: NZBGet password
* **add_paused**: Add downloads in paused state (optional, default: `false`)
* **priority**: Download priority (optional, default: `0`)
  * `-100` = Very Low
  * `-50` = Low
  * `0` = Normal
  * `50` = High
  * `100` = Very High
  * `900` = Force

**Example:**
```toml
[[downloader]]
name = "nzbget"
type = "nzbget"
hostname = "192.168.1.100:6789"
username = "admin"
password = "your_password"
enabled = true
add_paused = false
priority = 0
```

## SABnzbd

Sends NZB files directly to SABnzbd for downloading.

**Parameters:**
* **hostname**: SABnzbd server address in format `server:port`
* **password**: SABnzbd API key (not your web interface password)
* **add_paused**: Add downloads in paused state (optional, default: `false`)
* **priority**: Download priority (optional, default: `0`)
  * `-100` = Default Priority (uses category default)
  * `-3` = Duplicate
  * `-2` = Paused
  * `-1` = Low Priority
  * `0` = Normal Priority
  * `1` = High Priority
  * `2` = Force

**Example:**
```toml
[[downloader]]
name = "sabnzbd"
type = "sabnzbd"
hostname = "192.168.1.100:8080"
password = "your_api_key_here"
enabled = true
add_paused = false
priority = 0
```

## qBittorrent

Sends torrents or magnet links to qBittorrent (version 4.1 or later required).

**Parameters:**
* **hostname**: qBittorrent server address (no port in hostname)
* **port**: Web UI port number
* **username**: qBittorrent Web UI username
* **password**: qBittorrent Web UI password
* **add_paused**: Add downloads in paused state (optional, default: `false`)
* **deluge_dl_to**: Download directory path (optional)

**Example:**
```toml
[[downloader]]
name = "qbit"
type = "qbittorrent"
hostname = "192.168.1.100"
port = 8080
username = "admin"
password = "your_password"
enabled = true
add_paused = false
deluge_dl_to = "/downloads/incomplete"
```

## Transmission

Sends torrent files to Transmission for downloading.

**Parameters:**
* **hostname**: Full RPC URL including path (e.g., `http://localhost:9091/transmission/rpc`)
* **username**: Transmission username (if authentication enabled)
* **password**: Transmission password (if authentication enabled)
* **add_paused**: Add downloads in paused state (optional, default: `false`)
* **deluge_dl_to**: Download directory path (optional)

**Example:**
```toml
[[downloader]]
name = "transmission"
type = "transmission"
hostname = "http://192.168.1.100:9091/transmission/rpc"
username = "admin"
password = "your_password"
enabled = true
add_paused = false
deluge_dl_to = "/downloads/incomplete"
```

## Deluge

Sends torrents or magnet links to Deluge for downloading.

**Parameters:**
* **hostname**: Deluge server address (no port in hostname)
* **port**: Deluge daemon port (typically 58846)
* **username**: Deluge username (optional, leave empty if not required)
* **password**: Deluge password
* **add_paused**: Add downloads in paused state (optional, default: `false`)
* **priority**: Download priority (optional, default: `0`)
  * `-100` = Very Low
  * `-50` = Low
  * `0` = Normal
  * `50` = High
  * `100` = Very High
  * `900` = Force
* **deluge_dl_to**: Incomplete downloads directory path
* **deluge_move_after**: Enable automatic move after completion (optional, default: `false`)
* **deluge_move_to**: Completed downloads directory path (only used if `deluge_move_after` is `true`)

**Example:**
```toml
[[downloader]]
name = "deluge"
type = "deluge"
hostname = "192.168.1.100"
port = 58846
username = ""
password = "your_password"
enabled = true
add_paused = false
priority = 0
deluge_dl_to = "/downloads/incomplete"
deluge_move_after = true
deluge_move_to = "/downloads/complete"
```

## rTorrent

Sends torrents to rTorrent/ruTorrent for downloading.

**Parameters:**
* **hostname**: rTorrent server address (no port in hostname)
* **port**: SCGI/RPC port (typically 5000)
* **username**: Username (if authentication enabled)
* **password**: Password (if authentication enabled)
* **add_paused**: Add downloads in paused state (optional, default: `false`)
* **deluge_dl_to**: Download directory path (optional)

**Example:**
```toml
[[downloader]]
name = "rtorrent"
type = "rtorrent"
hostname = "192.168.1.100"
port = 5000
username = ""
password = ""
enabled = true
add_paused = false
deluge_dl_to = "/downloads/incomplete"
```

## Configuration Tips

1. **Multiple Downloaders**: You can configure multiple downloaders of the same or different types
2. **Download Categories**: Categories are configured per-indexer in quality templates, not in downloader configuration
3. **Authentication**: Always use strong passwords and enable authentication on your download clients
4. **Network Access**: Ensure the go_media_downloader server can reach your download clients on the network
5. **Priority Levels**: Use priority settings to control which downloads get bandwidth first
6. **Paused Downloads**: Use `add_paused=true` to review downloads before they start
7. **Path Configuration**: For torrent clients, configure download paths to organize your downloads

## Integration with Quality Templates

Downloaders are linked to media via quality templates. In your quality template configuration, you specify which downloader to use for each indexer:

```toml
[[quality_indexer]]
indexer = "your_indexer_name"
template_downloader = "your_downloader_name"  # Links to downloader by name
template_path = "your_path_name"
```

This allows different indexers to use different downloaders and paths as needed.
