# User Guide

This page is for everyone with an account: how to use the Library, the player, Photos, Games, the Calendar, Add Media and your account. Which of these pages you see depends on what the admin gave your account. Admins find the setup and the settings on the other wiki pages.

In the web interface this page opens under **Help → Documentation**, and the question mark in the top bar opens the part about the page you are on.

## Library

![The Library](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-movies.png)

The Library shows the movies, series, music, audiobooks, books and comics of your media groups and plays them in the browser.

### Media groups and views

* At the top you pick the **media group**. You see the groups the admin gave your account. The Library opens on the group you used last, with the search, filters, sort and view you used there (on every device).
* **Views:** covers, covers with descriptions, or a list. Series can also be shown as single episodes, music by artist, and movies by collection (all movies of a film series).
* **Continue** lists what you started, **Next up** the next episode of the series you watch, **Suggested for you** titles that fit what you watch.

### Search

The search box looks in titles, artists, authors, the TV network, descriptions and translations in every language; for movies and series also in the cast. Parts of words count: `star` finds *Starship* too. Upper and lower case don't matter.

| You type | It finds |
|---|---|
| `star wars` | both words, in any order |
| `star & wars`, `star AND wars` | the same; `&` or `AND` joins words explicitly |
| `alien \| predator`, `alien OR predator` | either of them |
| `"top 100"` | exactly this phrase |
| `christmas -hallmark` | christmas, but not hallmark |
| `bravo hits OR kuschelrock OR "top 100"` | bravo and hits, or kuschelrock, or the phrase top 100 |

`OR` and `AND` only work in capitals; a lowercase *or* is searched as a word. `AND` binds before `OR`.

### Filter, sort and saved views

* **Filter** shows what is downloaded, missing, watched or not watched yet, by list, genre, year, resolution and more; **Advanced** adds years, people, age rating and rating ranges. Tick several to combine them. **Reset filters** clears them all.
* **Order** sorts by title, release, rating, recently added and more; the arrow button reverses it. ← and → turn the pages.
* Click an **actor** in the details of a title to see all titles with them; the chip above the grid shows the filter, its × removes it.
* **Random** opens a random entry that matches the search and filters.
* **Saved views** (the bookmark button next to the search) keep the current search, filters and sort under a name. You can share a view with the other accounts; theirs are listed below yours. In the apps saved views are smart playlists.

### Details

![Details of a movie](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-movie-detail.png)

Click a cover for the details: description, cast, files, and the **More** tab with trailers and similar or recommended titles. Series list their episodes, albums and audiobooks their tracks: filter them by text or watched state and sort them. Below the buttons are links to the title on IMDb, TMDB, MusicBrainz, Audible and other sites. Right click on an entry (a long press on phones) or its **⋮** opens a menu with the same actions.

* **Watched state:** a title played to the end counts as watched (music and audiobooks: heard, books and comics: read). The round button on the cover marks it by hand; a green check shows it is watched, a click takes the mark back.
* **Favorites and playlists:** *Add to favorites* and *Add to a playlist* are in the details. Favorites and playlists are the same in the apps.
* **Download** saves a file, or a whole album or audiobook as a ZIP, to your device.
* **Share** creates a link that works without a login (see [Share links](#share-links)).
* **Search** looks for a missing title or episode at the indexers right away (when your account may search).
* **Report a wrong file** (bad quality, wrong language or content): the admin gets the report, and you get a message when it is handled.

### Player

![The player bar](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-music-player.png)

**Play** opens the player as a bar at the bottom of the page; it keeps playing while you browse the Library. **Shuffle** plays in random order, **Play all** everything the search finds. Your position is saved: next time it continues there, on every device.

* Videos open big; the expand button shrinks the player to a small picture. 🔖 shows the chapters, ☰ the playlist.
* The **quality** list marks which quality fits your connection (★ best without stalls, ✓ fits, ⚠ needs a faster connection). Files the browser can't play are converted by the server; that's automatic.
* **Audio tracks and subtitles** are chosen in the player; the last chosen language is used for the next file. The look of subtitles is set in My Account → Playback.
* **Filters** (a button in the player) change brightness, contrast, colours, zoom and rotation of a video in a box you can move over the picture; Esc closes it.
* Music has **shuffle** and **repeat**; audiobooks have a **speed** (0.75–2×) and a **sleep timer**.
* **Keys:** Space pauses, ← and → jump 10 seconds (with Shift 5), ↑/↓ volume, 0–9 jump to 0–90 % of a video, N and P next or previous entry, M mutes, F full screen, I information about the file.
* Hovering over a video's timeline shows a preview picture of that point.
* Media keys, the lock screen and the system media controls show the title and cover and control the player.

**Chromecast and AirPlay:** the cast button appears when the browser finds a Chromecast or a TV that can cast in your network (Chrome and Edge find them, Brave and Firefox don't). AirPlay to an Apple TV works in Safari on the Mac, iPhone and iPad. The info button next to them explains what your browser can do.

**Karaoke:** for music the microphone button plays the song without the singing, and the lyrics run along, word by word when the lyrics have times. The full-screen button shows them large, Esc ends it.

### Books and comics

**Read** opens EPUB and PDF books and comics like an e-reader: tap or swipe the left or right side of the page, or use the arrow keys, to turn pages; the list button shows the contents, the bar below jumps. The page you are on is saved and opens again on every device.

## Photos

![Photos](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/photos.png)

Photos shows the pictures of the picture groups the admin shared with you.

* **Albums and filters:** every folder is an album. Filter by album, year, month, place, person, tag, content and camera, search by file, place, person or tag, and sort by date taken or recently added. The slider sets the picture size; the map shows where pictures were taken.
* **Viewing:** click a picture to open it. ← and → go through the pictures, Space starts the slideshow, I shows the details (date, place, camera, persons, tags), F marks it as favorite, Esc closes it.
* **Download** saves the original picture as it was taken.
* **Sharing:** *Share view* creates a link to the pictures the filters show now (pictures added later included), *Select* and *Share* to chosen pictures. A link can end after a day up to 90 days, have a password and allow downloading the originals.
* **Uploading** (when the admin allows it): *Upload* puts pictures or a whole folder into your own album of the picture group, optionally into a subfolder. They show up after a short scan. Over WebDAV your album is the folder *Upload* (see [Apps and devices](#apps-and-devices)).

## Games

![Games](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/games.png)

Games lists the games of your game collections. Many play right in the browser; the others can be downloaded for an emulator or the real system.

* **Finding games:** pick the system, search by title, show favorites only. A play mark on the cover means the game runs in the browser. Other regions, revisions and hacks are under the game's other versions.
* **Playing:** *Play* opens the emulator on a page of its own; click *Start* (browsers allow sound only after a click). The bar at the bottom has full screen, the volume, save and load states and the control settings. DOS games start in DOSBox; when a game has several programs, pick the one to start.
* **Controls:** a gamepad works as soon as you press a button on it. On the keyboard the arrow keys are the D-pad, Z and X are A and B, A and S are X and Y, Enter is Start, V is Select, Q and E are L and R, Tab and R are L2 and R2. The control settings in the emulator's bar change them.
* **ScummVM and Windows games** play in the browser too: ScummVM loads the game's files and its engine on the first start, which can take a while; Windows games play with Boxedwine (16- and 32-bit games with GDI or DirectDraw graphics, not Direct3D or OpenGL). Saved games stay in the browser.
* **When a game doesn't start:** reload the page with Ctrl+Shift+R. In Brave, switch off the shields for this site (the lion in the address bar). Some systems need a BIOS file that the admin adds; some (for example Apple IIGS) can only be downloaded.

## Calendar

![Calendar](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/calendar.png)

The Calendar shows the release dates of the movies, episodes, albums, audiobooks and books in your lists.

* **Views:** *Month* shows a month, *Agenda* a list of the coming dates. *Today*, *Previous* and *Next* move through time.
* **Filters:** pick the media type, media group and genre, or show only what is still missing.
* **Marks:** *New* marks what came out since yesterday, *Overdue* what is released but still missing.
* **Details:** click an entry for its details; downloaded titles open in the Library from there.
* **Your own calendar:** *Download .ics* saves the entries shown as a calendar file for Outlook, Google Calendar or Apple Calendar.
* **Search missing** (when your account may search): *Search all missing of this day* and *Search overdue* look for missing titles at the indexers.

## Add Media and requests

![Add Media](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/metadata-search.png)

Add Media (when your account may add or request titles) finds movies, series, music, audiobooks and books at the metadata providers and adds them to your lists.

* **Find:** pick the kind, then search by title or by ID (IMDb, TVDB, Audible ASIN). Titles already in a list of the media group are marked.
* **Add:** choose the list and add the match. The title is then searched and downloaded by itself.
* **Whole catalogues and manual entries:** artists and authors can be added with all or selected albums, books or audiobooks. Titles no provider knows can be added by hand with their details.
* **Requests:** with a *requesting* account what you add is a request: the title is added to the list but only searched once an admin approves it. You get a message when it is approved or declined and when it is downloaded.

## My Account

![Playback settings](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/account-playback.png)

My Account (the account menu at the top right) is split into sections: login, security, messages, shared links, playback and apps. The address keeps the open one, so a bookmark opens it again.

* **Password:** change it under *Login*; your other sessions are logged out. Forgot it? *Forgot password?* on the login page sends a temporary password to your mail address, when the admin set up mail.
* **Two-factor login** (*Security*): a second step after the password, with a code from an authenticator app on your phone or a passkey (fingerprint, face or screen lock). Keep the recovery codes it shows: each signs you in once if you lose the phone. If you lose phone and codes, the admin can reset it. Apps such as Jellyfin or WebDAV still sign in with the password alone.
* **Messages:** the bell at the top shows your messages: requests approved or declined, requested titles downloaded, reports handled, answers of the admin. Per kind you choose whether it also comes by mail or as a push message (ntfy, Pushover or Telegram, when the admin set one up).
* **Contact the admin** (*Messages*): send the admins a message with a reason (a problem, a wish, a question). Say what you did, what happened and on which title. The answer comes as a message and shows below yours.
* **Playback:** the quality the player starts with, at home and on the go, and the look of subtitles (colour, size, position, burned into the picture so they show on a Chromecast or Apple TV too).
* **Theme and language:** the account menu switches between light and dark and sets the language; both are saved with your account.

### Share links

*Share* in the details of a title, an album or a picture creates a link that works without a login, for a time you choose and with an optional password. My Account → *Shared links* lists your links and ends them early.

## Apps and devices

My Account → *Apps* lists the addresses for other apps. Sign in there with the same name and password as here; watched state, favorites and playlists are the same everywhere.

* **Jellyfin apps** (phones, TVs, Kodi with the Jellyfin add-on): movies, series, music, audiobooks.
* **Subsonic apps** (music): e.g. Symfonium, DSub, play:Sub.
* **Audiobookshelf apps**: audiobooks with your position.
* **WebDAV** (VLC, Infuse, file managers): your media as folders; with photo uploads your album is the folder *Upload*.
* **OPDS** (e-book readers): your books and comics.
* **DLNA**: TVs and players in your network find the server by themselves.
* **Desktop player and TV mode**: the admin may offer a small program that opens the web interface as an app window; TV mode (`?tv=1`) works with a remote control.

The Help page of the web interface shows the exact addresses of your server and the download links of the apps.

## Problems and wishes

This server is run by its admin: tell them about problems and wishes with *Contact the admin* (My Account → Messages), or report a wrong file in the player.
