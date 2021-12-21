# Groups

Groups are for the seperation of jobs. So you can create a group for scanning movies or one for 'language' Movies and one for english movies.
Also you can add groups for series.

Parameters: media.movies and media.series have the same!
* name: The Name of the group - try to keep it unique
* default_quality: Name of the default quality if no quality could be found
* default_resolution: Name of the default resolution if no resolution could be found
* naming: The Naming Algorithm for renames - look below for possibilities - include imdb or tvdb for maximum compability
* template_quality: Default Quality for this group - Map to Quality template name
* template_scheduler: Default Scheduler for this group - Map to Scheduler template name
* metadata_language: TMDB/TVDB Language to use for API calls - I suggest to use english if possible
* metadata_title_languages: Array of Language/Country Codes to allow for alternate title names - Attention: If multiple groups are used they share their alternate titles!
* structure: Do you want to structure your downloaded releases?
* search_missing_incremental: How many missing elements should we search for during one incremental scan?
* search_upgrade_incremental: How many missing elements should we search for during one incremental scan?

```
[media]

	[[media.movies]]
	name="EN"
	default_quality="sdtv"
	default_resolution="360p"
	naming = "{{.Dbmovie.Title}} ({{.Dbmovie.Year}})/{{.Dbmovie.Title}} ({{.Dbmovie.Year}}) [{{.Source.Resolution}} {{.Source.Quality}} {{.Source.Codec}} {{.Source.Audio}}{{if eq .Source.Proper true}} proper{{end}}{{if eq .Source.Extended true}} extended{{end}}] ({{.Source.Imdb}})"
	template_quality="SD"	
	template_scheduler="Default"
	metadata_language="English"
	metadata_title_languages=["US","UK"]
	structure=true
	search_missing_incremental = 20 
	search_upgrade_incremental = 20
		[[media.movies.data]]
		template_path="en movies"
		[[media.movies.data_import]]
		template_path="en movies import"
		[[media.movies.lists]]
		name="EN Movies"
		enabled=true
		add_found=false 
		template_list="Movies"
		template_quality="SD"
		template_scheduler="Default"
		ignore_template_lists=[]
		replace_template_lists=["EN Watchlist"]
		[[media.movies.notification]]
		template_notification="pushover"
		event="added_data" #added_download #added_list
		title="New Movie added in {{.Configuration}}"
		message="{{.Title}} - moved from {{.InputNotifier.SourcePath}} to {{.InputNotifier.Targetpath}}{{if .Replaced }} Replaced: {{ range .Replaced }},{{.}}{{end}}{{end}}"
		[[media.movies.notification]]
		template_notification="csvmovies"
		event="added_data" #added_download #added_list
		message="{{.InputNotifier.Time}};{{.Title}};{{.Year}};{{.Imdb}};{{.InputNotifier.SourcePath}};{{.InputNotifier.Targetpath}};{{ range .Replaced }}{{.}},{{end}}"
	
	[[media.series]]
	name="EN"
	default_quality="sdtv"
	default_resolution="480p"
	naming = "{{.Dbserie.Seriename}}/Season {{.DbserieEpisode.Season}}/{{.Dbserie.Seriename}} S{{printf \"%02s\" .DbserieEpisode.Season}}{{range .Episodes}}E{{printf \"%02d\" . }}{{end}} [{{.Source.Resolution}} {{.Source.Quality}} {{.Source.Codec}} {{.Source.Audio}}{{if eq .Source.Proper true}} proper{{end}}] ({{.Source.Tvdb}})"
	template_quality="SDSeries"
	template_scheduler="Default"
	metadata_language="en"
	metadata_source="tvdb"
	metadata_title_languages=["US","UK"]
	structure=true
	search_missing_incremental = 20
	search_upgrade_incremental = 20
		[[media.series.data]]
		template_path="en series"
		[[media.series.data_import]]
		template_path="en series import"
		[[media.series.lists]]
		name="EN" #Use unique names to match in db
		enabled=true
		add_found=false #Add Found movies if not in DB?
		template_list="SeriesEN" # Map to lists
		template_quality="SDSeries" # Map to qualities below	

		
```

## Group Naming Explanation

### Possible Fields
* Dbmovie - Type: database.Dbmovie
* Movie - Type: database.Movie
* Serie - Type: database.Serie
* Dbserie - Type: database.Dbserie
* DbserieEpisode - Type: database.DbserieEpisode
* Source - Type: ParseInfo
* TitleSource - Type: string
* EpisodeTitleSource - Type: string
* Identifier - Type: string
* Episodes - Type: []int

Types explaned at the bottom

## Groups Data Folders

Folder to scan for media

Parameters:
* template_path: Name of a path template to use

Example:
```
[[media.movies.data]]
template_path="movies"

OR

[[media.series.data]]
template_path="series"		
```


## Groups Data Import Folders

Folder to scan for new media to structure

Parameters:
* template_path: Name of a path template to use

Example:
```
[[media.movies.data_import]]
template_path="movies"

OR

[[media.series.data_import]]
template_path="series"		
```

## Groups Lists to Import

Feeds to scan for media to watch for

Parameters:
* name: Name of your list - keep unique!
* enabled: Is this configuration active?
* add_found: Do you want to add new media which you are currently not watching yet?
* template_list: List for this group - Map to List template name
* template_quality: Quality for this list - Map to quality template name
* template_scheduler: Scheduler for this list - Map to scheduler template name - can be left empty
* ignore_template_lists: If you use multiple lists you have to make sure the one media entry only belongs to one list - so please ignore all other lists - otherwise you may get some strange behaviour that a release will constantly be replaced since it belongs to multiple lists
* replace_template_lists: If you have lists with different qualities you might want to replace lower quality lists here - if a release in a lower quality is found the list will be changed

Example:
```
[[media.movies.lists]]
name="EN Movies" #Use unique names to match in db   - dont use same name for series and movies
enabled=true
add_found=false #Add Found movies if not in DB?
template_list="Movies" # Map to lists
template_quality="SD" # Map to qualities below
template_scheduler="Default" # Different Lists can have different Scheduler Configs but don't have to!
ignore_template_lists=[] # Map to name - if movie exists already in db in that list it will be skipped
replace_template_lists=["EN Watchlist"] # Map to name - if movie exists already in db it will be replaced with this Quality and listname

OR

[[media.series.lists]]
name="EN" #Use unique names to match in db
enabled=true
add_found=false #Add Found movies if not in DB?
template_list="SeriesEN" # Map to lists
template_quality="SDSeries" # Map to qualities below		
```


## Groups Notifications

Notify after download is added or release was structured

Parameters:
* template_notification: Notification for this group - Map to Notification template name
* event: The Name of the Event when this notification will be run - Possibilities: added_data, added_download
* title: The Title for Messages (if possible) Naming applies here
* message: The Text of the Message to send - Naming applies here

Example:
```
[[media.movies.notification]]
template_notification="pushover"
event="added_data" #added_download #added_list
title="New Movie added in {{.Configuration}}"
message="{{.Title}} - moved from {{.InputNotifier.SourcePath}} to {{.InputNotifier.Targetpath}}{{if .Replaced }} Replaced: {{ range .Replaced }},{{.}}{{end}}{{end}}"

OR

[[media.series.notification]]
template_notification="pushover"
event="added_data" #added_download #added_list
title="New Movie added in {{.Configuration}}"
message="{{.Title}} - moved from {{.InputNotifier.SourcePath}} to {{.InputNotifier.Targetpath}}{{if .Replaced }} Replaced: {{ range .Replaced }},{{.}}{{end}}{{end}}"
```

## Group Notification Naming Explanation

### Possible Fields for added_download
* Dbmovie - Type: database.Dbmovie
* Movie - Type: database.Movie
* Serie - Type: database.Serie
* Dbserie - Type: database.Dbserie
* DbserieEpisode - Type: database.DbserieEpisode
* ConfigEntry - Type: Group Parameters (object) - Entries from this config
* Quality - Type: Quality (string)
* SearchGroupType - Type: string //series, movies
* SearchActionType - Type: string //missing,upgrade,rss
* Nzb - Type: nzbwithprio  
* Serieepisode - Type: database.SerieEpisode
* Category - Type: string
* Target - Type: config.PathsConfig - Entries from this config
* Downloader - Type: config.DownloaderConfig - Entries from this config
* Targetfile - Type: string
* Time - Type: string

### Possible Fields for added_data
*  configEntry - Type: config.MediaTypeConfig - Entries from this config
* list - Type: config.MediaListsConfig - Entries from this config
* groupType - Type: string //series, movies
* rootpath - Type: string //1st level below input
* Structure.sourcepath - Type: config.PathsConfig - Entries from this config
* Structure.targetpath - Type: config.PathsConfig - Entries from this config
* inputNotifier.Targetpath - Type: string
* inputNotifier.SourcePath - Type: string
* Title - Type: string
* Season - Type: string
* Episode - Type: string
* Identifier - Type: string
* Series - Type: string
* EpisodeTitle - Type: string
* Tvdb - Type: string
* Year - Type: string
* Imdb - Type: string
* Configuration - Type: string
* Replaced - Type: []string
* ReplacedPrefix - Type: string
* Dbmovie - Type: database.Dbmovie
* Dbserie - Type: database.Dbserie
* DbserieEpisode - Type: database.DbserieEpisode
* Source - Type: ParseInfo
* Time - Type: string

## Naming Examples
* {{.Title}}	Renders the “Title”-field
* {{.Dbmovie.Title}}	Renders the “Title”-field of the dbmovie
* {{.Dbserie.Seriename}}	Renders the “Seriename”-field of the dbseries
* {{if eq .Source.Proper true}} {{else}} {{end}}	Defines an if-Statement (Conditon) - you can skip the else
* {{if .Movie.Missing}} {{else}} {{end}}	Defines an if-Statement (has Data)
* {{range .Todos}} {{.}} {{end}}    Starts a loop
* {{printf \"%02s\" .DbserieEpisode.Season}}    Uses the function "printf" to prefix the Season Field with a "0" (%2) until the length of 2 (s) marks a string (yes the season is a string the episode not)
* {{printf \"%02d\" .DbserieEpisode.Episode}}    Uses the function "printf" to prefix the Episode Field with a "0" (%2) until the length of 2 (d) marks a integer (yes the season is a string the episode not)

Additional functions available: html (htmlencode), urlquery (urlencode), not, or, and, len
More examples in the golang documentation: https://pkg.go.dev/text/template
Good Comparison with python: https://siongui.github.io/2015/02/21/python-jinja2-vs-go-html-template-1/

Multiple Blanks for example due to empty fields will be removed - also Empty Brackets

## Fields for Types in Notifications and Naming

### Type: nzbwithprio:
* Prio - Type: int
* Indexer - Type: string
* ParseInfo - Type: ParseInfo
* NZB - Type: newznab.NZB
* Nzbmovie - Type: database.Movie
* Nzbepisode - Type: database.SerieEpisode

### Type: newznab.NZB: 
* ID - Type: string
* Title - Type: string
* Description - Type: string
* Size - Type: int64
* AirDate - Type: time.Time
* PubDate - Type: time.Time
* UsenetDate - Type: time.Time
* NumGrabs - Type: int
* SourceEndpoint - Type: string
* SourceAPIKey - Type: string
* Category - Type: []string
* Info - Type: string
* Genre - Type: string
* Resolution - Type: string
* TVDBID - Type: string
* Season - Type: string
* Episode - Type: string
* TVTitle - Type: string
* Rating - Type: int
* IMDBID - Type: string
* IMDBTitle - Type: string
* IMDBYear - Type: int
* IMDBScore - Type: float32
* CoverURL - Type: string
* Seeders - Type: int
* Peers - Type: int
* InfoHash - Type: string
* DownloadURL - Type: string
* IsTorrent - Type: bool

### Type: database.Dbmovies: 
* Title - Type: string
* ReleaseDate - Type: sql.NullTime
* Year - Type: int
* Adult - Type: bool
* Budget - Type: int
* Genres - Type: string
* OriginalLanguage - Type: string
* OriginalTitle - Type: string
* Overview - Type: string
* Popularity - Type: float32
* Revenue - Type: int
* Runtime - Type: int
* SpokenLanguages - Type: string
* Status - Type: string
* Tagline - Type: string
* VoteAverage - Type: float32
* VoteCount - Type: int
* TraktID - Type: int
* MoviedbID - Type: int
* ImdbID - Type: string
* FreebaseMID - Type: string
* FreebaseID - Type: string
* FacebookID - Type: string
* InstagramID - Type: string
* TwitterID - Type: string
* URL - Type: string
* Backdrop - Type: string
* Poster - Type: string
* Slug - Type: string	

### Type: database.Dbseries:
* Seriename - Type: string
* Aliases - Type: string
* Season - Type: string
* Status - Type: string
* Firstaired - Type: string
* Network - Type: string
* Runtime - Type: string
* Language - Type: string
* Genre - Type: string
* Overview - Type: string
* Rating - Type: string
* Siterating - Type: string
* SiteratingCount - Type: string
* Slug - Type: string
* TraktID - Type: int
* ImdbID - Type: string
* ThetvdbID - Type: int
* FreebaseMID - Type: string
* FreebaseID - Type: string
* TvrageID - Type: int
* Facebook - Type: string
* Instagram - Type: string
* Twitter - Type: string
* Banner - Type: string
* Poster - Type: string
* Fanart - Type: string
* Identifiedby - Type: string
	

### Type: database.DbserieEpisode:
* Episode - Type: string
* Season - Type: string
* Identifier - Type: string
* Title - Type: string
* FirstAired - Type: sql.NullTime
* Overview - Type: string
* Poster - Type: string
* DbserieID - Type: uint


### Type: ParseInfo:
* File - Type: string
* Title - Type: string
* Season - Type: int
* Episode - Type: int
* SeasonStr - Type: string
* EpisodeStr - Type: string
* Year - Type: int
* Resolution - Type: string
* ResolutionID - Type: uint
* Quality - Type: string
* QualityID - Type: uint
* Codec - Type: string
* CodecID - Type: uint
* Audio - Type: string
* AudioID - Type: uint
* Priority - Type: int
* Identifier - Type: string
* Date - Type: string
* Extended - Type: bool
* Proper - Type: bool
* Repack - Type: bool
* Container - Type: string
* Language - Type: string
* Imdb - Type: string
* Tvdb - Type: string
* QualitySet - Type: string
* Prio_audio - Type: int
* Prio_codec - Type: int
* Prio_resolution - Type: int
* Prio_quality - Type: int
* Languages - Type: []string
* Runtime - Type: int