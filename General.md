# General Types

## General

Parameters:
* log_level: Level of logging information - Use one of: debug, info, error, warning
* db_log_level: Level of logging information - Use one of: debug, info, error, warning - Warning: using debug here is extremely slow
* log_file_size: Size of log files in MB
* log_file_count: Count of old logfiles to keep
* log_compress: Should the old logfiles be compressed?
* worker_metadata: How many Metadata jobs should be run in parallel?
* worker_parse: How many File Parse jobs should be run in parallel?
* worker_search: How many Indexer Searches should be run in parallel?
* webport: Port of API AS String!
* webapikey: Apikey you have to use for API Queries - Url will be http://'server':'webport'/api/...?apikey=mysecure
* concurrent_scheduler: Number of concurrent scheduler Search jobs to run
* movie_meta_source_imdb: Do we want to query the local IMDB cache? I suggest yes
* movie_meta_source_tmdb: Do we want to query the TMDB API? Has most infos
* movie_meta_source_omdb: Do we want to query the OMDB API? if imdb is used you might skip this
* movie_meta_source_trakt: Do we want to query the TRAKT API?
* movie_alternate_title_meta_source_imdb: Do we want to query the local IMDB cache for alternate titles?
* movie_alternate_title_meta_source_tmdb: Do we want to query the TMDB API for alternate titles? Has most infos
* movie_alternate_title_meta_source_omdb: Do we want to query the OMDB API for alternate titles? if imdb is used you might skip this
* movie_alternate_title_meta_source_trakt: Do we want to query the TRAKT API for alternate titles?
* serie_alternate_title_meta_source_imdb: Do we want to query the local IMDB cache for alternate titles?
* serie_alternate_title_meta_source_trakt: Do we want to query the TRAKT API for alternate titles?
* movie_meta_source_priority: Array of one/many of 'imdb', 'omdb', 'tmdb', 'trakt' - The first one will define most fields - the others will only fill empty fields
* movie_parse_meta_source_priority: Array of one/many of 'imdb', 'omdb', 'tmdb', 'trakt' - The first one will define most fields - the others will only fill empty fields - this one will be used for file parse jobs
* movie_rss_meta_source_priority: Array of one/many of 'imdb', 'omdb', 'tmdb', 'trakt' - The first one will define most fields - the others will only fill empty fields - this one will be used for rss indexer scans - don't include too many here to keep it fast - local imdb preferred
* serie_meta_source_tmdb: Do we want to query the TMDB API? Has most infos
* serie_meta_source_trakt: Do we want to query the TRAKT API? Trakt has episode runtime - so i suggest yes.
* scheduler_disabled: Disable all scheduler jobs?
* enable_file_watcher: Check the root folder for config file changes? Might cause RAM issues
* omdb_apikey: Your OMDB API Key
* themoviedb_apikey: Your TMDB API Key
* trakt_client_id: Your Trakt API Client ID
* trakt_client_secret: Your Trakt API Client Secret
* failed_indexer_block_time: How many minutes should an indexer be skipped after an error occured? Default: 5
* disable_parser_string_match: By Default the system uses a string parser to parse the releases - if you enable the use of regex in the qualities you can disable this or leave it. The use of regex might be better for parsing but causes a higher CPU load.
* use_godir: We use the file.walk go function to find files - if your files weren't found try to enable this alternative file scanner
* move_buffer_size_kb: Buffer to use for file moves in KB. - Don't make it too small or too big
* use_cron_instead_of_interval: Convert all intervals to cron jobs?
* max_database_backups: Maximum number of old database backups to keep
* trakt_limiter_seconds: Number of seconds after which the Trakt Limiter resets
* trakt_limiter_calls: Number of calls allowed in a window till the Limiter resets
* tvdb_limiter_seconds: Number of seconds after which the TVDB Limiter resets
* tvdb_limiter_calls: Number of calls allowed in a window till the Limiter resets
* omdb_limiter_seconds: Number of seconds after which the OMDB Limiter resets
* omdb_limiter_calls: Number of calls allowed in a window till the Limiter resets
* tmdb_limiter_seconds: Number of seconds after which the TMDB Limiter resets
* tmdb_limiter_calls: Number of calls allowed in a window till the Limiter resets
* ffprobe_path: Path where the ffprobe file is located in (without the actual file) - Linux Users should install with package manager (ex. apt-get -y install ffmpeg) - Windows Users please download https://www.gyan.dev/ffmpeg/builds/ffmpeg-git-github - Filename needs to be fprobe or for Windows fprobe.exe - Leave this empty to look in the path of the executable

Example:
```
[general]
## Attention: Match Lists and Cases!! ##
## defaults: num fields: 0, string fields: "", bool fields: false
## Changes to web, log, limiter and scheduler are only loaded during start! So please restart after changing - you can reload the file using the /api/config/refresh Endpoint

log_level = "Debug"
db_log_level = "Info"
log_file_size = 20
log_file_count = 10
log_compress = true
worker_metadata = 4
worker_parse = 2
worker_search = 2
webport  = "9090"
webapikey = "mysecure"
concurrent_scheduler = 2
movie_meta_source_imdb = true
movie_meta_source_tmdb = true
movie_meta_source_omdb = false
movie_meta_source_trakt = true
movie_alternate_title_meta_source_imdb = true
movie_alternate_title_meta_source_tmdb = true
movie_alternate_title_meta_source_omdb = false
movie_alternate_title_meta_source_trakt = true
serie_alternate_title_meta_source_imdb = true
serie_alternate_title_meta_source_trakt = true
movie_meta_source_priority = ["imdb","tmdb","trakt"]
movie_parse_meta_source_priority = ["imdb","tmdb"]
movie_rss_meta_source_priority = ["imdb"]
serie_meta_source_tmdb = true
serie_meta_source_trakt = true
scheduler_disabled = 'true'
enable_file_watcher = false
omdb_apikey =  "insert"
themoviedb_apikey="insert"
trakt_client_id="insert"
trakt_client_secret="insert"
failed_indexer_block_time = 1
disable_parser_string_match = true
use_godir = true
move_buffer_size_kb = 10
use_cron_instead_of_interval = true
max_database_backups = 5
  
trakt_limiter_seconds=1
trakt_limiter_calls=20
tvdb_limiter_seconds=1
tvdb_limiter_calls=10
tmdb_limiter_seconds=1
tmdb_limiter_calls=20
omdb_limiter_seconds=1
omdb_limiter_calls=10

ffprobe_path=""
```

## Imdb

Parameters:
* indexed_types: Array of types to index into imdb cache - Possibilies: movie, tvMovie, short, tvSeries, tvEpisode, video, videoGame, tvSpecial, tvMiniSeries - Warning: the use of tvEpisode produces a big cache file
* indexed_languages: Array of alternate Languages of titles to import - don't forget "\N" for an empty value
* index_full: If set to true a lot of infos are imported - if set to false no votes and ratings and a lot of columns will be empty

Example:
```
[imdbindexer]
indexed_types=["movie","tvMovie"]
indexed_languages=["DE","US","UK",'\N']
index_full=true
```
