# Photos

The **Photos** page shows the pictures of your picture folders: a grid by date with albums, filters, a viewer, tags and persons, share links and uploads. Files are only read - the program never changes, moves or renames a picture. Two exceptions: an account deleting a picture of its own upload folder, and the conversion of new uploads.

## Setup

1. Add a [[paths]] entry for each picture folder (only `name` and `path` are needed; `blocked` skips folders and files whose path contains one of its words, `min_size` skips smaller files in MB).
2. Add a picture group in `config.toml` (or under **Configuration → Media → Picture Groups**):

```toml
[[media.pictures]]
name = "Family"

[[media.pictures.data]]
template_path = "photos_family"      # the [[paths]] entry with the pictures

[[media.pictures.data_import]]
template_path = "photos_upload"      # optional: where uploads go
```

3. Give accounts the group: on the **Users** page add `picture_Family` to their media groups (admins see every group).

The folders are scanned once after the start and then every `photo_scan_hours`; the Photos page also has a **Scan now** button.

Supported formats: JPEG, PNG, GIF, WebP, AVIF, HEIC/HEIF, TIFF, BMP. Pictures are shown from WebP thumbnails made with ffmpeg (kept next to the cover cache); HEIC, TIFF, BMP and very large files also get a big WebP for the viewer, since browsers can't show them directly. For HEIC, HEIF and AVIF previews, Photos tries libheif first so files with grayscale auxiliary images retain the color of the main picture. The Docker image includes `heif-dec`. Other installs need `libheif-examples` (which provides `heif-convert` on older versions) on the PATH. Tone-mapped HDR HEIC files require a libheif version that can decode their primary image. Both the grid and viewer use that decoder for these files. If you update the application binary inside an existing container, verify that the decoder is installed inside that container. A damaged JPEG that ffmpeg can't decode gets its picture with the decode errors ignored, or else from the small preview cameras store in the EXIF data; if neither works it shows a placeholder, and the error is logged once (`logs/media_photos.log`) until the file changes or the program restarts.

## Settings ([general])

* **photo_scan_hours**: How often the picture folders are scanned (and once after the start). A scan only reads new or changed files: date, camera, GPS position, tags and persons of XMP sidecars; removed pictures are dropped and thumbnails made ahead. Default: `12`
* **photo_place_lookup**: Place names (town and country) for pictures with a GPS position, to filter and search by.
  * `osm`: asks OpenStreetMap's Nominatim service - at most one request per second, every position rounded to about 1 km and asked once, the answers kept in the database. The positions leave your network.
  * `off`: no place names; the viewer still shows the position on a map.
  * Default: `osm`
* **photo_map_tiles**: Tile server of the photo maps (Map, the small map in the details, setting a place), an address with `{z}`, `{x}` and `{y}`. Empty: OpenStreetMap's (`https://tile.openstreetmap.org/{z}/{x}/{y}.png`). The server loads the tiles with the app's User-Agent and keeps them a week in `cache/photos/tiles` (a folder per tile server); the browser only talks to this server. OpenStreetMap refuses networks it has blocked (its answer is an *Access blocked* picture): then the tiles come from the German OpenStreetMap community's server (`https://tile.openstreetmap.de/{z}/{x}/{y}.png`, German map labels) for an hour before OpenStreetMap's is tried again, and the log warns once an hour. A tile server set here is used alone; mind its terms (attribution, usage limits, an API key in the address).
* **photo_public**: Allows public albums, pages without a login (see [Public albums](#public-albums)). Default: `false`
* **photo_ai_url**: Address of the machine-learning container of [Immich](https://immich.app/) (`ghcr.io/immich-app/immich-machine-learning`, port 3003), running locally. With it the scan also tags what a picture shows (beach, dog, snow, … - CLIP compares the picture with a list of words) and finds faces; faces that look alike are grouped into persons, which you name on the Photos page. The container downloads its models on first use; a GPU isn't needed but helps with many pictures. Example: `"http://192.168.1.10:3003"`. Default: empty (no AI tags)

Example of the Immich machine-learning container:

```yaml
services:
  immich-ml:
    image: ghcr.io/immich-app/immich-machine-learning:release
    ports:
      - 3003:3003
    volumes:
      - ./model-cache:/cache
    restart: unless-stopped
```

## What is read from the files

* **Date**: EXIF date taken; without one the date of an XMP sidecar, else the file name (`IMG_20240612_…`, `2024-06-12 …`), else the file date. The details show where the date came from.
* **Camera and lens**, size, orientation
* **GPS position** → place name (with `photo_place_lookup = "osm"`)
* **XMP** (embedded, or sidecars of darktable, digiKam, Lightroom, Picasa, …): rating, keywords (become tags), persons of face regions (become persons)
* **Videos** (`.mp4`, `.mov`, `.m4v`, `.3gp`, `.webm`, `.mkv`, `.avi`, `.mts`, `.m2ts`, `.mpg`) are listed with the pictures, read with ffprobe: picture size (turned as they play), date (the phone's local recording date, else the recording time, the name, the file date), camera and GPS position. Their grid and viewer picture is a frame.
* **Live photos**: the short clip an iPhone records with a still (`IMG_1234.HEIC` or `.JPG` with `IMG_1234.MOV` next to it) isn't listed on its own; the still gets a **LIVE** mark.

## The Photos page

* **Grid** by date, newest or oldest first; loads more while you scroll; **By month** (default), **By week** or **By day** sets the headings between the pictures (a week shows its number and its Monday to Sunday dates, a day its weekday and date)
* **Folders**: every folder is a filter value, and the main folders of a group as a whole too
* **Filters**: folder, album, year, month, place, person, tag, content (AI), camera, favorites; a search over file name, place, person and tag. Each filter (except the sort) is a list of checkboxes: tick several values to see the pictures with any of them (two folders, 2023 and 2025, …); **All …** at the top of the list clears it. The lists show what the other filters leave, with the number of pictures, and stay open while you tick. Clicking a folder, tag or person in the viewer filters by that value alone. **Reset filters** clears the search, every filter and the sort order at once.
* **Picture menu**: right click on a picture (a long press on phones) or its **⋮**: **Open**, **Download** (the original), **Share**, add or remove the favorite (every account has its own; the **favorites** filter shows the account's, a share link has none); admins also **Delete** (where a picture may be deleted). Tags and persons are added in the viewer's info panel.
* **Viewer**: ← and → go through the pictures, Space starts the slideshow, I shows the details (date, camera, settings, size, place, tags, persons; a picture with a GPS position shows a small map of it in the panel (tiles from `photo_map_tiles`) and a link to the full map on openstreetmap.org), F marks a favorite; **Download the original**, **Share**, and **Delete** (see uploads). Where visitors may vote (public albums, galleries, share links that allow it) the **thumbs up** and **thumbs down** with their counts also sit in the viewer's top row, next to the details button; they and the buttons in the details are the same vote. Videos have no picture-in-picture button.
* **From visitors** (in the details, I): what visitors of public albums, group galleries and share links left on the picture: the number of thumbs up and down and every comment with its name, date and where it was written (album, gallery or share link). Every account that sees the picture reads it; admins get the link to the gallery or share link and **Delete** for each comment.
* **Videos** play in the viewer (with a ▶ mark in the grid): through the player, as the file when the browser can play it, else converted (e.g. an iPhone's HEVC video; converted streams start at the beginning). The slideshow waits for a playing video and goes on at its end. A shared link plays its videos as they are. **Live photos**: the **LIVE** button (or L) plays the clip over the picture and shows the picture again at its end; the clip is converted once to an H.264 MP4 in the photo cache (`cache/photos/live`), so every browser plays it. Videos and live photos start when you open them. **My Account → Playback → Library → Load videos and live photos stopped** makes them wait for the play button (live photos: LIVE); a slideshow still plays them.
* **Chromecast**: in Chrome and Edge, with the web interface opened over HTTPS, the viewer shows a Chromecast button while a Chromecast is in the network. Once connected, the TV shows the picture of the viewer and follows it: go through the pictures by hand with ← and →, or start the slideshow (Space, a new picture every 5 seconds) for an automatic one, e.g. for the holiday pictures. The browser tab drives the show, so keep it open; the button again ends it. The device loads the pictures from URLs signed for each picture (valid 12 hours), from `cast_url` when set (see [General](General)); AVIF and pictures the viewer converts are sent as the viewer's WebP picture.
* **Rotate left / Rotate right**: turn the displayed picture 90° in either direction. The viewer remembers each picture’s rotation while the page is open. Downloads still use the original picture.
* **Map**: the **Map** button shows above the grid where the pictures were taken (pictures with a GPS position or one set by hand), for the current filters (folder, year, person, …). Zoomed out it shows a marker per country, then per place (city), close up per spot; each marker is a picture of it with the number of pictures. Click a marker to see its pictures in the grid below; the blue chip next to the button names it, its × shows all again. The map stays open on the next visit. The server loads its tiles (see `photo_map_tiles`) and keeps them a week in the photo cache.

![The photo map](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/photos-map.png)

* **Notes and diary**: the viewer's details (I) end with **Notes**: on *this picture*, *this day* and the picture's *folder*. Every account that sees the picture reads them and adds its own (**Add a note**); a note is changed or deleted by its author or an admin. An account with only some folders of the group writes notes only on what it sees. The **Diary** button opens the photo diary (`/photos/diary`): the days with notes, newest first, each with the day's notes, all its pictures (they open the viewer) and the notes on them; 20 days a page. A picture's notes are removed with the picture.
* **Set the place** (admins): **Set the place…** in the details, or **Place…** in the selection bar for the selected pictures, opens a dialog with a place search (OpenStreetMap's Nominatim) and a map; click a search result or the map to set the position, then **Save**. This gives pictures without GPS (scans, old cameras) a place and corrects wrong ones. The details mark such a position *set by hand*, and scans keep it; **Use the file's position** removes it again (the next scan reads the file's own). The place name comes from `photo_place_lookup = "osm"`, else from the search result. The map's tiles come through the server like on the photo map.
* **Albums**: **Albums** (`/photos/albums`) lists the group's albums with a cover, the number of pictures, the kind and the owner. An album is either
  * a **filter**: **Save as album** on the Photos page keeps the filters chosen (folders, years, places, persons, tags, search, …); new pictures that match appear in it, or
  * **chosen pictures**: **Add to album…** in the selection bar (**Select**) or in a picture's menu adds them to an album of chosen pictures or a new one; **New album** on the Albums page makes an empty one.

  An album is **Only me** (its owner's) or **Everyone who sees the pictures**: every account with the group, and accounts with only some folders of it see the album's pictures in those folders. With `photo_public` on, admins and accounts with the share right can also choose **Public: everyone, without a login** (see [Public albums](#public-albums)). The album page shows its pictures like the Photos page (viewer, map of the selection, …); its owner or an admin changes name, description and who sees it (**Edit…**), removes pictures (**Remove from this album** in the picture menu, albums of chosen pictures only), picks the cover (**Use as album cover**; else the newest picture) and deletes it (**Delete**; the pictures stay). **Share…** makes a share link of the album with its name as title; a link of a filter album also shows pictures added later. Deleted pictures leave their albums.
* **Tags and persons**: admins add tags and persons in the viewer's info panel; **Persons** (`/photos/persons`) lists the face groups the AI found - name a group to tag its pictures, the same name for two groups merges them
* **Faces in the info panel** (admins): the viewer's info panel shows the faces found in the picture. Unknown ones have a yellow frame; typing a name there names all faces that look alike. A wrong name is corrected by typing another one, which moves only this face (to the person of that name, or a new one); an empty name makes it an unknown person again. Not while an AI analysis is running.
* **AI analysis**: runs after each scan and on request (**Analyze now**); it shows under Jobs as *Analyze Photos*

![The Photos page](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/photos.png)

## Uploads

Accounts with the **upload** right put pictures and videos - or a whole folder with its subfolders - into their own folder of a picture group: `<the group's data_import folder>/<account name>/`, optionally into a subfolder. The group is scanned right after the upload, so the pictures show up.

With `convert_image` / `convert_video` on the group's `data_import`, new uploads are converted before the scan reads them, for example HEIC to JPEG (`convert_image = "jpg"`, `convert_from = ["heic"]`). JPEGs keep date, camera, position and tags, and the original goes to `convert_originals` or is deleted. See [Groups](Groups#import-paths-data_import) for the templates.

* Uploaders can delete pictures of their own folder in the viewer (admins any picture); the file is removed from the disk.
* Over WebDAV the own folder is the folder `Upload` (see [Apps](Apps)).

### Photo sync from the phone

Every account with the upload right finds its personal sync address under **My Account → Photo sync**: `<web address>/photosync/<token>/<group>/`. The token in the address is the login, so sync apps need no password, and the account needs neither the apps right nor `serve_webdav`. Keep the address private; **New address** makes a new one and the old one stops working (so does a new password).

* **PhotoSync** (iOS, Android) or any other app that uploads to WebDAV: a WebDAV target with the address as server and path, an empty login. The address shows only the account's upload folders.
* **iOS Shortcuts** (free, built in): an automation with *Get Contents of URL*, method POST, body *Form*, a field `file` with the photo (several `file` fields are fine). Posting to the address without a group puts them into the account's folder of the first group; `?name=IMG_1.jpg` sends the body itself as that file. The answer is JSON: `{"saved":1,"skipped":0,"failed":0}`.
* Only pictures and videos are taken. Nothing is overwritten or deleted: a file sent again is skipped, a different file with a taken name is kept as `name (2).jpg`. Each upload starts a scan, so the photos show up.

## Sharing

* **Share this picture**, **Share the selected pictures** or **Share view** (the pictures the filters show now, also ones added later) create a link that works without an account until it expires, optionally with a password, with or without downloading the originals and with or without **Allow likes and comments** (off unless ticked: then visitors give each picture a thumbs up or down and write comments under a name, with the spam protection of the public albums; the link still shows no other details). See [Web](Web#share-links).
* On the **Users** page an account can get single folders of a picture group instead of the whole group.

### Public albums

With **photo_public** (`[general]`) on, an album can be public: anyone who reaches the server sees it without a login. Only admins and accounts with the share right choose **Public: everyone, without a login** under **Who sees it**. The album still lists for the group like **Everyone who sees the pictures**.

* `<web address>/public/photos` lists the public albums, each album page shows its pictures with the viewer and slideshow. A public album shows what its owner sees of it; when the owner loses the share right or the group, or `photo_public` is turned off, its public page is gone. The album page in the app has a **Public page** button, the album list a **Public albums** button.
* The details on the public pages show the date, the place name, the camera, the size and the tags. GPS positions, maps, folders, paths and persons are left out, and the originals can't be downloaded (videos play).
* Visitors give a picture a **thumbs up** or **thumbs down** (one vote per browser, a second click takes it back, the other button changes it) and write **comments** (a name of at most 60 characters, at most 1000 characters of text). Spam protection: a field only bots fill, a form that must be open a few seconds and no longer than two hours, at most two links, at most 5 comments per address in 10 minutes.
* **Photos → Feedback** (`/photos/feedback`, admins) is the review of what people left on the pictures, in three tabs. **Comments**: the comments of the public albums, the group galleries and the share links, newest first, 100 a page (**Older**, **Newer**), with **Hide picture** and **Delete**; the search box finds comments by name or text. **Notes**: every account's notes on pictures, days and folders, newest first, searchable by text and author, with **Delete**. **Votes**: the 50 most liked and the 50 most disliked pictures with their counts, each with **Hide picture** or **Show again**. The page and **Photos → Galleries** have a **Photos** button back to the library. A hidden picture is gone from every public page but stays everywhere else; the picture's details in the viewer have the switch **Hidden from the public albums** to hide it or show it again.
* The sign-in page links **Public photo albums** while `photo_public` is on and there is at least one public album.
* Public pages are part of the web interface: with `web_portal_enabled = false` they are off, like share links and galleries. Behind a reverse proxy, `/public/` needs to be passed to the program like the rest of the web interface.

### Group galleries

A gallery is a link for a group of people - a wedding, a party, a holiday with friends - where everyone sees the pictures of all and adds their own. Admins keep them on **Photos → Galleries** (`/photos/galleries`):

* **Name**, **Picture group** (one with an upload folder, `data_import`), **Folder** below the group's upload folder (empty: the name; not the name of an account, whose own upload folder it would be), **Password** (optional, at least 4 characters; empty when editing keeps it, **Remove the password** drops it), **Works for** (never, 1 day to 1 year), **Members** (user names, one per line), **Uploads**, **Downloading the originals** and **Likes and comments** (ticked for a new gallery; off, the gallery shows no votes or comments and takes none).
* The list shows each gallery's link with **Open**, **Edit**, **New link** (the old link stops working) and **Delete** (the pictures stay).

Opening the link asks for a name (and the gallery's password); members open **Log in with your account** and use their user name and password (admins can too). A guest can't take a member's name. The browser remembers the visitor; **Not you?** forgets it. The gallery page shows all pictures of the gallery folder with the viewer, **Download all as ZIP** (when downloads are allowed) and **Upload pictures**: the files go into `<gallery folder>/<your name>/` and appear after the scan that starts right away. A file the gallery has already - in any folder, under any name - is skipped ("already there"); the same name with other content is kept as `name (2).jpg`.

The details of a picture (**i** in the viewer) show who uploaded it (**Uploaded by**: the visitor whose folder it is in), when and where it was taken. Visitors give it a **thumbs up** or **thumbs down** (one vote per visitor, a second click takes it back, the other button changes it) and write **comments** under their gallery name, with the spam protection of the public albums (a field only bots fill, a form that must be open a few seconds and no longer than two hours, at most two links, at most 1000 characters and 5 comments per address in 10 minutes). Against bots: an address joins with at most 30 names an hour, votes at most 30 times per picture an hour (whatever names or browsers it uses; public albums and share links too) and uploads at most 1000 files an hour (the page and WebDAV together). Likes and comments belong to the picture: the same picture in a public album or share link shows the same comments and counts. Gallery comments appear on **Photos → Feedback** with a link to their gallery.

**Upload from an app (WebDAV)** on the gallery page shows the address `<web address>/gallerydav/<token>/`: user name your name and the gallery's password (any password without one), members their account. It shows your folder (writable, with the same duplicate check) and, with downloads allowed, the others' folders read-only; nothing can be deleted. A new gallery password logs out the guests.
