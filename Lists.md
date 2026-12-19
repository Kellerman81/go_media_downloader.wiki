# List Configuration

Lists define sources for media you want to track and download. Multiple list sources are supported including IMDB, Trakt, Plex, Jellyfin, TMDB, Rotten Tomatoes, Letterboxd, IRC announce channels, music charts, book bestsellers, and custom configurations.

## General Parameters

All lists require these parameters:

* **name**: Unique identifier for the list
* **type**: List source type (see types below)
* **enabled**: Enable or disable this list (`true`/`false`)

**list_sync** - which way a list syncs with the list it reads, for `tmdblist`, `tmdbshowlist`, `traktpublicmovielist`, `traktpublicshowlist`, `plexwatchlist`, `jellyfinwatchlist` and `embywatchlist`:
* `import` (default): the titles of that list are added to the media lists using this list
* `export`: the titles of those media lists are added to that list; nothing is imported
* `both`: both ways

**user_agent** - the User-Agent sent when fetching this list, instead of the general `user_agent` (Configuration → General). Use it when a site blocks the general one. It applies to the list's own URL (`imdbcsv`, `newznabrss`, `rottentomatoes`, `letterboxd`, `moviescraper` and chart pages, whose scrapers otherwise send a browser User-Agent) and to the `radarrlist`, `sonarrlist`, `kitsuanime`, `myanimelist` and `tvdbfavorites` lists. Trakt, TMDB, Plex and Jellyfin lists keep the general one. Empty (default): unchanged.

Where export writes: TMDB - the first `tmdb_list`, as the account authorized under **Config → TMDB Authenticate**; Trakt - `trakt_username`'s list `trakt_list_name` (or `watchlist`), as the account authorized under **Trakt Authenticate**; Plex - the watchlist of the `plex_token`'s account, only titles the Plex server has (Plex knows a title by its own ID, which only the server's items give); Jellyfin and Emby - the favorites of `jellyfin_username` (what `jellyfinwatchlist` / `embywatchlist` reads), only titles that server has. Removals aren't passed on either way. The export runs with the list's import job.

## Common Filter Parameters

Many list types support these optional filters:

* **exclude_genre**: Array of genres to skip (requires IMDB cache)
* **include_genre**: Array of genres to require (requires IMDB cache)
* **min_votes**: Minimum IMDB vote count
* **min_rating**: Minimum IMDB rating (e.g., `4.5`)
* **limit**: Maximum number of entries to import

## Supported List Types

### 1. IMDB File (CSV)

Import from downloaded IMDB list CSV files.

**Type:** `imdbfile`

**Note:** The old `imdbcsv` type (direct URL import) is deprecated and no longer works. You must download the CSV file manually and use `imdbfile`.

**Parameters:**
* **imdb_csv_file**: Local file path to downloaded IMDB CSV file (e.g., `/path/to/watchlist.csv`)
* Plus common filter parameters

**How to Get IMDB CSV:**
1. Go to your IMDB list (e.g., `https://www.imdb.com/list/ls12345678/`)
2. Click the 3-dot menu → Export
3. Download the CSV file
4. Place it in an accessible location
5. Use the file path in configuration

**Example:**
```toml
[[lists]]
name = "IMDB_Watchlist"
type = "imdbfile"
imdb_csv_file = "/config/lists/imdb_watchlist.csv"  # Path to downloaded CSV
enabled = true
min_votes = 200
min_rating = 4.5
exclude_genre = ["Horror", "Documentary"]
include_genre = []
limit = 0  # 0 = no limit
```

### 2. Trakt User Lists

Import from public or authenticated Trakt user lists.

> Note: Trakt currently requires a paid account (Trakt VIP) for API access (the client ID/secret under General settings).

**Types:**
* `traktpublicmovielist` - User movie lists
* `traktpublicshowlist` - User TV show lists

**Parameters:**
* **trakt_username**: Trakt username
* **trakt_listname**: Name of the list
* **trakt_listtype**: `movie` or `show`
* Plus common filter parameters (movies only for filters)

**Note:** Only public lists work without Trakt authentication.

**Remove From List Support:** These list types support `remove_from_list` parameter to automatically remove items after import.

**Example (Movies):**
```toml
[[lists]]
name = "Trakt_User_Movies"
type = "traktpublicmovielist"
enabled = true
limit = 50
min_votes = 200
min_rating = 4.5
exclude_genre = ["Horror", "Documentary"]
include_genre = []
trakt_username = "username"
trakt_listname = "my-movie-list"
trakt_listtype = "movie"
remove_from_list = false  # Set to true to auto-remove from Trakt list
```

**Example (TV Shows):**
```toml
[[lists]]
name = "Trakt_User_Shows"
type = "traktpublicshowlist"
enabled = true
limit = 50
trakt_username = "username"
trakt_listname = "my-show-list"
trakt_listtype = "show"
```

### 3. Trakt Trending/Popular/Anticipated

Import from Trakt's automated lists.

> Note: Trakt currently requires a paid account (Trakt VIP) for API access.

**Types:**
* **Movies:**
  * `traktmoviepopular` - Popular movies
  * `traktmovietrending` - Trending movies
  * `traktmovieanticipated` - Anticipated/upcoming movies
* **TV Shows:**
  * `traktseriepopular` - Popular shows (all seasons added)
  * `traktserietrending` - Trending shows (all seasons added)
  * `traktserieanticipated` - Anticipated shows (all seasons added)

**Parameters:**
* Plus common filter parameters (movies only for filters)

**Example:**
```toml
[[lists]]
name = "Trakt_Popular_Movies"
type = "traktmoviepopular"
enabled = true
limit = 20
min_votes = 200
min_rating = 4.5
exclude_genre = ["Horror", "Documentary"]
include_genre = []

[[lists]]
name = "Trakt_Popular_Shows"
type = "traktseriepopular"
enabled = true
limit = 20
```

### 4. TMDB Lists

Import from TMDB user-created lists.

**Types:**
* `tmdblist` - Movie lists
* `tmdbshowlist` - TV show lists

**Parameters:**
* **tmdb_list**: Array of TMDB list IDs (e.g., `[123456, 789012]`)
* **tmdb_pages**: Result pages to fetch per list (20 items each, default `1`; stops early at the last page)
* **remove_from_list**: Auto-remove from TMDB list after import (optional)
* **list_sync**: see [General Parameters](#general-parameters); exports go to the **first** `tmdb_list`.
* Plus common filter parameters

**How to Get TMDB List IDs:**
1. Go to TMDB and sign in
2. Navigate to your list (e.g., `https://www.themoviedb.org/list/123456`)
3. The list ID is in the URL (e.g., `123456`)
4. Or browse lists at https://www.themoviedb.org/list

**Example (Movies):**
```toml
[[lists]]
name = "TMDB_Custom_List"
type = "tmdblist"
enabled = true
min_votes = 200
min_rating = 4.5
exclude_genre = ["Horror", "Documentary"]
include_genre = []
tmdb_list = [123456, 789012]
remove_from_list = false  # Set to true to auto-remove from TMDB list
```

**Example (TV Shows):**
```toml
[[lists]]
name = "TMDB_Show_List"
type = "tmdbshowlist"
enabled = true
tmdb_list = [123456]
```

### 5. TMDB Automated Lists

Import from TMDB's built-in popular, trending, and upcoming lists — no additional parameters required beyond common filters.

**Types:**
* **Movies:**
  * `tmdbmoviepopular` - Popular movies
  * `tmdbmovietrending` - Trending movies
  * `tmdbmovieupcoming` - Upcoming/new release movies
* **TV Shows:**
  * `tmdbseriepopular` - Popular TV series
  * `tmdbserietrending` - Trending TV series

**Example:**
```toml
[[lists]]
name = "TMDB_Popular_Movies"
type = "tmdbmoviepopular"
enabled = true
limit = "20"
min_votes = 500
min_rating = 6.0

[[lists]]
name = "TMDB_Upcoming"
type = "tmdbmovieupcoming"
enabled = true
limit = "10"

[[lists]]
name = "TMDB_Popular_Shows"
type = "tmdbseriepopular"
enabled = true
limit = "20"
```

### 6. TMDB Discover

Use TMDB's discover API with custom filters.

**Types:**
* `tmdbmoviediscover` - Discover movies
* `tmdbshowdiscover` - Discover TV shows

**Parameters:**
* **tmdb_discover**: Array of TMDB discover API parameters. The wand button next to each entry opens the **TMDb Discover Builder** ([Web](Web)): genres, companies, people and keywords by name, dates, ratings and a preview
* **tmdb_pages**: Result pages to fetch per discover query (20 items each, default `1`)
  * Movies: see https://developer.themoviedb.org/reference/discover-movie
  * TV shows: see https://developer.themoviedb.org/reference/discover-tv
* Plus common filter parameters

**How to Get Company IDs and Genre IDs:**

**Company IDs:**
1. Search for a company at https://www.themoviedb.org/search/company
2. Click on the company (e.g., "Walt Disney Pictures")
3. Company ID is in the URL: `https://www.themoviedb.org/company/2` → ID is `2`

Common companies:
- Walt Disney Pictures: `2`
- Warner Bros: `174`
- Universal Pictures: `33`
- Pixar: `3`
- Marvel Studios: `420`
- Sony Pictures: `34`

**Genre IDs:**
- Action: `28`
- Adventure: `12`
- Animation: `16`
- Comedy: `35`
- Crime: `80`
- Documentary: `99`
- Drama: `18`
- Family: `10751`
- Fantasy: `14`
- Horror: `27`
- Mystery: `9648`
- Romance: `10749`
- Science Fiction: `878`
- Thriller: `53`
- War: `10752`
- Western: `37`

Full list at: https://api.themoviedb.org/3/genre/movie/list

**Example:**
```toml
[[lists]]
name = "TMDB_Discover_Disney"
type = "tmdbmoviediscover"
enabled = true
min_votes = 200
min_rating = 4.5
exclude_genre = ["Horror", "Documentary"]
include_genre = []
tmdb_discover = [
  'include_video=true&sort_by=primary_release_date.desc&with_companies=2&with_genres=10749|10751|35'
]
```

**More Examples:**
```toml
# Recent action movies with high ratings
tmdb_discover = ['sort_by=vote_average.desc&with_genres=28&vote_count.gte=1000&primary_release_date.gte=2023-01-01']

# Marvel Studios movies
tmdb_discover = ['with_companies=420&sort_by=release_date.desc']

# Family-friendly animations
tmdb_discover = ['with_genres=16|10751&certification_country=US&certification.lte=PG']
```

### 7. Plex Watchlist

Import from a Plex user's watchlist.

**Type:** `plexwatchlist`

**Parameters:**
* **plex_server_url**: URL of your Plex server
* **plex_token**: Plex authentication token
* **plex_username**: Plex username whose watchlist to track

**Example:**
```toml
[[lists]]
name = "Plex_Watchlist"
type = "plexwatchlist"
enabled = true
plex_server_url = "http://192.168.1.100:32400"
plex_token = "your_plex_token_here"
plex_username = "username"
```

**Getting Plex Token:**
1. Sign in to Plex Web
2. Open browser developer tools (F12)
3. Go to Network tab
4. Look for requests with `X-Plex-Token` header

**How Plex Watchlist Works:**
- Plex users add items to their watchlist through Plex apps/web interface
- The watchlist is managed directly in Plex
- go_media_downloader periodically checks the watchlist and imports new items
- You can add items to Plex watchlist via:
  - Plex Web interface (click "Add to Watchlist")
  - Plex mobile apps
  - Discover tab in Plex

### 8. Jellyfin Watchlist

Import from a Jellyfin user's watchlist.

**Type:** `jellyfinwatchlist`

**Parameters:**
* **jellyfin_server_url**: URL of your Jellyfin server
* **jellyfin_token**: Jellyfin API key
* **jellyfin_username**: Jellyfin username whose watchlist to track

**Example:**
```toml
[[lists]]
name = "Jellyfin_Watchlist"
type = "jellyfinwatchlist"
enabled = true
jellyfin_server_url = "http://192.168.1.100:8096"
jellyfin_token = "your_jellyfin_api_key"
jellyfin_username = "username"
```

**Getting Jellyfin API Key:**
1. Go to Jellyfin Dashboard
2. Navigate to Advanced → API Keys
3. Create a new API key

**How Jellyfin Watchlist Works:**
- Jellyfin users add items to their favorites/watchlist in Jellyfin
- The watchlist is managed through Jellyfin interface
- go_media_downloader periodically checks and imports new items
- You can add items to Jellyfin watchlist via:
  - Jellyfin web interface (click the heart/favorite icon)
  - Jellyfin mobile apps
  - Third-party clients that support favorites

### 8b. Other Services

| Type | Media | What it reads | Settings |
|---|---|---|---|
| `embywatchlist` | movies, series | the favorites of an Emby user (also exported with `list_sync`) | `jellyfin_server_url`, `jellyfin_token`, `jellyfin_username` with the Emby server |
| `radarrlist` | movies | every movie of a Radarr library (by IMDb id) | `url` (e.g. `http://radarr:7878`), `api_key` |
| `sonarrlist` | series | every series of a Sonarr library (by TVDB id) | `url`, `api_key` |
| `kitsuanime` | series | the anime a Kitsu user watches or plans (TVDB id from Kitsu's mappings, else the title) | `user` |
| `myanimelist` | series | the anime a MyAnimeList user watches or plans (by title: MyAnimeList has no TVDB ids) | `user`, `api_key` (the client id of an API client of myanimelist.net) |
| `tvdbfavorites` | series | the favorite series of a TheTVDB subscriber | `api_key` (a TheTVDB v4 API key), `user` (the subscriber PIN) |

```toml
[[lists]]
name = "Radarr"
type = "radarrlist"
enabled = true
url = "http://192.168.1.100:7878"
api_key = "your_radarr_api_key"
```

### 8c. Mapped RSS Feed (`rssmapped`)

Any RSS or Atom feed (`url`) whose items name movies or series: a blog's "new on disc" feed, a site's watchlist feed, a feed of a forum section. The `rss_*` settings say where an item keeps what the list needs (Configuration → Lists, section **RSS Feed Mapping**). A field is an element of the `<item>` (RSS) or `<entry>` (Atom) by its name without namespace prefix (`title`, `link`, `guid`, `description`, `id` for `<imdb:id>`), or `element@attribute` for an attribute (`enclosure@url`, `link@href` in Atom). Several fields, comma-separated: the first one with a value counts.

| Setting | Default | Meaning |
|---|---|---|
| `rss_title_field` | `title` | the field with the title |
| `rss_title_regex` | empty | a regular expression on the title, with named groups `(?P<title>…)` and `(?P<year>…)` (without names, group 1 is the title); empty: the title as it is, a year in brackets at its end (`Heat (1995)`, `Heat [1995]`) is taken as the year |
| `rss_year_field` | empty | a field whose text contains the year (the first year 1800–2099 in it) |
| `rss_imdb_field` | empty | the field(s) searched for an IMDb id (`tt1234567`); empty: every element and attribute of the item |
| `rss_tvdb_field` | empty | a field whose first number is the TVDB id (series) |

Movie groups add the IMDb id of an item, or look the movie up by title and year when there is none (titles that can't be matched are logged). Series groups add a series by its TVDB id, else by its title. `limit` caps the number of items read.

```toml
[[lists]]
name = "New releases blog"
type = "rssmapped"
enabled = true
url = "https://example.org/feed/"
rss_title_regex = '^(?:New: )?(?P<title>.+?) \((?P<year>\d{4})\)'
rss_imdb_field = "link, description"
```

### 9. Series Config File

Define custom TV series lists in TOML files.

**Type:** `seriesconfig`

**Parameters:**
* **manual_config_file**: Path to TOML file (relative to executable or absolute path)

**Example:**
```toml
[[lists]]
name = "Custom_Series"
type = "seriesconfig"
enabled = true
manual_config_file = "series.toml"
```

**Series Config File Format:**

Every entry is a `[[config]]` table (the same format is used by the audiobook, book and music files):

```toml
[[config]]
name = "Battlestar Galactica 2003"
tvdb_id = 73545
alternatename = ["Battlestar Galactica (2003)"]   # extra names for release matching
disallowedname = []                               # names that must NOT match this series
identifiedby = "ep"        # "ep" (S01E01) or "date" (daily shows)
source = "tvdb"            # "tvdb", "scraper", "theporndb" or "none"
target = ""                # optional own library path (must be a configured path)
user_agent = ""            # optional User-Agent for this entry's scraper (source = "scraper"); empty: the scraper's browser User-Agent
dont_upgrade = false
dont_search = false
search_specials = false    # also search season 0
ignore_runtime = false
```

An optional `[global]` table sets defaults for every entry of the file that doesn't set the field itself:

```toml
[global]
identifiedby = "date"   # default for identifiedby
source = "none"         # default for source: tvdb, scraper, theporndb or none
search = true           # false = every series defaults to dont_search = true
upgrade = true          # false = every series defaults to dont_upgrade = true
```

A value in the entry always wins, also `dont_search = false` against `search = false`.

Changes to `identifiedby`, `dont_upgrade`, `dont_search`, `search_specials` and `ignore_runtime` only apply when the series is first imported; afterwards change them in the database. The web interface's **Series Config** page (`/admin/seriesconfig`) edits these files: pick the file in the **Config file** dropdown (with its kind, number of entries and the list that imports it); **File defaults** above each file's series sets `[global]` (Source and Identified by for series files), values that come from it are marked, and saves only the fields an entry sets, so untouched series keep following `[global]`.

`config/series.example.toml` in the repository shows every setting of a series file, including the scraper settings.

**Series from a website (`source = "scraper"`):**

For series without TVDB data, episodes can be scraped from a website. Set `scraper_type` and the matching fields:

* **scraper_type**: `htmlxpath`, `csrfapi`, `algolia` or `project1service`
* **start_url**: First page (htmlxpath), CSRF cookie page (csrfapi), page with the Algolia credentials (algolia) or the page setting the instance token (project1service)
* **site_url**: Base URL for relative links
* **wait_seconds**: Seconds between requests (default `2`)
* **date_format**: Go date layout of the dates; empty = ISO 8601
* htmlxpath: **scene_node_xpath**, **title_xpath**, **url_xpath**, **date_xpath** (required), **actors_xpath**, **title_attribute**, **url_attribute**, **page_url_pattern** (`{page}` placeholder), **pagination_type** (`sequential`/`offset`), **page_increment**
  * **plot_xpath**: plot (description) relative to the scene node on the list page; becomes the episode overview, followed by the actors when `actors_xpath` is set. Example: `'.//p[@class="description"]'`
  * **scene_plot_xpath**: plot on the scene's own page (the URL from `url_xpath`), for sites whose list pages show none; loaded only for episodes without a plot yet, at most 25 per run, with the site's `wait_seconds` between requests. Example: `'//div[@class="scene-description"]'`
* **site_id**: Numeric ID of the site, for reference only (optional)
  * Pages are loaded through the headless Chrome from `headless_chrome_url` in [General](General#headless-chrome-chart-pages) when it is set
* csrfapi: **csrf_cookie_name**, **csrf_header_name**, **skip_csrf** (public APIs), **api_url_pattern** (`{page}`), **page_start_index** (`1`, or `-1` for 0-based), **pagination_type**, **page_increment**, **results_array_path**, **title_field**, **date_field**, **url_field** (required), **actors_field**, **actor_name_field**, **runtime_field**
* algolia: **site_filter_name**, **serie_filter_name**, **network_filter_name**, **network_site_filter_name** (`network,site`)
* project1service: **filter_collection_id**, **filter_brand_id** (takes priority over the collection)

```toml
[[config]]
name = "Some Web Series"
source = "scraper"
scraper_type = "htmlxpath"
start_url = "https://example.com/videos/"
site_url = "https://example.com"
scene_node_xpath = "//div[@class='video-thumb']"
title_xpath = ".//span[@class='title']/a"
url_xpath = ".//a"
date_xpath = ".//span[@class='date']"
page_url_pattern = "https://example.com/videos/{page}"
date_format = "Jan 2, 2006"
```

**Series from ThePornDB (`source = "theporndb"`):**

When a studio site can't be read anymore (its pages show a "verify you are human" or age check to the scraper), its scenes can come from [ThePornDB](https://theporndb.net) instead. Only series with this source use it; the others are unchanged.

* **theporndb_apikey** in [General](General#api-keys) is required: create a free account at theporndb.net and a token on its *API Tokens* page (the general settings' **Test** button checks it).
* **theporndb_site**: the site's ThePornDB id, uuid or slug. The **Search** button next to the field in the Series Config editor lists the sites named like the series. Empty: the site whose name (or short name) is the series name, letters and digits compared; when none is, the job log names the sites found.
* The scenes become episodes by date (`identifiedby = "date"`), newest first: the update reads the first page (25 scenes), a full refresh all of them. The plot and the performers make the overview.
* **Switching from a scraper:** episodes the site scraper already wrote stay. A scene is the same episode when it has the same date and the same title (letters and digits compared), or when it is the only one on that date on both sides; it then keeps its title (files are named by it) and only gets what is empty filled (overview, ThePornDB id, page). The `scraper_type` and XPath fields may stay in the entry; they are not used.

```toml
[[config]]
name = "momsteachsex"
identifiedby = "date"
source = "theporndb"
theporndb_site = "187"     # optional; Search finds it
target = "/data2/x/_sites/momsteachsex"
alternatename = ["mts"]
```

### 10. Movie Scraper

Scrape movies from a website - either an HTML page read with XPath, or a JSON API protected by a CSRF token. Each item needs an IMDb ID or a title (+ year), which is matched to IMDb.

**Type:** `moviescraper`

**Parameters (both scraper types):**
* **movie_scraper_type**: `htmlxpath` (HTML pages) or `csrfapi` (CSRF-protected JSON API)
* **movie_scraper_start_url**: First page (htmlxpath) or the page that sets the CSRF cookie (csrfapi)
* **movie_scraper_site_url**: Base URL used to resolve relative links (optional)
* **movie_scraper_site_id**: Numeric ID of the site, for reference only (the scraper doesn't use it)
* **movie_date_format**: Go date layout for the date fields (e.g. `2006-01-02`); empty = ISO 8601
* **movie_wait_seconds**: Seconds between requests (default `2`)
* Plus common filter parameters

**htmlxpath parameters:**
* **movie_scene_node_xpath**: XPath selecting each movie container (required)
  * With `headless_chrome_url` set in [General](General#headless-chrome-chart-pages), the pages are loaded through that headless Chrome
* **movie_title_xpath**: Title, relative to the container (required)
* **movie_year_xpath**, **movie_imdbid_xpath**, **movie_url_xpath**, **movie_rating_xpath**, **movie_genre_xpath**, **movie_release_date_xpath**: optional fields, relative to the container
* **movie_title_attribute** / **movie_url_attribute**: read the value from an attribute instead of the text (URL default: `href`)
* **movie_page_url_pattern**: URL with `{page}` placeholder for further pages
* **movie_pagination_type**: `sequential` (1, 2, 3, ...) or `offset` (0, 12, 24, ...)
* **movie_page_increment**: Offset step for `offset` pagination

**csrfapi parameters:**
* **movie_csrf_cookie_name**: Cookie holding the token (e.g. `XSRF-TOKEN`)
* **movie_csrf_header_name**: Header the token is sent in (e.g. `X-XSRF-TOKEN`)
* **movie_api_url_pattern**: API URL with `{page}` placeholder
* **movie_page_start_index**: `1` for 1-based pages (default), `-1` for 0-based
* **movie_results_array_path**: Dot path to the result array (e.g. `data.results`)
* **movie_title_field** (required), **movie_year_field**, **movie_imdbid_field**, **movie_url_field**, **movie_rating_field**, **movie_genre_field**, **movie_release_date_field**: field names in each result

**Example (HTML/XPath):**
```toml
[[lists]]
name = "Custom_Movie_Site"
type = "moviescraper"
enabled = true
movie_scraper_type = "htmlxpath"
movie_scraper_start_url = "https://example.com/movies/"
movie_scraper_site_url = "https://example.com"
movie_scene_node_xpath = "//div[@class='movie-item']"
movie_title_xpath = ".//h2[@class='title']"
movie_year_xpath = ".//span[@class='year']"
movie_url_xpath = ".//a"
movie_page_url_pattern = "https://example.com/movies/page/{page}"
movie_pagination_type = "sequential"
limit = "50"
```

**Example (CSRF API):**
```toml
[[lists]]
name = "CSRF_Protected_Site"
type = "moviescraper"
enabled = true
movie_scraper_type = "csrfapi"
movie_scraper_start_url = "https://example.com/"
movie_csrf_cookie_name = "XSRF-TOKEN"
movie_csrf_header_name = "X-XSRF-TOKEN"
movie_api_url_pattern = "https://example.com/api/movies?page={page}"
movie_results_array_path = "data.results"
movie_title_field = "title"
movie_year_field = "release_year"
movie_imdbid_field = "imdb_id"
limit = "50"
```

### 11. Newznab RSS Feed

Monitor Newznab/Torznab RSS feeds for new releases.

**Type:** `newznabrss`

**Parameters:**
* **url**: Full RSS feed URL including API key and parameters
* Plus common filter parameters

**Important:**
- Also requires indexer configuration in quality template with same name
- Use `add_found=true` in media group list config to add discovered movies

**Example:**
```toml
[[lists]]
name = "RSS_Feed"
type = "newznabrss"
url = "http://indexer:9117/api/v2.0/indexers/1337x/results/torznab/api?apikey=key&t=search&cat=2000"
enabled = true
limit = 20
min_votes = 200
min_rating = 4.5
exclude_genre = ["Horror", "Documentary"]
include_genre = []
```

**Corresponding Media Group Config:**
```toml
[[media.movies.lists]]
name = "RSS Feed"
enabled = true
add_found = true  # Add discovered movies automatically
template_list = "RSS_Feed"
template_quality = "HD"
template_scheduler = "Default"
```

**Corresponding Quality Template:**
```toml
[[quality.indexers]]
template_indexer = "RSS_Feed"  # Must match list name
template_downloader = "qbittorrent"
template_path_nzb = "movies"
template_regex = "english_only"
categories_indexer = "2000"
category_downloader = "Movies"
```

### 12. Audiobook Config File

Define audiobooks to track in a TOML file.

**Type:** `audiobookconfig`

**Parameters:**
* **manual_config_file**: Path to TOML file containing audiobook definitions

**Example:**
```toml
[[lists]]
name = "My_Audiobooks"
type = "audiobookconfig"
enabled = true
manual_config_file = "audiobooks.toml"
```

**Audiobook Config File Format:**

Monitor all audiobooks of an author, all books of a series, or single titles:

```toml
[[config]]
name = "Dan Brown"
author_name = "Dan Brown"
author_id = ""             # Audible or Goodreads author ID, optional

[[config]]
name = "Harry Potter"
book_series_name = "Harry Potter"
book_series_id = ""        # Audible/Goodreads series ID, optional

[[config]]
name = "The Hitchhiker's Guide to the Galaxy"   # a single title
```

`dont_upgrade`, `dont_search` and `ignore_runtime` work as in the series file.

### 13. Book Config File

Define ebooks/books to track in a TOML file.

**Type:** `bookconfig`

**Parameters:**
* **manual_config_file**: Path to TOML file containing book definitions

**Example:**
```toml
[[lists]]
name = "My_Books"
type = "bookconfig"
enabled = true
manual_config_file = "books.toml"
```

The file has the same `[[config]]` format as the audiobook file (`author_name`, `author_id`, `book_series_name`, `book_series_id` or a single title in `name`).

### 14. Music Config File

Define music albums or artists to track in a TOML file.

**Type:** `musicconfig`

**Parameters:**
* **manual_config_file**: Path to TOML file containing music/album definitions

**Example:**
```toml
[[lists]]
name = "My_Music"
type = "musicconfig"
enabled = true
manual_config_file = "music.toml"
```

**Music Config File Format:**

Monitor all albums of an artist, a compilation series, or single albums:

```toml
[[config]]
name = "Pink Floyd"
artist_name = "Pink Floyd"
artist_id = "83d91898-7763-47d7-b03b-b92132375c47"   # MusicBrainz artist ID, optional

[[config]]
name = "Bravo Hits"
album_series_name = "Bravo Hits"
album_series_id = "1350fce9-08ab-40ba-a7bb-ed3cfb869499"   # MusicBrainz series ID
ignore_runtime = true
mb_media_formats = ["CD", "Digital Media"]   # only releases whose discs all have these formats
allow_all_formats_when_structuring = true     # ignore the format filter when organizing downloaded files
```

### 15. Music Charts

Scrape music album charts from supported websites using XPath.

**Type:** `musiccharts`

**Supported sites (set `url` accordingly):**
* https://www.offiziellecharts.de/charts/album (German official charts)
* https://www.officialcharts.com/charts/albums-chart/ (UK official charts — any chart slug works)

**Parameters:**
* **url**: Full chart URL, optionally including a date path segment
* **chart_entry_node_xpath**: XPath to select each chart entry element on the page
* **chart_title_xpath**: XPath relative to entry node for album title
* **chart_artist_xpath**: XPath relative to entry node for artist name (optional)
* **chart_title_attribute**: HTML attribute to extract title from instead of inner text (optional)
* **chart_artist_attribute**: HTML attribute to extract artist from instead of inner text (optional)
* **chart_default_artist**: Fallback artist when XPath returns empty (e.g., `"Various Artists"` for compilation charts)
* **chart_date_url_pattern**: URL template with `{date}` placeholder for date-specific chart imports (optional)
* **chart_date_format**: How to format `{date}` — `"timestamp_ms"` (default, Unix milliseconds), `"timestamp"` (Unix seconds), or a Go time layout like `"20060102"` for YYYYMMDD

Some chart sites (offiziellecharts.de among them) refuse direct requests and only serve a real browser. For those, set **headless_chrome_url** in `[general]` to a headless Chrome with the browserless `/content` API (e.g. the `ghcr.io/browserless/chromium` container): musiccharts and bookbestsellers lists (and htmlxpath scrapers) then load their pages through it. Empty (the default) fetches them directly.

**Example (Offizielle Deutsche Charts):**
```toml
[[lists]]
name = "DE_Album_Charts"
type = "musiccharts"
enabled = true
url = "https://www.offiziellecharts.de/charts/album"
chart_entry_node_xpath = "//table[contains(@class,'chart-table')]//tr[contains(@class,'drill-down-link')]"
chart_title_xpath = ".//span[@class='info-title']"
chart_artist_xpath = ".//span[@class='info-artist']"
chart_default_artist = "Various Artists"
chart_date_url_pattern = "https://www.offiziellecharts.de/charts/album/for-date-{date}"
chart_date_format = "timestamp_ms"
limit = "40"
```

**Example (UK Official Charts):**
```toml
[[lists]]
name = "UK_Album_Charts"
type = "musiccharts"
enabled = true
url = "https://www.officialcharts.com/charts/albums-chart/"
chart_entry_node_xpath = "//li[contains(@class,'chart-item')]"
chart_title_xpath = ".//div[contains(@class,'title')]"
chart_artist_xpath = ".//div[contains(@class,'artist')]"
chart_date_url_pattern = "https://www.officialcharts.com/charts/albums-chart/{date}/7502/"
chart_date_format = "20060102"
limit = "40"
```

### 16. Last.fm Top Artists

Import the Last.fm global top-artists chart. Each artist is looked up in MusicBrainz and their albums are added to your library.

**Type:** `lastfmtopartists`

**Requirements:**
* `lastfm_apikey` must be set in general configuration

**Parameters:**
* **limit**: Number of top artists to fetch (default: `100`, max: `1000`)

**Example:**
```toml
[[lists]]
name = "LastFM_Top_Artists"
type = "lastfmtopartists"
enabled = true
limit = "50"
```

### 17. Book Bestsellers

Scrape book bestseller lists from supported websites using XPath.

**Type:** `bookbestsellers`

**Supported sites (set `url` accordingly):**
* https://www.thalia.de/buch/aktuelles/buch-bestseller
* https://www.bestsellerliste.de/spiegel-bestseller-hardcover-belletristik/
* https://www.bestsellerliste.de/spiegel-bestseller-paperback-belletristik/
* https://www.bestsellerliste.de/spiegel-bestseller-taschenbuecher-belletristik/

**Parameters:** Same XPath parameters as `musiccharts` — `chart_entry_node_xpath`, `chart_title_xpath`, `chart_artist_xpath`, `chart_title_attribute`, `chart_artist_attribute`, `chart_default_artist`

**Example:**
```toml
[[lists]]
name = "Spiegel_Bestseller"
type = "bookbestsellers"
enabled = true
url = "https://www.bestsellerliste.de/spiegel-bestseller-hardcover-belletristik/"
chart_entry_node_xpath = "//ol[contains(@class,'list')]/li"
chart_title_xpath = ".//span[@class='title']"
chart_artist_xpath = ".//span[@class='author']"
limit = "20"
```

### 18. Rotten Tomatoes

Import movies from a Rotten Tomatoes browse page or an editorial guide (e.g. "best horror movies"). Rotten Tomatoes has no IMDb IDs, so each entry is matched to IMDb by **title and year** - through your local movies, the local IMDb database and the configured metadata sources.

**Type:** `rottentomatoes`

**Parameters:**
* **url**: Browse page (`https://www.rottentomatoes.com/browse/movies_in_theaters/...`) or editorial guide (`https://editorial.rottentomatoes.com/guide/...`)
* **limit**: Maximum number of entries (optional)

**Example:**
```toml
[[lists]]
name = "RT_Certified_Fresh"
type = "rottentomatoes"
enabled = true
url = "https://www.rottentomatoes.com/browse/movies_at_home/critics:certified_fresh"
limit = "50"
```

### 19. Letterboxd

Import movies from a Letterboxd watchlist or list. The IMDb ID is taken from the film's page link when it is there; otherwise the entry is matched by **title and year** like Rotten Tomatoes. Lists are read page by page (up to 50 pages, 2 seconds apart).

**Type:** `letterboxd`

**Parameters:**
* **url**: Watchlist (`https://letterboxd.com/<user>/watchlist/`) or list (`https://letterboxd.com/<user>/list/<name>/`)
* **limit**: Maximum number of entries (optional)

**Example:**
```toml
[[lists]]
name = "Letterboxd_Watchlist"
type = "letterboxd"
enabled = true
url = "https://letterboxd.com/someuser/watchlist/"
```

### 20. IRC Announce Channel

Watch the announce channel of a tracker on IRC and add the announced titles. The connection stays open in the background; every scheduled feed run takes the announcements collected since the previous run.

**Type:** `irc`

**Parameters:**
* **irc_server**: `host:port`, e.g. `irc.tracker.org:6697`
* **irc_use_tls**: Connect with TLS (use the TLS port, commonly 6697)
* **irc_nick**: Nickname (some trackers require your account name)
* **irc_nickserv_password**: Sends `IDENTIFY <password>` to NickServ when set
* **irc_invite_command**: Raw command sent after login to get invited, e.g. `PRIVMSG Inviter :!invite myuser mykey`
* **irc_channels**: Channels to join, e.g. `["#announce"]`
* **irc_announce_nicks**: Only parse messages from these nicks (e.g. the announce bot); empty = everyone
* **irc_announce_regex**: Go regex with named groups applied to each line. Groups by media type: movies `imdb`; series `title`, `tvdb`; music `title`, `artist`; books/audiobooks `title`, `author`; `year` is optional for all
* **irc_read_seconds**: How long the first run after connecting waits for announcements (default 30)

**Example:**
```toml
[[lists]]
name = "Tracker_Announce"
type = "irc"
enabled = true
irc_server = "irc.tracker.org:6697"
irc_use_tls = true
irc_nick = "myuser"
irc_nickserv_password = "secret"
irc_channels = ["#announce"]
irc_announce_nicks = ["AnnounceBot"]
irc_announce_regex = 'New: (?P<title>.+?) \[(?P<year>\d{4})\].*imdb\.com/title/(?P<imdb>tt\d+)'
```

### 21. Comic Lists

Three list types fill comic groups ([Comics](Comics)).

**Type:** `comicconfig`: a manual config file (`manual_config_file`, editable on the Manual Config page like the series and book files) of series and the numbers wanted:

```toml
[[config]]
name = "Watchmen"
numbers = "1-12"           # ranges and single numbers: "1-3, 12"
year = 1986                # optional, helps the metadata lookup

[[config]]
name = "Akira"
numbers = "1-6"
unit = "volume"            # issue (default), volume or chapter
kind = "manga"             # optional
```

`dont_search = true` leaves an entry out of the import.

**Type:** `anilistmanga`: the manga list of an AniList user (`url` = the user name, no key). Each manga adds all its volumes; one whose volume count AniList doesn't know yet (still running) adds the volumes up to the one after the last one read.

**Type:** `comicvinevolume`: Comic Vine volumes with all their issues (`url` = volume ids, comma-separated, e.g. `18166` from `comicvine.gamespot.com/saga/4050-18166/`). Needs `comic_vine_apikey` ([General](General)).

```toml
[[lists]]
name = "comics"
type = "comicvinevolume"
url = "18166, 4937"
enabled = true
```

## Remove From List Feature

Only **TMDB** and **Trakt user lists** support automatic removal of items after import.

**Supported List Types:**
- `tmdblist`
- `traktpublicmovielist`
- `traktpublicshowlist`

**Parameter:**
* **remove_from_list**: Remove items from source list after adding to database (`true`/`false`, default: `false`)

**Example:**
```toml
# TMDB List with auto-remove
[[lists]]
name = "TMDB_Watchlist"
type = "tmdblist"
tmdb_list = [123456]
enabled = true
remove_from_list = true  # Auto-remove from TMDB list after import

# Trakt List with auto-remove
[[lists]]
name = "Trakt_Watchlist"
type = "traktpublicmovielist"
trakt_username = "user"
trakt_listname = "watchlist"
trakt_listtype = "movie"
enabled = true
remove_from_list = true  # Auto-remove from Trakt list after import
```

**Note:** Other list types (IMDB, Plex, Jellyfin, etc.) do not support automatic removal.

## Linking Lists to Media Groups

Lists are connected to media in your media group configuration:

```toml
[[media.movies]]
name = "EN"
# ... other settings ...

  [[media.movies.lists]]
  name = "EN Movies"           # Unique name for this list instance
  enabled = true
  add_found = false            # Add media not in DB if found
  template_list = "Watchlist"  # Links to list by name
  template_quality = "HD"      # Quality profile to use
  template_scheduler = "Default"
  ignore_template_lists = []   # Skip if media in these lists
  replace_template_lists = []  # Replace media from these lists
```

## List Priority and Relationships

### Ignore Lists

Skip entries that exist in other lists:

```toml
[[media.movies.lists]]
name = "HD Movies"
template_list = "Trakt_Popular"
template_quality = "HD"
ignore_template_lists = ["4K_Movies"]  # Skip if already in 4K list
```

### Replace Lists

Upgrade/replace entries from lower quality lists:

```toml
[[media.movies.lists]]
name = "4K Movies"
template_list = "IMDB_Watchlist"
template_quality = "4K"
replace_template_lists = ["HD_Movies", "SD_Movies"]  # Replace lower quality
```

## Exports

An `[[export]]` (**Configuration → Export**, run and watched on **Library Tasks → Exports**) writes the movies, series, music (albums) or audiobooks of a source to a target (`media_type`: `movie`, `series`, `music`, `audiobook`; music and audiobooks from `database`, `media_lists` or `playlist` to `csv`, `json`, `m3u` or `pls`). Unlike `list_sync = "export"` of a single list, it takes any source and any of the targets, and can keep the target exactly in step with the source.

![Export configuration](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/config-export.png)

![Exports page](https://raw.githubusercontent.com/Kellerman81/go_media_downloader/main/docs/screenshots/exports.png)

**Sources** (`source`):
* `database` - every movie or series of the media groups in `source_groups` (empty: all groups of `media_type`)
* `media_lists` - the media lists named in `source_lists`
* `list` - what a `[[lists]]` entry (`source_list`) holds: a Trakt, TMDB or IMDb list, a chart, ... - e.g. to copy a Trakt list to TMDB
* `playlist` - a playlist of the web interface, `owner/name` (`source_playlist`); episodes count as their series

`source_filter` narrows the database and media list sources: `all`, `downloaded` (with a file) or `missing`.

**Filters** narrow the `database` and `media_lists` sources further. Each takes several values, which are alternatives (any of them); different filters must all match:
* `filter_genres` - genres as the metadata names them, e.g. `["Music", "Musical"]` for music films (audiobooks have no genres)
* `filter_years` - years or ranges: `2005`, `1990-1999`, `-1980` (up to), `2010-` (from)
* `filter_people` - cast members (movies, series), artists (music) or authors (audiobooks), full names, case does not matter
* `filter_folders` - folders as the server sees them: entries with a file below one; `m3u`/`pls` then take only the files below them
* `filter_watched` - `watched` (every file played to the end) or `unwatched`, by the account `filter_account` (default `admin`)
* `filter_rating` - one range of ratings (a single value, not a list): `5.5-9`, `7-` (from), `-6` (up to); a decimal comma works too. Movies by their vote average, series by `filter_rating_by` (`user`: Trakt/TVmaze, the default; `site`: TheTVDB), both 0-10; audiobooks by their average rating (0-5). Titles without a rating are left out; music has no rating

**Targets** (`target`):
* `list` - a `[[lists]]` entry (`target_list`) of type `tmdblist` / `tmdbshowlist` (its first `tmdb_list`, as the TMDB account of TMDB Authenticate), `traktpublicmovielist` / `traktpublicshowlist` (`trakt_username`'s `trakt_list_name`, or `watchlist`, as the Trakt account of Trakt Authenticate), `plexwatchlist` (the watchlist of its Plex token), `jellyfinwatchlist` or `embywatchlist` (the favorites of its Jellyfin or Emby user)
* `csv` (imdb_id, tvdb_id, title, year), `json`, `letterboxd` (Letterboxd's import format) - `target_file`, written whole on every run
* `m3u` / `pls` - a **playlist file** of the titles' files (`target_file`, written whole on every run; a name ending in `.m3u8` tells players it is UTF-8): movies with their files, series with every downloaded episode in season order, entries labelled `Title (Year)` / `Show S01E02 Title`. Series without a TVDB ID and movies without an IMDb ID (e.g. scraped sites) are included here; the other targets match titles by those IDs and skip them. With the `playlist` source every item of the playlist counts in its order - movies, series, episodes, albums, tracks, audiobooks - whatever `media_type` says.
  * `path_map`: the playlist is played on another system (a PC, a TV, a NAS share), which sees the files under other paths. Each entry maps the beginning of a path, `'server path=target path'`; the longest that fits wins, others stay as they are. In Docker the server path is the container's.
  * `path_style`: `auto` (default: backslashes and CRLF line ends when the mapped path is a Windows one - a drive like `Z:` or a share like `\\nas`), `windows` or `posix` (slashes).
  * `playlist_per_folder`: besides `target_file`, one playlist per series (series), per artist and per album (music), or per author and per book (audiobooks), in the folder of `target_file` and with its extension (`Artist.m3u8`, `Artist - Album.m3u8`). Ignored for movies.
  * `for_accounts`: offer the playlist to the accounts on **My Account → Exports**: they download it with the paths as their own computer reaches the server's folders. Each account maps the server's data folders once there; the page proposes `\\<server>\<folder>` (Windows) or `smb://<server>/<folder>` (others, e.g. for VLC) from the address the browser reached the server under. Without a mapping `path_map` applies. Only accounts that see all media groups of the export completely (not just some folders) get it; a `playlist` source only its owner. Such an export needs no `target_file` while `enabled` is off (it then only serves the accounts). Default: `false`
  * music: the album's tracks in disc and track order, labelled `Artist - Album - Track`; audiobooks: their parts in order. `csv`/`json` of music and audiobooks have the artist or author instead of the IDs.
* `plex_playlist` / `jellyfin_playlist` / `emby_playlist` - `playlist_name` on the Plex, Jellyfin or Emby server of the general settings (`plex_server_url`/`plex_token`, `jellyfin_server_url`/`jellyfin_token`, `emby_server_url`/`emby_token`; Jellyfin and Emby also `jellyfin_user`, the user on that server); created when missing

Movies are matched by IMDb ID, series by TheTVDB ID. Plex, Jellyfin and TMDB only take what they know: the rest is counted as *not found*.

**Mode**: `add` (default) adds what the target lacks; `sync` also removes from the target what the source doesn't have (files are always written whole).

**Interval**: `interval` (`30m`, `12h`, `1d`) runs the export by itself - the job **Run Exports** checks every 15 minutes which are due; empty runs it only with **Run now**. The Exports page shows each export's last run (titles, added, removed, not found, error), kept in `config/exports_state.json`. The Config Check reports exports whose settings don't fit (unknown source or target, a missing list, a list type that can't be written).

```toml
[[export]]
name = "Wanted to Trakt"
enabled = true
media_type = "movie"
source = "media_lists"
source_lists = ["EN Movies"]
source_filter = "missing"
target = "list"
target_list = "MyTraktList"   # a [[lists]] entry, type traktpublicmovielist
mode = "sync"
interval = "1d"

[[export]]
name = "Movies for the PC"
enabled = true
media_type = "movie"
source = "media_lists"
source_lists = ["EN Movies"]
source_filter = "downloaded"
target = "m3u"
target_file = "/config/playlists/movies.m3u8"
# the container's /data2/movies is Z:\Movies on the PC, /data/EN_Series the share \\nas\tv
path_map = ['/data2/movies=Z:\Movies', '/data/EN_Series=\\nas\tv']
path_style = "auto"
interval = "1d"
```

## Tips

1. **Start Small**: Begin with one list and expand as needed
2. **Use Filters**: Apply genre/rating filters to reduce noise
3. **Limit Entries**: Use `limit` to control import size
4. **Multiple Lists**: Combine different sources for better coverage
5. **List Relationships**: Use ignore/replace for quality upgrade workflows
6. **Trakt Auth**: Set up Trakt OAuth for access to private lists
7. **Plex/Jellyfin**: Great for family watchlist integration
8. **RSS Feeds**: Useful for automated monitoring of specific trackers
9. **TMDB Discover**: Powerful for finding movies by specific criteria
10. **Remove From List**: Useful for one-time import lists

## Common Workflows

### Basic Watchlist
```toml
[[lists]]
name = "My_Watchlist"
type = "imdbfile"
imdb_csv_file = "/config/lists/my_watchlist.csv"  # Path to downloaded CSV
enabled = true
min_rating = 5.0
```

### Family Plex Integration
```toml
[[lists]]
name = "Family_Watchlist"
type = "plexwatchlist"
enabled = true
plex_server_url = "http://plex:32400"
plex_token = "token"
plex_username = "family"
```

### Trending Discovery
```toml
[[lists]]
name = "Trending"
type = "traktmovietrending"
enabled = true
limit = 10
min_votes = 1000
min_rating = 6.0
exclude_genre = ["Horror"]
```

### Custom Quality Workflow
```toml
# SD List
[[lists]]
name = "SD_Source"
type = "imdbfile"
imdb_csv_file = "/config/lists/sd_movies.csv"  # Downloaded IMDB CSV
enabled = true

# HD List (replaces SD)
[[lists]]
name = "HD_Source"
type = "traktpublicmovielist"
enabled = true
trakt_username = "user"
trakt_listname = "hd-movies"
trakt_listtype = "movie"

# In media group
[[media.movies.lists]]
name = "SD Movies"
template_list = "SD_Source"
template_quality = "SD"

[[media.movies.lists]]
name = "HD Movies"
template_list = "HD_Source"
template_quality = "HD"
replace_template_lists = ["SD Movies"]  # Upgrade from SD
```
