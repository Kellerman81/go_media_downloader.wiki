# Comics

Comic and manga groups (`[[media.comics]]`) work like the book groups: lists of wanted comics, quality profiles, indexer search, download, sorting into the data folders with the naming template, and the Library to read them in the browser.

One **comic** is an issue, a volume or a collected edition of a series: `Saga #12`, `One Piece Vol. 3`, `Berserk Ch. 350`. Its metadata (series, number, publisher, genres, description, cover, age 18+ for adult manga) comes from:

* **[Comic Vine](https://comicvine.gamespot.com/api/)** for comics (`comic_vine_apikey` in [General](General), free; 200 requests an hour)
* **[AniList](https://anilist.co)** for manga (no key)

A series numbered by volume or chapter is asked on AniList first, one numbered by issue on Comic Vine first. AniList knows no comics, so an issue-numbered series only takes an AniList manga of the same name **and** year.

## Setup

```toml
[[media.comics]]
name = 'EN'
display_name = 'Comics'
template_quality = 'Comics'
template_scheduler = 'Default'

[[media.comics.data]]
template_path = 'comics'   # e.g. /data/comics, one folder per series
add_found = true           # files of unknown comics add them
add_found_list = 'Comics'

[[media.comics.lists]]
name = 'Comics'
template_list = 'comics'
template_quality = 'Comics'
enabled = true
```

* **File names** give the series and number: `Batman 001 (2016).cbz`, `Saga #12 (2013) (Digital).cbr`, `One Piece v01.cbz`, `Berserk - Chapter 350.cbz`; the series folder name may carry the year (`Batman (2016)`). Also understood: issue `0` and negative issues (`Flashpoint -1`), halves (`1/2`, `½`), letter suffixes (`001.MU`, `1AU`, `001.NOW`, `5A`), a count after the number (`03 of 06`, `03 (of 06)`), a volume named by its start year (`Batman v2016 001` is issue 1 of the 2016 volume), years as `(May 2016)` or `(2016-05)`, and scene names with dots (`Batman.001.2016.cbz`). Numbers are compared without leading zeros (`001` = `1`) and with suffixes in one form (`001.MU` = `1.MU` = `1MU`).
* **ComicInfo.xml**: a CBZ, CBR or CB7 tagged by ComicTagger, Mylar, Kavita or Komga is found by its tags (series, number, year), not by its file name; when the tags name the Comic Vine issue (the `Web` address or `[Issue ID …]`/`[CVDB…]` in the notes of a Comic Vine tag) it is the comic with that Comic Vine id. Release names (searches) are read by their name.
* **Formats**: `.cbz`, `.cbr`, `.cb7`, `.pdf`, `.epub` (the path's `allowed_comic_extensions`, see [Path](Path)); a release scores CBZ > CBR > CB7 > PDF > EPUB. CB7 needs the 7z tool.
* **Searching** a comic searches the indexers for the series with its number as releases name it (`Saga 012`, `One Piece v03`); a release fits only the comic of its number. Issues with a suffix or a half search the whole number (`Wolverine 001` for 1.MU) and the release check keeps the right one; negative issues search the series alone (indexers read `-1` as "without 1").
* **Refresh** (`refreshcomicsfull`/`refreshcomicsinc`) looks the series up again; it follows the book refresh intervals of the scheduler.

## Adding comics

**Add Media → Comics**: search a series (Comic Vine and AniList), choose the numbers (`1-12, 15`) and whether they are issues, volumes or chapters, and the list. A scan with `add_found` adds the comics of the files it finds. Comics added from Comic Vine (Add Media, `comicvinevolume` lists, the refresh) get their issue's Comic Vine id and release date, which puts them in the **Calendar**. The **Setup Wizard** can create a comic group. Lists of the types `comicconfig` (a TOML file), `anilistmanga` (an AniList user's manga) and `comicvinevolume` (Comic Vine volumes) add them on each list job ([Lists](Lists#21-comic-lists)).

## Reading

Reader apps get the comics over **OPDS** ([Apps](Apps)), next to the books.

![Comics in the Library](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/library-comics.png)

In the **Library** a comic's details have a **Read** button: CBZ, CBR and CB7 open in the comic reader (page by page, two pages on wide screens, right to left for manga, arrows/clicks/swipes turn the page, the page read is kept and the next issue follows). PDF and EPUB open in the browser. A comic's cover is its first page.

## API

`/api/comics/...` like `/api/books/...`: list, delete, refresh, jobs per group, search of an entry or the missing ones, download history (see [API](API) and the swagger page).
