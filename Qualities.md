# Quality Types

General Parameters - all required!:
* Name: Name of Template

## Quality

A Quality definition with a list of which indexers to query and which downloader/regex template to use.
This template has Sub Templates - look below for their documentation

Parameters:
* wanted_resolution: Array of resultions wanted - will we used for searches and imports - if skipped or empty all is allowed
* wanted_quality: Array of qualities wanted - will we used for searches and imports - if skipped or empty all is allowed
* wanted_codec: Array of codecs wanted - will we used for searches and imports - if skipped or empty all is allowed - i advice to leave it empty and allow all codecs - otherwise a lot of releases will be skipped
* wanted_audio: Array of audios wanted - will we used for searches and imports - if skipped or empty all is allowed - i advice to leave it empty and allow all codecs - otherwise a lot of releases will be skipped
* cutoff_quality: Quality when we will stop looking for upgrades - also provide cutoff_resolution
* cutoff_resolution: Resolution when we will stop looking for upgrades - also provide cutoff_quality
* exclude_year_from_title_search: By default in text searches we will add the year to the search - can be disabled here
* backup_search_for_title: Do we want to also search for a release by text? Only will be done if no acceptable release with id search was found
* backup_search_for_alternate_title: Do we want to also search for a release by alternate text? Only will be done if no acceptable release with id search and text search was found
* check_title: Do we want to check the found releases for the wanted title? I suggest Yes.
* check_year: Do we want to check the found releases for the wanted year? I suggest Yes.
* check_year1: Do we want to check the found releases for the wanted year (allow +-1 Year)? I suggest Maybe.
* check_until_first_found: If we set this to true after a release on the first indexer was found the others won't be queried any more (Indexers will be queried in order so you can define a priority order)
* title_strip_suffix_for_search: Array of strings to Remove from the end of the Release Title - applies to title searches and title checks
* title_strip_prefix_for_search: Array of strings to Remove from the start of the Release Title - applies to title searches and title checks

```
[[quality]]
name="HD"
wanted_resolution=['480p','720p','1080p']
wanted_quality=['hdtv','webdl','webrip','dvdrip','bluray']
wanted_codec=['h264','h265']
wanted_audio=['mp3','ac3']
cutoff_quality = 'bluray'
cutoff_resolution = '720p'
exclude_year_from_title_search=true
backup_search_for_title=true
backup_search_for_alternate_title=true
check_title=true
check_year=true
check_year1=true
check_until_first_found=false
title_strip_suffix_for_search=[" dc", "repack", "unrated", "directors cut", "THEATRICAL"]
title_strip_prefix_for_search=["Uploader.presents", "Uploader presents"]
		
	[[quality.reorder]]
	type="resolution"
	name="1080p"
	new_priority=5400
	[[quality.reorder]]
	type="position"
	name="quality"
	new_priority=11
	[[quality.reorder]]
	type="combined_res_qual"
	name="480p,bluray"
	new_priority=110000000
	[[quality.indexers]]
	template_indexer="nzbgeek" 
	template_downloader="en"
	template_regex="en"
	template_path_nzb="en movies nzb"
	category_dowloader="Movies"
	additional_query_params="&extended=1&maxsize=6291456000"
	skip_empty_size=true
	history_check_title=true
	categories_indexer="2030,2035,2040,2045"
```

## Quality Reorder

General advise:

Check /api/quality/'name'/'config' Api Endpoint for your effective priorities

Look into schema/db/000001_initialize.up.sql at the end for qualities their names and default priorities

Some options here:

### Reorder Single Quality

Assigns a new priority to a type and name

Parameters:
* type: Type of Quality - one of "quality, resolution, codec, audio"
* name: Name of Quality - check db or sql file for possibilities
* new_priority: New Priority to set for this entry

Example:
```
        [[quality.reorder]]
	type="resolution"
	name="1080p"
	new_priority=5400
```

### Reorder Quality Group

Assigns a new priority to a list of names of a type - multiplies the current priorities with the wanted number

Parameters:
* type: Static: position
* name: Name of Quality to modify - check db or sql file for possibilities
* new_priority: Multiplier for the whole category - all priorities will be multiplied by this number

Example:
```
        [[quality.reorder]]
	type="position"
	name="1080p"
	new_priority=5400
```

### Reorder Quality Combination

Assigns a new priority to a combination of resolution and quality

Parameters:
* type: Static: combined_res_qual
* name: Name of Resolution and Quality to modify seperated by a comma - check db or sql file for possibilities
* new_priority: Priority of the combination - all priorities will be multiplied by this number

Example:
```
        [[quality.reorder]]
	type="combined_res_qual"
	name="480p,bluray"
	new_priority=110000000
```

## Quality Indexers

A list of indexers to query for this quality template - Indexers will be queried in order.

Parameters:
* template_indexer: Name of the indexer template to use
* template_downloader: Name of the downloader template to use - make sure to use the correct downloader type - no torrent downloader for nzbs
* template_regex: Name of the regex template to use
* template_path_nzb: Name of the path template to use for drone downloader (also applies to torrents)
* category_dowloader: Category for the downloader - if a drone downloader is used a subfolder will be used
* additional_query_params: Possibility to filter the indexer a bit more - will be added to the api url
* skip_empty_size: Skip releases without a size information?
* history_check_title: Default: System will check if the download url was already downloaded - if this is set to true we will also check for the name of the release - may be helpful if you use multiple indexers
* categories_indexer: Comma Separated list of categories to search

```
[[quality.indexers]]
	template_indexer="nzbgeek"	- 
	template_downloader="en"
	template_regex="en"
	template_path_nzb="en movies nzb"
	category_dowloader="Movies"
	additional_query_params="&extended=1&maxsize=6291456000"
	skip_empty_size=true
	history_check_title=true
	categories_indexer="2030,2035,2040,2045"
```