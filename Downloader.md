# Downloader Types

General Parameters - all required!:
* Name: Name of Template
* type: one of the accepted downloader types
* enabled: state of the template - will it be used or not

## Drone

File Downloader - Saves NZB/Torrent to directory
No Specific Configuration needed here
Paths will configured in the quality Template

Example:
`[[downloader]]
name="en"
type="drone"
enabled=true`

## Nzbget

Send NZB directly to Nzbget
Category will be configured in the quality template

Parameters:
* hostname: Enter host of nzbget in the form: <server>:<port>
* username: Enter your nzbget username
* password: Enter your nzbget password
* add_paused (optional): Should the nzbs be added as paused downloads?
* priority (optional): -100 (very low), -50 (low), 0 (normal), 50 (high), 100 (very high), 900 (force)

Example:
```
[[downloader]]
name="nzbget"
type="nzbget"
hostname="192.168.1.1:6789"
username="admin"
password=""
enabled=true
add_paused=false
priority=0
```

## Sabnzbd

Send NZB directly to Sabnzbd
Category will be configured in the quality template

Parameters:
* hostname: Enter host of sabnzbd in the form: <server>:<port>
* password: Enter your sabnzbd apikey
* add_paused (optional): Should the nzbs be added as paused downloads?
* priority (optional): -100 = Default Priority (of category), -3 = Duplicate, -2 = Paused, -1 = Low Priority, 0 = Normal Priority, 1 = High Priority, 2 = Force

Example:
```
[[downloader]]
name="sabnzbd"
type="sabnzbd"
hostname="192.168.1.1:8080"
password=""
enabled=true
add_paused=false
priority=0
```

## Deluge

Send Torrent/Magent directly to Deluge
Category will be configured in the quality template

Parameters:
* hostname: Enter host of deluge in the form: <server>:<port>
* password: Enter your deluge  apikey
* add_paused (optional): Should the nzbs be added as paused downloads?
* priority (optional): -100 (very low), -50 (low), 0 (normal), 50 (high), 100 (very high), 900 (force)
* deluge_dl_to: Download incomplete to path
* deluge_move_after (optional): Move Downloads to after finish? true-false
* deluge_move_to (optional): Move Downloads after finish - path

Example:
```
[[downloader]]
name="deluge"
type="deluge"
hostname="192.168.1.1"
port=58846
username=""
password=""
enabled=true
add_paused=false
priority=0
deluge_dl_to="/downloads/incomplete"
deluge_move_after=true
deluge_move_to="/Download/complete"
priority=0
```

## qBittorrent

Send Torrent/Magent directly to qBittorrent (only Version 4.1+ supported)
Category will be configured in the quality template

Parameters:
* hostname: Enter host of qBittorrent
* username: Enter your qBittorrent username
* password: Enter your qBittorrent password
* add_paused (optional): Should the nzbs be added as paused downloads?
* deluge_dl_to: Download incomplete to path

Example:
```
[[downloader]]
name="qbit" 
type="qbittorrent"
hostname="192.168.1.1"
port=8080 # Daemon Port
username="localclient"
password="" #Password
enabled=true
add_paused=false
deluge_dl_to="/downloads/incomplete"
```

## Transmission

Send Torrent directly to Transmission

Parameters:
* hostname: Enter url of transmission rpc in the form: "http://localhost:9091/transmission/rpc"
* username: Enter your transmission username
* password: Enter your transmission password
* add_paused (optional): Should the nzbs be added as paused downloads?
* deluge_dl_to: Download incomplete to path

Example:
```
[[downloader]]
name="Transmission"
type="transmission"
hostname="http://localhost:9091/transmission/rpc"
username=""
password=""
enabled=true
add_paused=false
deluge_dl_to="/downloads/incomplete"
```