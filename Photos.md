# Photos

The **Photos** page shows the pictures of your picture folders: a grid by date with albums, filters, a viewer, tags and persons, share links and uploads. Files are only read - the program never changes, moves or renames a picture (the only exception: an account deleting a picture of its own upload album).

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

Supported formats: JPEG, PNG, GIF, WebP, AVIF, HEIC/HEIF, TIFF, BMP. Pictures are shown from WebP thumbnails made with ffmpeg (kept next to the cover cache); HEIC, TIFF, BMP and very large files also get a big WebP for the viewer, since browsers can't show them directly. HEIC/HEIF files ffmpeg can't open (some iPhone pictures: *HEIF thumbnail doesn't reference a stream*) are decoded with libheif's `heif-dec` instead; the Docker image includes it, other installs need the `libheif-examples` package (or `heif-convert` of older libheif versions) in the PATH.

## Settings ([general])

* **photo_scan_hours**: How often the picture folders are scanned (and once after the start). A scan only reads new or changed files: date, camera, GPS position, tags and persons of XMP sidecars; removed pictures are dropped and thumbnails made ahead. Default: `12`
* **photo_place_lookup**: Place names (town and country) for pictures with a GPS position, to filter and search by.
  * `osm`: asks OpenStreetMap's Nominatim service - at most one request per second, every position rounded to about 1 km and asked once, the answers kept in the database. The positions leave your network.
  * `off`: no place names; the viewer still shows the position with a map link.
  * Default: `osm`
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

## The Photos page

* **Grid** by date, newest or oldest first; loads more while you scroll
* **Albums**: every folder is an album, and the main folders of a group are albums as a whole
* **Filters**: album, year, month, place, person, tag, content (AI), camera, favorites; a search over file name, place, person and tag. Each filter (except the sort) is a list of checkboxes: tick several values to see the pictures with any of them (two albums, 2023 and 2025, …); **All …** at the top of the list clears it. The lists show what the other filters leave, with the number of pictures, and stay open while you tick. Clicking an album, tag or person in the viewer filters by that value alone.
* **Picture menu**: right click on a picture (a long press on phones) or its **⋮**: **Open**, **Download** (the original), **Share**, add or remove the favorite (every account has its own; the **favorites** filter shows the account's, a share link has none); admins also **Delete** (where a picture may be deleted). Tags and persons are added in the viewer's info panel.
* **Viewer**: ← and → go through the pictures, Space starts the slideshow, I shows the details (date, camera, settings, size, place with map link, tags, persons), F marks a favorite; **Download the original**, **Share**, and **Delete** (see uploads)
* **Tags and persons**: admins add tags and persons in the viewer's info panel; **Persons** (`/api/admin/photos/persons`) lists the face groups the AI found - name a group to tag its pictures, the same name for two groups merges them
* **Faces in the info panel** (admins): the viewer's info panel shows the faces found in the picture. Unknown ones have a yellow frame; typing a name there names all faces that look alike. A wrong name is corrected by typing another one, which moves only this face (to the person of that name, or a new one); an empty name makes it an unknown person again. Not while an AI analysis is running.
* **AI analysis**: runs after each scan and on request (**Analyze now**); it shows under Jobs as *Analyze Photos*

![The Photos page](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/photos.png)

## Uploads

Accounts with the **upload** right put pictures - or a whole folder with its subfolders - into their own album of a picture group: `<the group's data_import folder>/<account name>/`, optionally into a subfolder. The group is scanned right after the upload, so the pictures show up.

* Uploaders can delete pictures of their own album in the viewer (admins any picture); the file is removed from the disk.
* Over WebDAV the own album is the folder `Upload` (see [Apps](Apps)).

## Sharing

* **Share this picture**, **Share the selected pictures** or **Share view** (the pictures the filters show now, also ones added later) create a link that works without an account until it expires, optionally with a password and with or without downloading the originals. See [Web](Web#share-links).
* On the **Users** page an account can get single folders of a picture group instead of the whole group.
