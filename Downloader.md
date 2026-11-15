# Downloader Configuration

Downloaders are the clients that handle the actual downloads. go_media_downloader supports Usenet (NZB) clients, torrent clients and a plain file download ("drone").

Releases are sent to the client **as a URL** (the indexer's download link or the magnet link) - the client fetches the file itself. Only the `drone` type downloads the NZB/torrent file into a folder.

In the web interface: **Configuration → Downloader** (`/api/admin/config/downloader`), with templates and a connection test.

![Downloader configuration](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/config-downloader.png)

## General Parameters

| Parameter | Description |
|---|---|
| **name** | Unique name, referenced by `template_downloader` in quality profiles |
| **type** | Client type (see below) |
| **enabled** | `true` to use this downloader. **Defaults to `false` when omitted** |
| **hostname** | Host name or IP (`192.168.1.10`, `nas.local`) **or** a full URL. A URL may carry `https://`, a port and a sub-path for reverse proxies, e.g. `https://example.com/qbittorrent` |
| **port** | Port of the client. Optional - leave `0` to use the type's default port (see table) or the port in the URL |
| **username** / **password** | Credentials. For API-key based clients the key goes into **password** (see table) |
| **add_paused** | Add downloads paused (default `false`). See the table for which clients support it |
| **priority** | Priority for new downloads (client specific, see below) |
| **deluge_dl_to** | Despite the name: the **download/save directory for every torrent client**. Empty keeps the client's default. For Download Station it is the shared folder path |
| **deluge_move_after** / **deluge_move_to** | Deluge only: move completed downloads to `deluge_move_to` |
| **remove_failed** | Remove downloads the client reports as failed, together with their data (default `false`). See [Download state tracking](#download-state-tracking) |

The category/label comes from the quality profile's indexer entry (`category_downloader`), not from the downloader. It is passed as qBittorrent category, SABnzbd/NZBGet category, Deluge label (Label plugin), rTorrent label (`custom1`), uTorrent label and Flood tag.

## Supported Downloader Types

| Type | Client | Media | Default port | Credentials | `add_paused` | State tracking |
|---|---|---|---|---|---|---|
| `drone` | File download to a folder | NZB, torrent | - | - | - | completed when the structure job picks it up |
| `nzbget` | NZBGet | NZB | 6789 | username / password | yes | yes |
| `sabnzbd` | SABnzbd | NZB | 8080 | password = **API key** | yes (priority -2) | yes |
| `nzbvortex` | NZBVortex ¹ | NZB | 4321 | password = **API key** (HTTPS) | no | yes |
| `qbittorrent` | qBittorrent 4.1+ | torrent, magnet | 8080 | username / password | yes | yes |
| `deluge` | Deluge (Web UI JSON-RPC) | torrent, magnet | 8112 | password (Web UI) | yes | yes |
| `transmission` | Transmission | torrent, magnet | 9091 | username / password | yes | yes |
| `vuze` | Vuze with the Web Remote plugin ¹ | torrent, magnet | 9091 | username / password | yes | yes |
| `rtorrent` | rTorrent / ruTorrent (XML-RPC over HTTP, `/RPC2`) | torrent, magnet | 5000 | username / password | no | yes |
| `aria2` | aria2 (JSON-RPC) | torrent, magnet | 6800 | password = `--rpc-secret` | yes | yes |
| `flood` | Flood | torrent, magnet | 3000 | username / password | yes | yes |
| `utorrent` | uTorrent Web UI | torrent, magnet | 8080 | username / password | yes | yes |
| `rqbit` | rqbit | torrent, magnet | 3030 | only with basic auth enabled | yes | yes |
| `tribler` | Tribler | torrent, magnet | 20100 | password = **API key** | no | yes |
| `downloadstation` | Synology Download Station ¹ | torrent, magnet | 5000 | DSM username / password | no | yes |

¹ Implemented from the client's API but not yet tested against a real installation (NZBVortex is macOS-only, Download Station needs DSM, Vuze uses the Transmission RPC). aria2, Flood, uTorrent, rqbit and Tribler were tested against their Docker images.

## Drone (File Downloader)

Saves the NZB or torrent file into the quality profile's `template_path_nzb` folder instead of sending it to a client - a "blackhole" folder another program watches.

```toml
[[downloader]]
name = "blackhole"
type = "drone"
enabled = true
```

## NZBGet

* **priority**: `-100` very low, `-50` low, `0` normal, `50` high, `100` very high, `900` force

```toml
[[downloader]]
name = "nzbget"
type = "nzbget"
hostname = "192.168.1.100"
port = 6789
username = "nzbget"
password = "your_password"
enabled = true
add_paused = false
priority = 0
```

## SABnzbd

* **password**: the SABnzbd **API key** (Config → General), not the web password
* **priority**: `-100` default (category), `-1` low, `0` normal, `1` high, `2` force
* **add_paused**: adds the job with priority `-2` (Paused), which replaces the `priority` setting

```toml
[[downloader]]
name = "sabnzbd"
type = "sabnzbd"
hostname = "192.168.1.100"
port = 8080
password = "your_api_key"
enabled = true
```

## NZBVortex

* **password**: the NZBVortex API key; the connection always uses HTTPS

```toml
[[downloader]]
name = "nzbvortex"
type = "nzbvortex"
hostname = "192.168.1.20"
port = 4321
password = "your_api_key"
enabled = true
```

## qBittorrent

Requires qBittorrent 4.1 or later.

```toml
[[downloader]]
name = "qbit"
type = "qbittorrent"
hostname = "192.168.1.100"
port = 8080
username = "admin"
password = "your_password"
deluge_dl_to = "/downloads/incomplete"   # save path, optional
enabled = true
```

## Transmission and Vuze

`hostname` may be the bare host (the RPC path `/transmission/rpc` is added) or the full RPC URL. Vuze is driven through the same Transmission RPC (Web Remote plugin) - use `type = "vuze"`.

* **priority**: `-2`/`-1` = low, `0` = normal, `1`/`2` = high bandwidth priority

```toml
[[downloader]]
name = "transmission"
type = "transmission"
hostname = "http://192.168.1.100:9091/transmission/rpc"
username = "admin"
password = "your_password"
deluge_dl_to = "/downloads/incomplete"
enabled = true
```

## Deluge

Connects to the **Deluge Web UI** (JSON-RPC, default port 8112) - not to the daemon port 58846. The password is the Web UI password. Deluge has no per-torrent priority, so `priority` is ignored. The category is set as label when the Label plugin is enabled.

```toml
[[downloader]]
name = "deluge"
type = "deluge"
hostname = "192.168.1.100"
port = 8112
password = "deluge"
deluge_dl_to = "/downloads/incomplete"
deluge_move_after = true
deluge_move_to = "/downloads/complete"
enabled = true
```

## rTorrent / ruTorrent

Uses XML-RPC over HTTP at `<hostname>/RPC2` (a sub-path in the hostname URL is kept, e.g. `https://example.com/rutorrent` → `/rutorrent/RPC2`). `add_paused` is not supported.

```toml
[[downloader]]
name = "rtorrent"
type = "rtorrent"
hostname = "192.168.1.100"
port = 5000
deluge_dl_to = "/downloads/incomplete"
enabled = true
```

## aria2

* **password**: the `--rpc-secret` of aria2
* **hostname** may carry the RPC path; default is `/jsonrpc`
* aria2 cannot delete data of a failed download (`remove_failed` only removes the job)

```toml
[[downloader]]
name = "aria2"
type = "aria2"
hostname = "192.168.1.100"
port = 6800
password = "rpc_secret"
deluge_dl_to = "/downloads"
enabled = true
```

## Flood

The category is added as a Flood tag.

```toml
[[downloader]]
name = "flood"
type = "flood"
hostname = "192.168.1.100"
port = 3000
username = "flood"
password = "your_password"
enabled = true
```

## uTorrent

Uses the uTorrent Web UI (`/gui/`). The category is set as label.

```toml
[[downloader]]
name = "utorrent"
type = "utorrent"
hostname = "192.168.1.100"
port = 8080
username = "admin"
password = "your_password"
enabled = true
```

## rqbit

Username/password are only needed when rqbit's HTTP basic auth is enabled.

```toml
[[downloader]]
name = "rqbit"
type = "rqbit"
hostname = "192.168.1.100"
port = 3030
enabled = true
```

## Tribler

* **password**: the Tribler API key (required). `add_paused` is not supported.

```toml
[[downloader]]
name = "tribler"
type = "tribler"
hostname = "192.168.1.100"
port = 20100
password = "your_api_key"
enabled = true
```

## Synology Download Station

Torrents only. Use your DSM account; `deluge_dl_to` is the shared folder path (e.g. `downloads/movies`). Removing a failed download always deletes its data.

```toml
[[downloader]]
name = "synology"
type = "downloadstation"
hostname = "https://nas.local"
port = 5001
username = "dsm_user"
password = "your_password"
deluge_dl_to = "downloads"
enabled = true
```

## Download State Tracking

Every release sent to a client is recorded in the media type's history table (`movie_histories`, `serie_episode_histories`, `book_histories`, `audiobook_histories`, `album_histories`) together with the client name and the client's download ID. The **Check Downloads** job (scheduler: `interval_download_check` / `cron_download_check`, default every 2 minutes) asks every client with open downloads for their state and updates the history row:

| State | Meaning |
|---|---|
| `added` | Sent to the client |
| `downloading` | The client is transferring it (progress is stored) |
| `completed` | The client has all data (seeding counts as completed) |
| `failed` | The client gave up on it - the item's last scan is reset so the next search picks another release |
| `removed` | The download disappeared from the client before completing (after 15 minutes) |
| `processed` | The structure job organized the files |
| `rejected` | The structure job refused the files (wrong runtime, language, lower quality, no match, ...) - the item is searched again unless the library already has equal or better quality |

With `remove_failed = true` a failed download is removed from the client together with its data. Without it, the download stays in the client for you to look at.

Downloads whose add call returned no ID are matched by release name. Rows older than 30 days are no longer checked. The `drone` type has no client to ask; its rows go to `processed`/`rejected` when the structure job handles the files. The check job is not recorded in the job history.

## Testing a Downloader

The downloader configuration page (`/api/admin/config/downloader`) has a **Test** button per entry that connects and logs in with the entered settings, before saving. The Setup Wizard has the same test.

## Integration with Quality Profiles

Downloaders are linked to media through the quality profile's indexer entries:

```toml
[[quality.indexers]]
template_indexer = "nzbgeek"
template_downloader = "sabnzbd"      # name of a [[downloader]]
template_regex = "en"
template_path_nzb = "movies_nzb"     # folder for drone downloads
category_downloader = "Movies"       # category/label in the client
```

Different indexers can use different downloaders, categories and paths. See [Qualities](Qualities) for all options.

## Tips

1. **Multiple downloaders**: configure as many as you like, of the same or different types
2. **Reverse proxies**: put the full URL with sub-path into `hostname`
3. **Paths**: `deluge_dl_to` is passed to every torrent client as save path - the path must be valid on the client's side (e.g. inside its container)
4. **Paused**: `add_paused = true` lets you review downloads before they start
