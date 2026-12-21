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

The folders are scanned once after the start and then every 12 hours (job *Scan Photos*, `interval_photo_scan` / `cron_photo_scan` in the [Scheduler](Scheduler)); the Photos page also has a **Scan now** button. A scan only reads new or changed files: date, camera, GPS position, tags and persons of XMP sidecars; removed pictures are dropped and thumbnails made ahead.

Supported formats: JPEG, PNG, GIF, WebP, AVIF, HEIC/HEIF, TIFF, BMP. Pictures are shown from WebP thumbnails made with ffmpeg (kept next to the cover cache); HEIC, TIFF, BMP and very large files also get a big WebP for the viewer, since browsers can't show them directly. For HEIC, HEIF and AVIF previews, Photos tries libheif first so files with grayscale auxiliary images retain the color of the main picture. The Docker image includes `heif-dec`. Other installs need `libheif-examples` (which provides `heif-convert` on older versions) on the PATH. Tone-mapped HDR HEIC files require a libheif version that can decode their primary image. Both the grid and viewer use that decoder for these files. If you update the application binary inside an existing container, verify that the decoder is installed inside that container. A damaged JPEG that ffmpeg can't decode gets its picture with the decode errors ignored, or else from the small preview cameras store in the EXIF data; if neither works it shows a placeholder, and the error is logged once (`logs/media_photos.log`) until the file changes or the program restarts.

## Settings ([general])

* **photo_diary_gap_days**: Days without notes after which the photo diary starts a new trip (an entry of the diary's trip list), so a holiday in Norway and one in the Balkans a year later are separate. `0`: 14. Default: `14`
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

### AI editing with a local server

The editor's **AI edit** sends the picture to an OpenAI-compatible images API (`ai_image_url`, see [General](General)). Instead of OpenAI you can run one at home, so your pictures never leave your network. This guide uses the server of [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) (`sd-server`) with the **FLUX.2 klein 4B** model. The model is under the Apache 2.0 license and made for edits by instruction (*remove the person on the left*, *add a red sailing boat on the lake*).

**What you need**

* About 5 GB of disk for the model files and about 5.5 GB of RAM, or of video memory with a GPU.
* A GPU is strongly recommended. On a 16-thread CPU without a GPU, an edit of a 512 × 341 picture took a little over 2 minutes. The time grows with the picture's size (see *Picture size* below).

**1. Download the model files** into one folder, e.g. `/mnt/user/appdata/sd-server/models` on Unraid:

```sh
cd /mnt/user/appdata/sd-server/models
curl -L -o flux-2-klein-4b-Q4_0.gguf https://huggingface.co/leejet/FLUX.2-klein-4B-GGUF/resolve/main/flux-2-klein-4b-Q4_0.gguf
curl -L -o Qwen3-4B-Q4_K_M.gguf https://huggingface.co/unsloth/Qwen3-4B-GGUF/resolve/main/Qwen3-4B-Q4_K_M.gguf
curl -L -o flux2-vae.safetensors https://huggingface.co/black-forest-labs/FLUX.2-klein-4B/resolve/main/vae/diffusion_pytorch_model.safetensors
```

These are the image model (2.5 GB), its text encoder (2.5 GB) and the VAE (170 MB). With 12 GB of video memory or more, `flux-2-klein-4b-Q8_0.gguf` from the same page gives somewhat better pictures.

**2. Start the container.** Pick the image that fits your hardware:

| Hardware | Image | Container options |
|---|---|---|
| NVIDIA GPU | `ghcr.io/leejet/stable-diffusion.cpp:master-cuda` | Docker: `--gpus all`. Unraid with the *Nvidia Driver* plugin: Extra Parameters `--runtime=nvidia`, variable `NVIDIA_VISIBLE_DEVICES=all` |
| AMD or Intel GPU | `ghcr.io/leejet/stable-diffusion.cpp:master-vulkan` | `--device /dev/dri` |
| No GPU (slow) | `ghcr.io/leejet/stable-diffusion.cpp:master-vulkan` | none (it computes on the CPU) |

Example for an NVIDIA GPU with Docker Compose:

```yaml
services:
  sd-server:
    image: ghcr.io/leejet/stable-diffusion.cpp:master-cuda
    init: true
    entrypoint: /sd-server
    command: >
      --listen-ip 0.0.0.0 --listen-port 1234
      --api-key choose-a-long-random-key
      --diffusion-model /models/flux-2-klein-4b-Q4_0.gguf
      --llm /models/Qwen3-4B-Q4_K_M.gguf
      --vae /models/flux2-vae.safetensors
      --steps 4 --cfg-scale 1.0 --sampling-method euler --scheduler flux2
    ports:
      - 1234:1234
    volumes:
      - /mnt/user/appdata/sd-server/models:/models:ro
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    restart: unless-stopped
```

The same as one `docker run` (without a GPU; for a GPU add the options from the table and use the matching image):

```sh
docker run -d --name sd-server --init -p 1234:1234 \
  -v /mnt/user/appdata/sd-server/models:/models:ro \
  --entrypoint /sd-server ghcr.io/leejet/stable-diffusion.cpp:master-vulkan \
  --listen-ip 0.0.0.0 --listen-port 1234 --api-key choose-a-long-random-key \
  --diffusion-model /models/flux-2-klein-4b-Q4_0.gguf --llm /models/Qwen3-4B-Q4_K_M.gguf \
  --vae /models/flux2-vae.safetensors \
  --steps 4 --cfg-scale 1.0 --sampling-method euler --scheduler flux2
```

* `--listen-ip 0.0.0.0` is needed in a container: the server's default (`127.0.0.1`) can't be reached through the published port.
* `--api-key` is optional but recommended: without it anyone in your network can use the server.
* `--steps 4 --cfg-scale 1.0 --sampling-method euler --scheduler flux2` are the settings stable-diffusion.cpp's own edit template uses for klein 4B. The app only sends the picture and your description, so these settings apply to every edit.
* The server loads the models with the first edit, which therefore takes longer. `docker logs sd-server` shows the progress (`sample completed in … s`).
* On a GPU with little video memory, add `--offload-to-cpu`: the weights stay in RAM and are moved to the GPU when needed.

**3. Enter it in the configuration** (Configuration → General → Photos, or the setup wizard's *Services* step):

```toml
ai_image_url = "http://192.168.1.10:1234/v1"
ai_image_key = "choose-a-long-random-key"
ai_image_model = ""
```

**Test** next to the setting must say *OK*. If it says *rejected (HTTP 401)*, the key doesn't match `--api-key`. Leave `ai_image_model` empty: the server always uses the model it was started with. Then open a picture in the editor, choose **AI edit** and describe the change.

**Picture size.** The editor sends the picture at its full size, and this server returns it at the same size (rounded to a multiple of 16 pixels). The time and memory an edit takes grow with the number of pixels. A 12-megapixel camera picture takes many times longer than a small one and may not fit into the GPU's memory. Use **Resize** in the editor first (e.g. 25 % for a 12-megapixel picture), then **AI edit**.

## What is read from the files

* **Date**: EXIF date taken; without one the date of an XMP sidecar, else the file name (`IMG_20240612_…`, `2024-06-12 …`), else the file date. The details show where the date came from. Pictures without a date of their own (saved from WhatsApp or another messenger, screenshots) are dated by their file; after an upload that is the upload time unless the app sends the original date: all WebDAV addresses (`/dav`, `/photosync`, `/gallerydav`) take the header `X-OC-Mtime` on upload and a date set by `PROPPATCH` afterwards (`getlastmodified`, `lastmodified`, `creationdate`, `Win32CreationTime`, `Win32LastModifiedTime`; the earliest one counts). In PhotoSync this is the option **Preserve File Dates** of the WebDAV target. A date sent for a picture already in the library is shown at once (its thumbnails are kept); for a new upload it comes with the scan of the upload. When an upload is skipped as a copy of a picture that is there already (the same file sent again, *Skip photos that are already…*, a gallery's duplicate check), its date goes to the copy that stays if it is earlier than that copy's date. `weblogs.log` shows the date a client sent as `note` of the request (`file date … (X-OC-Mtime)` or `(PROPPATCH)`); no such note means the app sent none.
* **Camera and lens**, size, orientation
* **GPS position** → place name (with `photo_place_lookup = "osm"`)
* **XMP** (embedded, or sidecars of darktable, digiKam, Lightroom, Picasa, …): rating, keywords (become tags), persons of face regions (become persons)
* **Videos** (`.mp4`, `.mov`, `.m4v`, `.3gp`, `.webm`, `.mkv`, `.avi`, `.mts`, `.m2ts`, `.mpg`) are listed with the pictures, read with ffprobe: picture size (turned as they play), date (the phone's local recording date, else the recording time, the name, the file date), camera and GPS position. Their grid and viewer picture is a frame.
* **Live photos**: the short clip an iPhone records with a still (`IMG_1234.HEIC` or `.JPG` with `IMG_1234.MOV` next to it) isn't listed on its own; the still gets a **LIVE** mark.

## The Photos page

* **Grid** by date, newest or oldest first; loads more while you scroll; **By month** (default), **By week** or **By day** sets the headings between the pictures (a week shows its number and its Monday to Sunday dates, a day its weekday and date)
* **Folders**: every folder is a filter value, and the main folders of a group as a whole too
* **Filters**: folder, album, year, month, place, person, tag, content (AI), camera, favorites; a search over file name, place, person and tag. Each filter (except the sort) is a list of checkboxes: tick several values to see the pictures with any of them (two folders, 2023 and 2025, …); **All …** at the top of the list clears it. The lists show what the other filters leave, with the number of pictures, and stay open while you tick. Clicking a folder, tag or person in the viewer filters by that value alone. **Reset filters** clears the search, every filter and the sort order at once. On a phone the bar above the pictures is one line: the search, **Filter** (opens the filter lists, Favorites and **Reset filters**; a number on it counts the filters that are set) and **⋯** (opens the picture size and the buttons: Map, Diary, Albums, Upload, Select, …). A place picked on the map stays shown.
* **Picture menu**: right click on a picture (a long press on phones) or its **⋮**: **Open**, **Download** (the original), **Share**, add or remove the favorite (every account has its own; the **favorites** filter shows the account's, a share link has none); admins also **Delete** (where a picture may be deleted). Tags and persons are added in the viewer's info panel.
* **Viewer**: ← and → go through the pictures, Space starts the slideshow, I shows the details (date, camera, settings, size, place, tags, persons; a picture with a GPS position shows a small map of it in the panel (tiles from `photo_map_tiles`) and a link to the full map on openstreetmap.org), F marks a favorite; **Download the original**, **Share**, and **Delete** (see uploads). Where visitors may vote (public albums, galleries, share links that allow it) the **thumbs up** and **thumbs down** with their counts also sit in the viewer's top row, next to the details button; they and the buttons in the details are the same vote. Videos have no picture-in-picture button.
* **From visitors** (in the details, I): what visitors of public albums, group galleries and share links left on the picture: the number of thumbs up and down and every comment with its name, date and where it was written (album, gallery or share link). Every account that sees the picture reads it; admins get the link to the gallery or share link and **Delete** for each comment.
* **Videos** play in the viewer (with a ▶ mark in the grid): through the player, as the file when the browser can play it, else converted (e.g. an iPhone's HEVC video; converted streams start at the beginning). The slideshow waits for a playing video and goes on at its end. A shared link plays its videos as they are. **Live photos**: the **LIVE** button (or L) plays the clip over the picture and shows the picture again at its end; the clip is converted once to an H.264 MP4 in the photo cache (`cache/photos/live`), so every browser plays it. Converting takes 1-3 seconds, so the first time a clip is shown it starts after that; while you look at a photo, the clips of the previous and next photo are converted in the background, so stepping through live photos plays them at once. Live photos play the same way on share links, group galleries and public albums. Videos and live photos start when you open them. **My Account → Playback → Library → Load videos and live photos stopped** makes them wait for the play button (live photos: LIVE); a slideshow still plays them.
* **Chromecast**: in Chrome and Edge, with the web interface opened over HTTPS, the viewer shows a Chromecast button while a Chromecast is in the network. Once connected, the TV shows the picture of the viewer and follows it: go through the pictures by hand with ← and →, or start the slideshow (Space, a new picture every 5 seconds) for an automatic one, e.g. for the holiday pictures. The browser tab drives the show, so keep it open; the button again ends it. The device loads the pictures from URLs signed for each picture (valid 12 hours), from `cast_url` when set (see [General](General)); AVIF and pictures the viewer converts are sent as the viewer's WebP picture.
* **Rotate left / Rotate right**: turn the displayed picture 90° in either direction. The viewer remembers each picture’s rotation while the page is open. Downloads still use the original picture.
* **Filters** (sliders button, signed-in accounts): the same sliders as the video player's filters (brightness, contrast, gamma, saturation, hue, warmth, red, green, blue, blur; rotate, scale, aspect) in a pane beside the picture. They are kept per account and picture and come back each time it is shown; the file isn't changed. Admins also get **Save as a new picture**: the original at full size with the filters, the rotation and the aspect (not the scale, which is the view's zoom) becomes a JPEG next to it, *<name> (edited).jpg*, with the original's date, place and camera; it shows in the grid at once. Pictures the browser can't open (HEIC, RAW) are saved from the viewer's preview instead.
* **Editor** (pen button, admins; not for videos): opens the original full screen, turned like the viewer shows it. **Crop**: drag over the picture, optionally with a fixed aspect ratio (original, 1:1, 4:3, 3:2, 16:9 and the upright ones). **Resize**: width and height (keeping the ratio, or 25/50/75 %). **Red eyes**: click on each eye; *Size* sets the circle that is checked. **AI edit** (only with `ai_image_url`, see [General](General)): describe a change (*remove the person on the left*, *make it a sunset*) and the picture comes back edited from the images API; the pane names the server the picture goes to. Every step can be undone (**Undo**/**Redo**, Ctrl+Z/Ctrl+Y, 20 steps). **Save as a new picture** stores the result next to the original as *<name> (edited).jpg* with its date, place and camera; the original stays. Esc ends the current tool, then the editor (it asks if there are unsaved changes). The filters are not applied in the editor.
* **Map**: the **Map** button shows above the grid where the pictures were taken (pictures with a GPS position or one set by hand), for the current filters (folder, year, person, …). Zoomed out it shows a marker per country, then per place (city), close up per spot; each marker is a picture of it with the number of pictures. Click a marker to see its pictures in the grid below; the blue chip next to the button names it, its × shows all again. The map stays open on the next visit. The server loads its tiles (see `photo_map_tiles`) and keeps them a week in the photo cache.

![The photo map](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/photos-map.png)

* **Notes and diary**: the viewer's details (I) end with **Notes**: on *this picture*, *this day* and the picture's *folder*. Every account that sees the picture reads them and adds its own (**Add a note**); a note is changed or deleted by its author or an admin. An account with only some folders of the group writes notes only on what it sees. The **Diary** button opens the photo diary (`/photos/diary`): the days with notes, grouped into **trips**: a gap of more than `photo_diary_gap_days` (default 14) between two noted days starts a new trip. The trip list names each trip by the folder most of its pictures are in, its dates and its number of days (e.g. *Bilder_Balkan_2026 · 2026-07-01 – 2026-07-16 · 16 days*), newest trip first and selected when the diary opens. **Oldest day first** (default) or **Newest day first** orders the trip's days; each day shows its notes, then its pictures in the order they were taken (they open the viewer); a picture with notes stands on its own row with its notes beside it, so a comment sits at its picture instead of at the end of the day; 20 days a page. **Hide from the diary** in a picture's menu (right click, long press, its ⋮) leaves a picture whose context doesn't fit out of your diary (only yours: other accounts still see it, and the Photos page still shows it); **Show hidden pictures** shows them faded, and **Show in the diary** in their menu brings them back. **My notes** chooses who reads your notes: *everyone who sees the pictures* (default) or *only me*; private notes, and days that only have private notes, stay out of the other accounts' diaries and the pictures' details (the account setting `diary_private`). A single note is made private with **Only me (private note)** in its editor: only its author sees it (marked with a lock), whatever **My notes** says. **Share this trip** (accounts that may share) makes a share link of the selected trip: its days with notes as you see them (your private notes included, your hidden pictures left out), oldest first, the notes read-only; notes added later show, days after the trip don't. It has the usual link options (title, expiry, password, downloads, likes and comments) and is listed under Shared links. A picture's notes are removed with the picture.
* **Formatting** of notes and comments: they are written in Markdown, and the bar over the text field inserts it: **bold** (`**text**`, Ctrl+B), *italic* (`*text*`, Ctrl+I), ~~struck~~ (`~~text~~`), `code`, links (`[text](https://…)`, Ctrl+K; a bare https address becomes a link too), lists (`- ` or `1. ` at the start of a line) and quotes (`> `). The eye button shows a preview under the field. HTML in the text is shown as it was typed, never run.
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

* Uploaders can delete pictures of their own folder in the viewer (admins any picture); the file is removed from the disk. **Delete** in the selection bar (**Select**) deletes all selected pictures at once after a confirmation; selected pictures the account may not delete are left alone.
* Over WebDAV the own folder is the folder `Upload` (see [Apps](Apps)).

### Photo sync from the phone

Every account with the upload right finds its personal sync address under **My Account → Photo sync**: `<web address>/photosync/<token>/<group>/`. The token in the address is the login, so sync apps need no password, and the account needs neither the apps right nor `serve_webdav`. Keep the address private; **New address** makes a new one and the old one stops working (so does a new password).

* **PhotoSync** (iOS, Android) or any other app that uploads to WebDAV: a WebDAV target with the address as server and path, an empty login. The address shows only the account's upload folders. Turn on **Preserve File Dates** in PhotoSync, so pictures without an EXIF date keep the date they were taken instead of the upload time.
* **iOS Shortcuts** (free, built in): an automation with *Get Contents of URL*, method POST, body *Form*, a field `file` with the photo (several `file` fields are fine). Posting to the address without a group puts them into the account's folder of the first group; `?name=IMG_1.jpg` sends the body itself as that file. The answer is JSON: `{"saved":1,"skipped":0,"failed":0}`.
* Only pictures and videos are taken. Nothing is overwritten or deleted: a file sent again is skipped, a different file with a taken name is kept as `name (2).jpg`. Each upload starts a scan, so the photos show up.
* **Skip photos that are already in another folder or album you can see** (switch under My Account → Photo sync, off by default): a photo whose file (same size and bytes) is already somewhere in the account's photos, in any group and folder it may see, is not stored again and counts as skipped. Handy when the phone sends photos that were filed into other folders already. Only exact copies count: an edited or re-saved photo is stored. The switch also covers new files copied into the folder `Upload` of the WebDAV address `/dav` (a file that replaces one of the same name is always kept).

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

**Upload from an app (WebDAV)** on the gallery page shows the address `<web address>/gallerydav/<token>/`: user name your name and the gallery's password (any password without one), members their account. It shows your folder (writable, with the same duplicate check) and, with downloads allowed, the others' folders read-only; nothing can be deleted. A new gallery password logs out the guests. Below the address the section explains the setup for photo sync apps (PhotoSync, DavRoll, Pho, BackupFlow, FolderSync, EasySync: the target is the folder with your name) and for file managers (Owlfiles, FE File Explorer, Cyberduck, WinSCP, Finder, Explorer), with links to their downloads. The duplicate check of gallery uploads is always on: a file the gallery has already, under any name and in anyone's folder, is skipped.
