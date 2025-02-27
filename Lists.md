# List Types

General Parameters - all required!:
* Name: Name of Template
* type: one of the accepted downloader types
* enabled: state of the template - will it be used or not

## IMDB Watchlist

IMDB Watchlist - Reads a PUBLIC Imdb Watchlist and adds all elements to your wanted list

Parameters:
* url: Enter url to your watchlist in the form https://www.imdb.com/list/<listid>/export  where listid is your public list 
* exclude_genre (optional): Array of Genres to skip during import (Requires that your imdb cache is current)
* include_genre (optional): Array of Genres to require during import (Or not and!) (Requires that your imdb cache is current)
* min_votes (optional): Enter minimum amount of imdb votes
* min_rating (optional): Enter minimum imdb rating

Example:
``` 
[[lists]]
name="Watchlist"
type="imdbcsv"
url="https://www.imdb.com/list/ls12345678/export"
enabled=true
min_votes=200
min_rating=4.5
exclude_genre=[]
include_genre=[]
```

## Trakt User List

Reads a Trakt User List and adds all elements to your wanted list

Warning: If you didn't authenticate trakt only public lists are supported!

Parameters:
* type: "traktpublicmovielist" for movies and "traktpublicshowlist" for shows
* exclude_genre (optional - only movies supported): Array of Genres to skip during import (Requires that your imdb cache is current)
* include_genre (optional - only movies supported): Array of Genres to require during import (Or not and!) (Requires that your imdb cache is current)
* min_votes (optional - only movies supported): Enter minimum amount of imdb votes
* min_rating (optional - only movies supported): Enter minimum imdb rating
* limit: Import a maximum amount of entries
* trakt_username: Name of user the list belongs to
* trakt_listname: Name of list of the trakt user
* trakt_listtype: Elements to import (movie or show) 

Example:
``` 
[[lists]]
name="TraktUserMovie"
type="traktpublicmovielist" # Import Trakt Public User List
enabled=true
limit=20
min_votes=200 # Only import movies with at least x votes
min_rating=4.5 # Only import movies with a minimum rating of x.x 
exclude_genre=["Horror","Documentary"]
include_genre=[]
trakt_username="mytraktname"
trakt_listname="mytraktlist"
trakt_listtype="movie"

[[lists]]
name="TraktUserShow"
type="traktpublicshowlist" # Import Trakt Public User List
enabled=true
limit=20
trakt_username="mytraktname"
trakt_listname="mytraktlist"
trakt_listtype="show"
```

## Trakt Special Lists

Import special list elements to your wanted list

Types: 
* traktmoviepopular: Import Popular Movies
* traktmovietrending: Import Trending Movies
* traktmovieanticipated: Import Anticipated Movies
* traktseriepopular: Import Popular Shows (all seasons will be added as wanted)
* traktserietrending: Import Trending Shows (all seasons will be added as wanted)
* traktserieanticipated: Import Anticipated Shows (all seasons will be added as wanted)

Parameters:
* exclude_genre (optional - only movies supported): Array of Genres to skip during import (Requires that your imdb cache is current)
* include_genre (optional - only movies supported): Array of Genres to require during import (Or not and!) (Requires that your imdb cache is current)
* min_votes (optional - only movies supported): Enter minimum amount of imdb votes
* min_rating (optional - only movies supported): Enter minimum imdb rating
* limit: Import a maximum amount of entries

Example:
```
[[lists]]
name="TraktPopular"
type="traktmoviepopular"
enabled=true
limit=20
min_votes=200
min_rating=4.5
exclude_genre=["Horror","Documentary"]
include_genre=[]

[[lists]]
name="TraktPopularShow"
type="traktseriepopular"
enabled=true
limit=20
```


## TMDB Discover

Import special list elements to your wanted list

Parameters:
* exclude_genre (optional - only movies supported): Array of Genres to skip during import (Requires that your imdb cache is current)
* include_genre (optional - only movies supported): Array of Genres to require during import (Or not and!) (Requires that your imdb cache is current)
* min_votes (optional - only movies supported): Enter minimum amount of imdb votes
* min_rating (optional - only movies supported): Enter minimum imdb rating
* tmdb_discover: Array of monitored - uses https://developer.themoviedb.org/reference/discover-movie

Example:
```
[[lists]]
name="TMDBDiscover"
type="tmdbmoviediscover"
enabled=true
min_votes=200
min_rating=4.5
exclude_genre=["Horror","Documentary"]
include_genre=[]
tmdb_discover=['include_video=true&sort_by=primary_release_date.desc&with_companies=4056&with_genres=10749|10751|35']
```

## TMDB List

Import tmdb list elements to your wanted list

Parameters:
* exclude_genre (optional - only movies supported): Array of Genres to skip during import (Requires that your imdb cache is current)
* include_genre (optional - only movies supported): Array of Genres to require during import (Or not and!) (Requires that your imdb cache is current)
* min_votes (optional - only movies supported): Enter minimum amount of imdb votes
* min_rating (optional - only movies supported): Enter minimum imdb rating
* tmdb_list: Array of your list ids

Example:
```
[[lists]]
name="TMDBList"
type="tmdblist"
enabled=true
min_votes=200
min_rating=4.5
exclude_genre=["Horror","Documentary"]
include_genre=[]
tmdb_list=[123456]
```
## RSS Nzb Feed

Import Nzb Rss Feed (only movies currently)

If you want to add movies to your wanted list also you need to configure add_found=true for your list configuration in your Media Type Configuration

Attention: You also need to add an Indexer Entry to your Quality Definition

Parameters:
* URL: Full Url of your rss feed including apikey and additional parameters
* exclude_genre (optional - only movies supported): Array of Genres to skip during import (Requires that your imdb cache is current)
* include_genre (optional - only movies supported): Array of Genres to require during import (Or not and!) (Requires that your imdb cache is current)
* min_votes (optional - only movies supported): Enter minimum amount of imdb votes
* min_rating (optional - only movies supported): Enter minimum imdb rating
* limit: Import a maximum amount of entries

Example:
```
[[lists]]
name="RSSFeed"
type="newznabrss" # List to use as source with auto download of missing/upgrades - add "Name" as template_indexer in quality of list - only movies supported - use add_found of list in group to add found movies
url="http://ip:9117/api/v2.0/indexers/1337x/results/torznab/api?apikey=&t=search&cat=&q=%22test%22" #use full url
enabled=true
limit=20 # Number of items to fetch
min_votes=200 # Only import movies with at least x votes
min_rating=4.5 # Only import movies with a minimum rating of x.x 
exclude_genre=["Horror","Documentary"]
include_genre=[]

[[media.movies]]
...
[[media.movies.lists]]
  add_found = true
  enabled = true
  ignore_template_lists = ["Watchlist"]
  name = "RSS Feed"
  template_list = "RSSFeed"
  template_quality = "HD"
  template_scheduler = "Default"

[[quality]]
...
[[quality.indexers]]
    additional_query_params = "" #won't be used
    categories_indexer = "123" # value not important
    category_dowloader = "Movies" # Please enter
    custom_query_string = ""
    history_check_title = true
    skip_empty_size = true
    template_downloader = "deluge"
    template_indexer = "RSSFeed" # in this case it is the list template name !
    template_path_nzb = "en torrent"
    template_regex = "en"
```

## Custom Show List

Write your own wanted list as a small toml file


Parameters:
* series_config_file: Name of your toml file - if no path is specified - it needs to be in the folder where the executable is

Example:
```
[[lists]]
name="Series"
type="seriesconfig"
enabled=true
series_config_file="series.toml"
```