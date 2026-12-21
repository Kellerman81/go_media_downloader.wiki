# Apps and devices

Besides the web interface, the library can be used from apps and devices. Each access is switched on in the general settings (`[general]`, or **Configuration → General → Apps and Devices**). The login is that of the web interface; an account needs the **Apps and devices** right (Users page), and it sees only its media groups.

| Access | Address | For | Setting |
|---|---|---|---|
| WebDAV | `<web address>/dav` | Infuse, VLC, nPlayer, Owlfiles, FE File Explorer, Cyberduck, WinSCP, Finder, Explorer, file managers | `serve_webdav` |
| Jellyfin API | `<web address>/jellyfin` | Jellyfin apps (mobile, TV), Infuse, Swiftfin, Findroid, Streamyfin, Fladder, Finamp, Jellyfin's web client | `serve_jellyfin` |
| Audiobookshelf API | `<web address>/audiobookshelf` | the Audiobookshelf app (Android, iPhone), Plappa, BookPlayer, NovelWave, ShelfPlayer, Prologue, AudioBooth, Absorb, Fable Frog, Lissen, yaabsa (Windows, Linux) | `serve_audiobookshelf` |
| Subsonic API | `<web address>/subsonic` | play:Sub, Substreamer, Amperfy, Narjo, Symfonium, Ultrasonic, Tempo, DSub, Feishin, Supersonic | `serve_subsonic` |
| OPDS | `<web address>/opds` | KOReader, Readest, Moon+ Reader, Librera, PocketBook, KyBook 3, Thorium, Foliate, Panels | `serve_opds` |
| DLNA/UPnP | announced in the network | smart TVs, consoles, VLC, BubbleUPnP, Kodi, other DLNA players | `serve_dlna` |

## Settings

* **serve_webdav**: Shares the folders of the media groups read-only over WebDAV at `<web address>/dav`. With the download right also the picture folders (read-only), with the upload right a writable folder `Upload` with the account's upload folders (see [Photos](Photos)). For phone sync apps there is also a personal address without a password, independent of this setting (see [Photos](Photos#photo-sync-from-the-phone)). Default: `false`
* **serve_jellyfin**: Answers the part of the Jellyfin API apps need to browse and play. Movies, series, music and audiobooks of the account's media groups, in the account's language, with watched state and resume positions shared with the Library; playlists and favorites; genres, cast, trailers, similar titles, box sets; lyrics. Video the app can't play is converted (HLS) like in the Library player. Jellyfin's own web client is downloaded on first use and served under `/jellyfin/web`. Default: `false`
* **serve_audiobookshelf** enables audiobook browsing and playback with resume positions shared with the Library. Default is `false`.
* **serve_subsonic**: Answers the Subsonic API for music apps. Default: `false`
* **serve_opds**: Offers the books and comics of the account's media groups as an OPDS catalog (comics as CBZ/CBR/CB7/PDF/EPUB downloads, listed by series and number). Default: `false`
* **serve_dlna**: Announces a DLNA/UPnP media server in the local network (SSDP on UDP port 1900). DLNA has no login: only devices in the local network are answered (no requests through a reverse proxy), and it shows the media groups of `dlna_user`. In Docker it needs host networking, otherwise the announcements don't leave the container. Default: `false`
* **dlna_user**: Account whose media groups the DLNA server shows; DLNA players don't change its watched state. Empty: all media groups. Example: `"family"`
* **dlna_url**: Address (scheme, IP, port) the DLNA server announces. Empty: the address of the network interface a device asks on, with the web port. Set it when the devices can't reach that address (another port mapping). Example: `"http://192.168.1.10:9090"`
* **server_name**: Name of this server in Jellyfin apps and on DLNA devices. Default: `Media Downloader`

## Login in the apps

* **Server address**: the address of the web interface plus the path from the table, e.g. `https://media.example.org/jellyfin` or `https://media.example.org/subsonic` (without `/rest` - the apps add it).
* In plappa, choose **Audiobookshelf** as the server type and enter the base URL, for example `https://media.example.org/audiobookshelf`. The app adds the login and API paths. BookPlayer, NovelWave and other Audiobookshelf apps take the same address. Apps stream the parts (by the file address of a track, or like BookPlayer by the playback session's track address `/public/session/<session>/track/<n>`, which needs no login: the session, valid 48 hours, names the account), sync positions they played offline, and may download a book as a ZIP for offline listening when the account has the download right.
* **Subsonic**: switch on the app's **legacy authentication** (the password itself is sent). Subsonic's token login needs the plain password on the server; accounts' passwords are stored as hashes, so the token login only works for the built-in `admin` login (password = `webapikey`).
* **Subsonic and Now Playing**: a song an app streams shows in **Now Playing** until its length has passed (apps report no position; it is estimated), and the next song of the same app replaces it. The history counts a song when the app scrobbles it.
* **Plays from apps**: Jellyfin and Audiobookshelf apps report their playback. Now Playing shows it, and the account's history and the play statistics count a play once 5% of the file has been played, like in the Library player. Subsonic apps count a song when they scrobble it. Positions an Audiobookshelf app syncs from offline listening update the resume point only.
* The **Help** page (**Apps and devices**) starts with **Which app for what**: a row per kind of media the account has (movies, series, music, audiobooks, books, comics, photos) with its groups and the servers that play it, the best fit first (music: Subsonic, audiobooks: Audiobookshelf, books and comics: OPDS, movies and series: Jellyfin; then Jellyfin, DLNA and WebDAV). Below, a card per server that is switched on and serves something of the account's, with what it serves, the account's address and the steps for each app, with download buttons per platform (Windows, macOS, Linux; the App Store and Google Play page for iPhone/iPad and Android) where the app exists there. **My Account → Apps and devices** shows the addresses and links there.
* **Behind a reverse proxy** (Traefik, nginx, …): the paths `/dav`, `/jellyfin`, `/audiobookshelf`, `/subsonic`, `/opds`, `/photosync` and `/gallerydav` must be passed to the program like the web interface (`/`, `/admin`, `/library`, …, `/api`). WebDAV also needs the methods `PROPFIND`, `PROPPATCH`, `MOVE`, `COPY`, `MKCOL` and `DELETE` passed (`PROPPATCH` carries the file dates of sync apps).

## Desktop player and TV mode

* **Desktop player** (`go_media_player`, Linux and Windows): opens the end-user pages (Library, Photos, Games, Calendar, Add Media, own account) in an app window of Edge/Chrome/Chromium with its own profile - no admin pages, a narrow icon sidebar, no footer. `?app=0` in the address switches back.
* **TV mode** (`?tv=1` once in the address, kept in a cookie): app mode plus remote-control navigation (arrow keys, Enter, Back) and a 10-foot layout, for a TV browser or a TV box.

## Chromecast and AirPlay

The Library player has **Cast** and **AirPlay** buttons. The device loads the file from the web server under URLs signed for one file (valid 12 hours).

* Chromecast works in Chrome and Edge (in Brave after switching on *Media Router* under `brave://settings/extensions`), and needs the web interface opened over **HTTPS**; the Chromecast then also loads over HTTPS, so it needs a certificate it trusts (e.g. Let's Encrypt) and a name it can resolve (Chromecasts often ask Google's DNS: a name only your router knows doesn't work).
* AirPlay works in Safari on Mac, iPhone and iPad.
* **cast_url** (`[general]`): scheme, host and port of the web server as the device reaches it, when that differs from the address you open the web interface with. Example: `"https://media.example.org"`
