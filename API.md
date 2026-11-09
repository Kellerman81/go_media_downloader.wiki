# API Examples

To make it easier all API Calls here are listed with IP 192.168.1.10 Port 9090 and APIKEY mysecure - you have to replace all 3 with your values

For a complete list of API Calls open the following in the browser:

http://192.168.1.10:9090/swagger/index.html

The [API Reference](#api-reference) at the end of this page lists every endpoint with its parameters.

Here some API examples. - All Scripting Examples are Powershell examples

## Starting Jobs on request

Jobname can be one of:
data, datafull, structure, checkmissing, checkmissingflag, checkreachedflag, feeds, rss, searchmissinginc, searchupgradeinc, searchmissingfull, searchupgradefull, searchmissinginctitle, searchupgradeinctitle, searchmissingfulltitle, searchupgradefulltitle

http://192.168.1.10:9090/api/movies/job/'jobname'?apikey=mysecure
http://192.168.1.10:9090/api/series/job/'jobname'?apikey=mysecure

## Refresh Metadata

http://192.168.1.10:9090/api/movies/all/refresh?apikey=mysecure   -   Refresh 100 Movie Metadata
http://192.168.1.10:9090/api/movies/all/refreshall?apikey=mysecure   -   Refresh all Movie Metadata
http://192.168.1.10:9090/api/movies/all/refresh/:id?apikey=mysecure   -   Refresh specific Movie Metadata
http://192.168.1.10:9090/api/series/all/refresh?apikey=mysecure   -   Refresh 20 Series Metadata
http://192.168.1.10:9090/api/series/all/refreshall?apikey=mysecure   -   Refresh all Series Metadata
http://192.168.1.10:9090/api/series/all/refresh/:id?apikey=mysecure   -   Refresh specific Serie Metadata

## Clear DB Table

For table names take a look at the database

http://192.168.1.10:9090/api/db/clear/'tablename'?apikey=mysecure   -  Method: Delete!

## List Unmatched media in your library

http://192.168.1.10:9090/api/movies/unmatched?apikey=mysecure
http://192.168.1.10:9090/api/series/unmatched?apikey=mysecure

## Search for releases for a specific Movie/Episode

http://192.168.1.10:9090/api/movies/search/id/:id?apikey=mysecure   -   Search and download best available release
http://192.168.1.10:9090/api/movies/search/list/:id?apikey=mysecure   -   Only list accepted and rejected releases

http://192.168.1.10:9090/api/series/search/id/:id?apikey=mysecure   -   Search and dl episode by series list id (search complete series including Season 0/Specials) (Searches for missing and upgrades!)
http://192.168.1.10:9090/api/series/search/id/:id/:season?apikey=mysecure   -   Search and dl episode by series list id (search complete series season) (Searches for missing and upgrades!)
http://192.168.1.10:9090/api/series/episodes/search/id/:id?apikey=mysecure   -   Search and dl episode by episode list id (search single episode) (Searches for missing and upgrades!)

## Rebuild IMDB Cache

http://192.168.1.10:9090/api/fillimdb?apikey=mysecure

## Database Maintenance

http://192.168.1.10:9090/api/db/vacuum?apikey=mysecure   -   Vacuum Database (make smaller)
http://192.168.1.10:9090/api/db/backup?apikey=mysecure   -   Backup Database into Backup folder
http://192.168.1.10:9090/api/db/integrity?apikey=mysecure   -   Test Database Integrity

## Check Scheduled Jobs

```Powershell
(Invoke-RestMethod -Uri "http://192.168.1.10:9090/api/scheduler/list?apikey=mysecure" -Method get) | select jobname, ScheduleString, LastRun, NextRun | sort jobname
```

## Check current Job queue

```Powershell
(Invoke-RestMethod -Uri "http://192.168.1.10:9090/api/queue?apikey=mysecure" -Method get) | select Queue, Name, Started | Sort Queue, Started   
```

History: 
```Powershell
(Invoke-RestMethod -Uri "http://192.168.1.10:9090/api/queue/history?apikey=mysecure" -Method get) | select @{n='Name';exp={$_.JobType+"_"+$_.JobCategory+"_"+$_.JobGroup}}, @{n='started';exp={$_.started.Time}}, @{n='Runtime';exp={NEW-TIMESPAN –Start $_.started.Time -End $_.ended.Time}} | sort started
```

## Test Naming for Structure

for cfg_Media use movie_'groupname' or serie_'groupname'

for grouptype use movie or series

```Powershell
$json = '{
  "cfg_Media": "movie_EN",
  "filePath": "/movies/some movie/some movie.avi",
  "grouptype": "movie",
  "movieid": 11278
}'

Invoke-RestMethod -Uri "http://192.168.1.10:9090/api/naming?apikey=mysecure" -Method post -Body $json

$json = '{
  "cfg_Media": "serie_EN",
  "filePath": "/series/2 Broke Girls/Season 1/2 Broke Girls - S01E19 - And the Spring Break.mkv",
  "grouptype": "series",
  "serieid": 169
}'

Invoke-RestMethod -Uri "http://192.168.1.10:9090/api/naming?apikey=mysecure" -Method post -Body $json | fl
```

## Test Parsing of files or strings

* name: String to parse
* path: File to parse
* typ: series or movie
* year: true/false is a year in the title
* config: Name of the group it belongs to
* quality: Name of the quality to use for parsing

```Powershell
$body = @{
    "name" = "series - S01E01 - title - 480P DVDRIP XVID - proper"
    "typ" = "series"
    "year" = $false
    "config" = "EN"
    "quality" = "SD"
}
$a = Invoke-RestMethod -Uri "http://192.168.1.10:9090/api/parse/string?apikey=mysecure" -Method post -Body ($body | ConvertTo-Json) #Parses a string (for testing)

$body = @{
    "path" = "/media/serie - S01E01 - title - 480P DVDRIP XVID.mp4"
    "typ" = "series"
    "year" = $false
    "config" = "EN"
    "quality" = "SD"
}
$a = Invoke-RestMethod -Uri "http://192.168.1.10:9090/api/parse/file?apikey=mysecure" -Method post -Body ($body | ConvertTo-Json) #Parses a file (for testing)
```

## Manually Structure a folder

* folder: The Root folder where the media file is in
* sourcepathtemplate: Name of the template of the source path
* targetpathtemplate: Name of the template of the target path
* grouptype: movie or series
* configentry: Name of the group it belongs to
* disableruntimecheck: true/false  - Disable Runtime Check if enabled
* Disabledeletewronglanguage: true/false   -  Disable delete wrong language (doesn't allow a wrong language import!)
* forceid: Id of Movie or episode to skip the parsing

```Powershell
$json = '{
  "folder": "/toimport/some video.XviD",
  "sourcepathtemplate": "en movies import",
  "grouptype": "movie",
  "targetpathtemplate": "en movies",
  "configentry": "EN",
  "disableruntimecheck": true,
  "disabledisallowed": false,
  "forceid": 0
}'

Invoke-RestMethod -Uri "http://192.168.1.10:9090/api/structure?apikey=mysecure" -Method post -Body $json | fl
```

## Update Qualities to use regex

```Powershell
$a = Invoke-RestMethod -Uri "http://192.168.1.10:9090/api/quality?apikey=mysecure" -Method get
$a | foreach {
    $_.UseRegex = $true
    Invoke-RestMethod -Uri "http://192.168.1.10:9090/api/quality?apikey=mysecure" -Method post  -Body ($_ | ConvertTo-Json)
}
```

## API Reference

Generated from `docs/swagger.json` (the same data as `/swagger/index.html`). All endpoints need the API key: add `?apikey=<webapikey>` to the URL - except the endpoints marked **[Web only]** (section [web-only](#web-only-endpoints)): the web interface uses them with its login session and CSRF token, and they do not accept the API key.

**Sections:**

- [all](#all-endpoints)
- movies: [data](#movies--data-endpoints) · [search](#movies--search-endpoints) · [jobs](#movies--jobs-endpoints)
- series: [data](#series--data-endpoints) · [episodes](#series--episodes-endpoints) · [search](#series--search-endpoints) · [jobs](#series--jobs-endpoints)
- music: [data](#music--data-endpoints) · [artists](#music--artists-endpoints) · [search](#music--search-endpoints) · [jobs](#music--jobs-endpoints) · [tags](#music--tags-endpoints)
- books: [data](#books--data-endpoints) · [search](#books--search-endpoints) · [jobs](#books--jobs-endpoints)
- audiobooks: [data](#audiobooks--data-endpoints) · [search](#audiobooks--search-endpoints) · [jobs](#audiobooks--jobs-endpoints) · [tags](#audiobooks--tags-endpoints)
- [queue](#queue-endpoints)
- [scheduler](#scheduler-endpoints)
- [config](#config-endpoints)
- [quality](#quality-endpoints)
- [cache](#cache-endpoints)
- [database](#database-endpoints)
- [organize](#organize-endpoints)
- [parse](#parse-endpoints)
- [trakt](#trakt-endpoints)
- [statistics](#statistics-endpoints)
- [web-only](#web-only-endpoints)

### all endpoints

Jobs for every media group at once: list imports, library scans and searches.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/all/data` | Scan all library folders |
| GET | `/api/all/feeds` | Import all lists of every media group |
| GET | `/api/all/search/missing/full` | Search all missing items (full) |
| GET | `/api/all/search/missing/inc` | Search missing items (incremental) |
| GET | `/api/all/search/rss` | RSS search for every media group |
| GET | `/api/all/search/upgrade/full` | Search all upgrades (full) |
| GET | `/api/all/search/upgrade/inc` | Search upgrades (incremental) |

#### `GET /api/all/data`

Runs the data scan for every media group: scans the library paths for new, changed and removed files and updates the file tables. The request waits until all scans are finished and then returns ok.

Responses: `200` Jobs queued for every media group (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/all/feeds`

Runs the feeds job for every list of every configured media group: new entries from IMDB, Trakt, TMDB, RSS and the other list types are added to the database. The request waits until all imports are finished and then returns ok.

Responses: `200` Jobs queued for every media group (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/all/search/missing/full`

Searches the indexers for every missing item of every media group and downloads accepted releases. Can take a long time and use many indexer calls. The request waits until finished and then returns ok.

Responses: `200` Jobs queued for every media group (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/all/search/missing/inc`

Searches the indexers for the missing items of every media group that were not searched recently (incremental batch) and downloads accepted releases. The request waits until finished and then returns ok.

Responses: `200` Jobs queued for every media group (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/all/search/rss`

Reads the RSS feeds of the indexers of every media group and downloads accepted releases for missing items and upgrades. The request waits until all searches are finished and then returns ok.

Responses: `200` Jobs queued for every media group (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/all/search/upgrade/full`

Searches the indexers for better releases of every item below its quality cutoff, in every media group, and downloads accepted upgrades. Can take a long time. The request waits until finished and then returns ok.

Responses: `200` Jobs queued for every media group (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/all/search/upgrade/inc`

Searches the indexers for better releases of items below their quality cutoff that were not searched recently (incremental batch), in every media group. The request waits until finished and then returns ok.

Responses: `200` Jobs queued for every media group (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

### movies · data endpoints

Movie metadata (dbmovies) and list entries (movies): list, add or update, delete, unmatched files, metadata lookup.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/movies` | List movies (metadata) |
| POST | `/api/movies` | Add or update movie metadata |
| POST | `/api/movies/list` | Add or update a movie list entry |
| DELETE | `/api/movies/list/{id}` | Remove a movie from a list |
| GET | `/api/movies/list/{name}` | List the movies of a list |
| GET | `/api/movies/metadata/{imdb}` | Look up movie metadata |
| GET | `/api/movies/unmatched` | List unmatched movie files |
| DELETE | `/api/movies/{id}` | Delete a movie everywhere |

#### `GET /api/movies`

Returns the movies of the dbmovies table - one row per movie with its metadata, independent of lists - paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Rows per page; without it all rows are returned |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.Dbmovie}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "Adult": true,
      "Backdrop": "string",
      "Budget": 0,
      "CreatedAt": "string",
      "FacebookID": "string",
      "FreebaseID": "string",
      "FreebaseMID": "string",
      "Genres": "string",
      "...": "24 more fields"
    }
  ],
  "total": 1250
}
```

</details>

#### `POST /api/movies`

Inserts the dbmovies row when its id is 0 or unknown, otherwise updates it. Returns the number of affected rows.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `movie` | body | database.Dbmovie | yes | Movie metadata row (dbmovies); an ID that does not exist yet creates a new row |

Responses: `200` ID of the new row, or the number of updated rows (api.Jsoncount); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": 1
}
```

</details>

#### `POST /api/movies/list`

Inserts the movies (list entry) row when its id is 0 or unknown, otherwise updates it (missing, list, quality profile, blacklisted, ...). Returns the number of affected rows.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `movie` | body | database.Movie | yes | Movie list entry (movies table); an ID that does not exist yet creates a new row |

Responses: `200` ID of the new row, or the number of updated rows (api.Jsoncount); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": 1
}
```

</details>

#### `DELETE /api/movies/list/{id}`

Deletes one list entry (movies table). The movie's metadata and its entries in other lists stay. Files on disk are not touched.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | movies (list entry) ID |

Responses: `200` Finished (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/movies/list/{name}`

Returns the entries of one list (movies table joined with dbmovies): missing flag, quality profile, reached quality, blacklisted and the movie metadata, paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | List Name: ex. EN |
| `limit` | query | integer | no | Rows per page; without it all rows are returned |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.ResultMovies}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "Adult": true,
      "Backdrop": "string",
      "Blacklisted": true,
      "Budget": 0,
      "CreatedAt": "string",
      "DbmovieID": 0,
      "FacebookID": "string",
      "FreebaseID": "string",
      "...": "32 more fields"
    }
  ],
  "total": 1250
}
```

</details>

#### `GET /api/movies/metadata/{imdb}`

Fetches the metadata of a movie by IMDB ID from all configured sources, or only from the given provider, and returns it. update=1 also saves it to dbmovies.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `imdb` | path | string | yes | imdb id: ex. tt123456 |
| `provider` | query | string | no | Use only this provider: imdb, tmdb, omdb or trakt; without it all configured providers are combined |

Responses: `200` Movie metadata from the configured providers (not saved) (api.Jsondata{data=database.Dbmovie}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": {
    "Adult": true,
    "Backdrop": "string",
    "Budget": 0,
    "CreatedAt": "string",
    "FacebookID": "string",
    "FreebaseID": "string",
    "FreebaseMID": "string",
    "Genres": "string",
    "...": "24 more fields"
  }
}
```

</details>

#### `GET /api/movies/unmatched`

Returns the movie files the organizer could not match to a movie (movie_file_unmatcheds), paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Rows per page; without it all rows are returned |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.MovieFileUnmatched}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "CreatedAt": "string",
      "Filepath": "string",
      "ID": 0,
      "LastChecked": "string",
      "Listname": "string",
      "ParsedData": "string",
      "UpdatedAt": "string"
    }
  ],
  "total": 1250
}
```

</details>

#### `DELETE /api/movies/{id}`

Deletes a movie's metadata row (dbmovies) and its entries in all lists. Files on disk are not touched.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | ID of the movie in the dbmovies table |

Responses: `200` Finished (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

### movies · search endpoints

Search the indexers for one movie or a whole group, preview results, download a release, clear search history.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/movies/rss/search/list/{group}` | Preview the RSS search of a movie group |
| POST | `/api/movies/search/download/{id}` | Download a chosen release for a movie |
| GET | `/api/movies/search/history/clear/{name}` | Clear the download history of a group or list |
| GET | `/api/movies/search/history/clearid/{id}` | Clear the download history of a movie |
| GET | `/api/movies/search/id/{id}` | Search a movie and download |
| GET | `/api/movies/search/list/{id}` | Search a movie and show the results |

#### `GET /api/movies/rss/search/list/{group}`

Reads the indexers' RSS feeds for one movie media group and returns the accepted and denied releases. Nothing is downloaded.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `group` | path | string | yes | Media group name without type prefix, e.g. EN |

Responses: `200` Releases the indexers returned, split into accepted and denied with the reason (api.Jsonresults); `204` Nothing Done - no media group or nothing to search (no body); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` failed with <search error> (plain JSON string) (string)

<details><summary>Example response</summary>

```json
{
  "accepted": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ],
  "denied": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ]
}
```

</details>

#### `POST /api/movies/search/download/{id}`

Sends the given release (e.g. one from /search/list) for the list entry to the download client of the indexer's quality profile entry.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `nzb` | body | apiexternal_v2.Nzbwithprio | yes | Nzb: Req. Title, Indexer, imdbid, downloadurl, parseinfo |
| `id` | path | integer | yes | ID of the list entry in the movies table |
| `indexer` | query | string | yes | Indexer config name the release came from |

Responses: `200` Queued as a background job (api.Jsonstarted); `204` Nothing Done - no media group or nothing to search (no body); `400` Invalid id or body, or IDs do not match (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Movie not found (api.Jsonnotfound); `500` Download failed (api.Jsonerror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/movies/search/history/clear/{name}`

Queues deleting the download history of a movie media group (or of one of its lists), so its releases can be downloaded again. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media group name, or the name of one of its lists (the whole group is processed) |

Responses: `200` Queued as a background job (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group or list not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/movies/search/history/clearid/{id}`

Deletes all download history rows of one list entry, so its releases can be downloaded again. Returns the number of deleted rows.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes | movies (list entry) ID |

Responses: `200` Number of deleted history rows (api.Jsoncount); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": 1
}
```

</details>

#### `GET /api/movies/search/id/{id}`

Queues a search of the indexers for one list entry (missing or upgrade, by ID and title) and downloads the best accepted release. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | movies (list entry) ID |

Responses: `200` Queued as a background job (api.Jsonstarted); `204` Nothing Done - no media group or nothing to search (no body); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Movie not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/movies/search/list/{id}`

Searches the indexers for one list entry and waits for the result: returns the accepted and denied releases with the reasons. download=true also downloads the best accepted release.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | movies (list entry) ID |
| `searchByTitle` | query | string | no | true: also search by title, not only by IMDB ID |
| `download` | query | boolean | no | true: download the best accepted release |

Responses: `200` Releases the indexers returned, split into accepted and denied with the reason (api.Jsonresults); `204` Nothing Done - no media group or nothing to search (no body); `400` Invalid id (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` failed with <search error> (plain JSON string) (string)

<details><summary>Example response</summary>

```json
{
  "accepted": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ],
  "denied": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ]
}
```

</details>

### movies · jobs endpoints

Start jobs for one or all movie groups and refresh movie metadata.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/movies/all/refresh` | Refresh movie metadata (incremental) |
| GET | `/api/movies/all/refreshall` | Refresh the metadata of all movies |
| GET | `/api/movies/job/{job}` | Start a job for all movie groups |
| GET | `/api/movies/job/{job}/{name}` | Start a job for one movie group |
| GET | `/api/movies/refresh/{id}` | Refresh the metadata of one movie |

#### `GET /api/movies/all/refresh`

Queues a metadata refresh of the 100 least recently updated movies of each movie media group. Returns immediately; the work runs in the job queue.

Responses: `200` Queued as a background job; 'Nothing Done' when no configuration started it (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/movies/all/refreshall`

Queues a metadata refresh of every movie in the lists of all movie media groups. Returns immediately; the work runs in the job queue.

Responses: `200` Queued as a background job; 'Nothing Done' when no configuration started it (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/movies/job/{job}`

Queues the given job for every movie media group (list jobs like feeds once per enabled list) and returns how many were started. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `job` | path | string | yes | Job to start, one of: rss, data, datafull, checkmissing, checkmissingflag, checkreachedflag, structure, searchmissingfull, searchmissinginc, searchupgradefull, searchupgradeinc, searchmissingfulltitle, searchmissinginctitle, searchupgradefulltitle, searchupgradeinctitle, clearhistory, feeds, refresh, refreshinc |

Responses: `200` 'Job <job> started', or 'Nothing Done' (api.Jsonjobstarted); `400` Job is not allowed for this media type (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Job searchmissinginc started"
}
```

</details>

#### `GET /api/movies/job/{job}/{name}`

Queues the given job for one movie media group (list jobs like feeds once per enabled list) and returns how many were started. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `job` | path | string | yes | Job to start, one of: rss, data, datafull, checkmissing, checkmissingflag, checkreachedflag, structure, searchmissingfull, searchmissinginc, searchupgradefull, searchupgradeinc, searchmissingfulltitle, searchmissinginctitle, searchupgradefulltitle, searchupgradeinctitle, clearhistory, feeds, refresh, refreshinc |
| `name` | path | string | yes | Media group name without type prefix, e.g. EN |

Responses: `200` 'Job <job> started', or 'Nothing Done' (api.Jsonjobstarted); `400` Job is not allowed for this media type (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Job searchmissinginc started"
}
```

</details>

#### `GET /api/movies/refresh/{id}`

Queues a metadata refresh of one movie from the configured sources. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | ID of the movie in the dbmovies table |

Responses: `200` Queued as a background job (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No media group has this entry (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

### series · data endpoints

Series metadata (dbseries) and list entries (series): list, add or update, delete, unmatched files, metadata lookup.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/series` | List series (metadata) |
| POST | `/api/series` | Add or update series metadata |
| POST | `/api/series/list` | Add or update a series list entry |
| DELETE | `/api/series/list/{id}` | Remove a series from a list |
| GET | `/api/series/list/{name}` | List the series of a list |
| GET | `/api/series/metadata/{tvdb}` | Look up series metadata |
| GET | `/api/series/unmatched` | List unmatched episode files |
| DELETE | `/api/series/{id}` | Delete a series everywhere |

#### `GET /api/series`

Returns the series of the dbseries table - one row per series with its metadata, independent of lists - paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Rows per page; without it all rows are returned |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.Dbserie}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "Banner": "string",
      "CreatedAt": "string",
      "Facebook": "string",
      "Fanart": "string",
      "Firstaired": "string",
      "FreebaseID": "string",
      "FreebaseMID": "string",
      "Genre": "string",
      "...": "21 more fields"
    }
  ],
  "total": 1250
}
```

</details>

#### `POST /api/series`

Inserts the dbseries row when its id is 0 or unknown, otherwise updates it. Returns the number of affected rows.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `series` | body | database.Dbserie | yes | Series metadata row (dbseries); an ID that does not exist yet creates a new row |

Responses: `200` ID of the new row, or the number of updated rows (api.Jsoncount); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": 1
}
```

</details>

#### `POST /api/series/list`

Inserts the series (list entry) row when its id is 0 or unknown, otherwise updates it. Returns the number of affected rows.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `series` | body | database.Serie | yes | Series list entry (series table); an ID that does not exist yet creates a new row |

Responses: `200` ID of the new row, or the number of updated rows (api.Jsoncount); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": 1
}
```

</details>

#### `DELETE /api/series/list/{id}`

Deletes one list entry (series table) with its episode, history and file rows. The series metadata and other lists stay. Files on disk are not touched.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | Series list entry ID (series.id) |

Responses: `200` Finished (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/series/list/{name}`

Returns the entries of one list (series table joined with dbseries), paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Name of the list (case-insensitive), as configured in the media group |
| `limit` | query | integer | no | Rows per page; without it all rows are returned |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.ResultSeries}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "Aliases": "string",
      "Banner": "string",
      "CreatedAt": "string",
      "DbserieID": 0,
      "Facebook": "string",
      "Fanart": "string",
      "Firstaired": "string",
      "FreebaseID": "string",
      "...": "25 more fields"
    }
  ],
  "total": 1250
}
```

</details>

#### `GET /api/series/metadata/{tvdb}`

Fetches the metadata of a series by TVDB ID from TVDB, or from the given provider, and returns it. update=1 also saves it to dbseries.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `tvdb` | path | integer | yes | TheTVDB ID of the series |
| `provider` | query | string | no | Provider: tvdb (default), tmdb, trakt |
| `update` | query | string | no | Save to DB: 1 |

Responses: `200` Series metadata from the configured providers (not saved) (api.Jsondata{data=database.Dbserie}); `400` invalid tvdb id (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": {
    "Banner": "string",
    "CreatedAt": "string",
    "Facebook": "string",
    "Fanart": "string",
    "Firstaired": "string",
    "FreebaseID": "string",
    "FreebaseMID": "string",
    "Genre": "string",
    "...": "21 more fields"
  }
}
```

</details>

#### `GET /api/series/unmatched`

Returns the episode files the organizer could not match (serie_file_unmatcheds), paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Rows per page; without it all rows are returned |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.SerieFileUnmatched}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "CreatedAt": "string",
      "Filepath": "string",
      "ID": 0,
      "LastChecked": "string",
      "Listname": "string",
      "ParsedData": "string",
      "UpdatedAt": "string"
    }
  ],
  "total": 1250
}
```

</details>

#### `DELETE /api/series/{id}`

Deletes a series' metadata (dbseries), its episodes, its entries in all lists and their history and file rows. Files on disk are not touched.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | ID of the series in the dbseries table |

Responses: `200` Finished (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

### series · episodes endpoints

Episodes: metadata (dbserie_episodes) and list entries (serie_episodes) - list, add or update, delete.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/series/episodes` | List episodes (metadata) |
| POST | `/api/series/episodes` | Add or update episode metadata |
| POST | `/api/series/episodes/list` | Add or update an episode list entry |
| DELETE | `/api/series/episodes/list/{id}` | Remove an episode from a list entry |
| GET | `/api/series/episodes/list/{id}` | List the episodes of a series list entry |
| DELETE | `/api/series/episodes/{id}` | Delete an episode everywhere |
| GET | `/api/series/episodes/{id}` | List the episodes of a series (metadata) |

#### `GET /api/series/episodes`

Returns the episodes of the dbserie_episodes table (metadata of all series), paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Rows per page; without it all rows are returned |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.DbserieEpisode}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "AbsoluteEpisode": 0,
      "CreatedAt": "string",
      "DbserieID": 0,
      "Episode": "string",
      "ID": 0,
      "Identifier": "string",
      "Overview": "string",
      "Poster": "string",
      "...": "7 more fields"
    }
  ],
  "total": 1250
}
```

</details>

#### `POST /api/series/episodes`

Inserts the dbserie_episodes row when its id is 0 or unknown, otherwise updates it. Returns the number of affected rows.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `episode` | body | database.DbserieEpisode | yes | Episode metadata row (dbserie_episodes); an ID that does not exist yet creates a new row |

Responses: `200` ID of the new row, or the number of updated rows (api.Jsoncount); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": 1
}
```

</details>

#### `POST /api/series/episodes/list`

Inserts the serie_episodes row when its id is 0 or unknown, otherwise updates it (missing, quality profile, blacklisted, ...). Returns the number of affected rows.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `episode` | body | database.SerieEpisode | yes | Episode list entry (serie_episodes); an ID that does not exist yet creates a new row |

Responses: `200` ID of the new row, or the number of updated rows (api.Jsoncount); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": 1
}
```

</details>

#### `DELETE /api/series/episodes/list/{id}`

Deletes one serie_episodes row with its history and file rows. The episode metadata stays. Files on disk are not touched.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | ID of the list entry in the serie_episodes table |

Responses: `200` Finished (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/series/episodes/list/{id}`

Returns the serie_episodes rows (missing, quality, ...) of one series list entry joined with their metadata, paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | series (list entry) ID |
| `limit` | query | integer | no | Rows per page; without it all rows are returned |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.ResultSerieEpisodes}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "AbsoluteEpisode": 0,
      "Blacklisted": true,
      "CreatedAt": "string",
      "DbserieEpisodeID": 0,
      "DbserieID": 0,
      "Episode": "string",
      "ID": 0,
      "Identifier": "string",
      "...": "15 more fields"
    }
  ],
  "total": 1250
}
```

</details>

#### `DELETE /api/series/episodes/{id}`

Deletes an episode's metadata (dbserie_episodes) and its entries, history and file rows in all lists. Files on disk are not touched.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | ID of the episode in the dbserie_episodes table |

Responses: `200` Finished (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/series/episodes/{id}`

Returns the dbserie_episodes rows of one series, paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | ID of the series in the dbseries table |
| `limit` | query | integer | no | Rows per page; without it all rows are returned |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.DbserieEpisode}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "AbsoluteEpisode": 0,
      "CreatedAt": "string",
      "DbserieID": 0,
      "Episode": "string",
      "ID": 0,
      "Identifier": "string",
      "Overview": "string",
      "Poster": "string",
      "...": "7 more fields"
    }
  ],
  "total": 1250
}
```

</details>

### series · search endpoints

Search the indexers for a series, season or episode (normal or RSS), preview results, download a release, clear search history.

| Method | Path | Summary |
|---|---|---|
| POST | `/api/series/episodes/search/download/{id}` | Download a chosen release for an episode |
| GET | `/api/series/episodes/search/id/{id}` | Search an episode and download |
| GET | `/api/series/episodes/search/list/{id}` | Search an episode and show the results |
| GET | `/api/series/rss/search/list/{group}` | Preview the RSS search of a series group |
| GET | `/api/series/search/history/clear/{name}` | Clear the download history of a group or list |
| GET | `/api/series/search/history/clearid/{id}` | Clear the download history of an episode |
| GET | `/api/series/search/id/{id}` | Search all episodes of a series and download |
| GET | `/api/series/search/id/{id}/{season}` | Search the episodes of one season and download |
| GET | `/api/series/searchrss/id/{id}` | Search a series with one indexer call |
| GET | `/api/series/searchrss/id/{id}/{season}` | Search one season with one indexer call |
| GET | `/api/series/searchrss/list/id/{id}` | Search a series with one call and show the results |
| GET | `/api/series/searchrss/seasons/id/{id}` | Search every season of a series |

#### `POST /api/series/episodes/search/download/{id}`

Sends the given release (e.g. one from /episodes/search/list) for the episode to the download client of the indexer's quality profile entry.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `nzb` | body | apiexternal_v2.Nzbwithprio | yes | Nzb: Req. Title, Indexer, tvdbid, downloadurl, parseinfo |
| `id` | path | integer | yes | ID of the list entry in the serie_episodes table |
| `indexer` | query | string | yes | Indexer config name the release came from |

Responses: `200` Queued as a background job (api.Jsonstarted); `204` Nothing Done - no media group or nothing to search (no body); `400` Invalid id or body, or IDs do not match (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Episode or series not found (api.Jsonnotfound); `500` Download failed (api.Jsonerror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/series/episodes/search/id/{id}`

Queues a search of the indexers for one episode (missing or upgrade) and downloads the best accepted release. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | serie_episodes (list entry) ID |

Responses: `200` Queued as a background job (api.Jsonstarted); `204` Nothing Done - no media group or nothing to search (no body); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Episode or series not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/series/episodes/search/list/{id}`

Searches the indexers for one episode and waits for the result: returns the accepted and denied releases with the reasons. download=true also downloads the best accepted release.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | serie_episodes (list entry) ID |
| `searchByTitle` | query | string | no | true: also search by title, not only by TVDB ID |
| `download` | query | boolean | no | true: download the best accepted release |

Responses: `200` Releases the indexers returned, split into accepted and denied with the reason (api.Jsonresults); `204` Nothing Done - no media group or nothing to search (no body); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` failed with <search error> (plain JSON string) (string)

<details><summary>Example response</summary>

```json
{
  "accepted": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ],
  "denied": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ]
}
```

</details>

#### `GET /api/series/rss/search/list/{group}`

Reads the indexers' RSS feeds for one series media group and returns the accepted and denied releases. Nothing is downloaded.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `group` | path | string | yes | Media group name without type prefix, e.g. EN |

Responses: `200` Releases the indexers returned, split into accepted and denied with the reason (api.Jsonresults); `204` Nothing Done - no media group or nothing to search (no body); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` failed with <search error> (plain JSON string) (string)

<details><summary>Example response</summary>

```json
{
  "accepted": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ],
  "denied": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ]
}
```

</details>

#### `GET /api/series/search/history/clear/{name}`

Queues deleting the episode download history of a series media group (or of one of its lists), so releases can be downloaded again. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media group name, or the name of one of its lists (the whole group is processed) |

Responses: `200` Queued as a background job (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group or list not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/series/search/history/clearid/{id}`

Deletes all download history rows of one episode list entry, so its releases can be downloaded again. Returns the number of deleted rows.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes | serie_episodes (list entry) ID |

Responses: `200` Number of deleted history rows (api.Jsoncount); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": 1
}
```

</details>

#### `GET /api/series/search/id/{id}`

Queues a search of the indexers for every episode of one series list entry and downloads the best accepted release per episode. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | series (list entry) ID |

Responses: `200` Queued as a background job (api.Jsonstarted); `204` Nothing Done - no media group or nothing to search (no body); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Series not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/series/search/id/{id}/{season}`

Queues a search of the indexers for every episode of one season of a series list entry and downloads accepted releases. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | series (list entry) ID |
| `season` | path | string | yes | Season number as stored for the series, e.g. 1 (0 for specials) |

Responses: `200` Queued as a background job (api.Jsonstarted); `204` Nothing Done - no media group or nothing to search (no body); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Series not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/series/searchrss/id/{id}`

Queues one indexer search by TVDB ID for the whole series (no season) and downloads accepted releases for its missing episodes and upgrades. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | series (list entry) ID |

Responses: `200` Queued as a background job (api.Jsonstarted); `204` Nothing Done - no media group or nothing to search (no body); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Series not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/series/searchrss/id/{id}/{season}`

Queues one indexer search by TVDB ID and season for a series list entry and downloads accepted releases, e.g. a season pack. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | series (list entry) ID |
| `season` | path | string | yes | Season number as stored for the series, e.g. 1 (0 for specials) |

Responses: `200` Queued as a background job (api.Jsonstarted); `204` Nothing Done - no media group or nothing to search (no body); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Series not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/series/searchrss/list/id/{id}`

Searches the indexers once by TVDB ID for the whole series, downloads accepted releases, and returns the accepted and denied releases.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | series (list entry) ID |

Responses: `200` Releases the indexers returned, split into accepted and denied with the reason (api.Jsonresults); `204` Nothing Done - no media group or nothing to search (no body); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Series not found (api.Jsonnotfound)

<details><summary>Example response</summary>

```json
{
  "accepted": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ],
  "denied": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ]
}
```

</details>

#### `GET /api/series/searchrss/seasons/id/{id}`

Queues one indexer search per season (by TVDB ID and season) for a series list entry and downloads accepted releases, e.g. season packs. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | series (list entry) ID |

Responses: `200` Queued as a background job (api.Jsonstarted); `204` Nothing Done - no media group or nothing to search (no body); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Series not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

### series · jobs endpoints

Start jobs for one or all series groups and refresh series metadata.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/series/all/refresh` | Refresh series metadata (incremental) |
| GET | `/api/series/all/refreshall` | Refresh the metadata of all series |
| GET | `/api/series/job/{job}` | Start a job for all series groups |
| GET | `/api/series/job/{job}/{name}` | Start a job for one series group |
| GET | `/api/series/refresh/{id}` | Refresh the metadata of one series |

#### `GET /api/series/all/refresh`

Queues a metadata refresh of the 20 least recently updated continuing series of each series media group. Returns immediately; the work runs in the job queue.

Responses: `200` Queued as a background job; 'Nothing Done' when no configuration started it (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/series/all/refreshall`

Queues a metadata refresh of every series in the lists of all series media groups. Returns immediately; the work runs in the job queue.

Responses: `200` Queued as a background job; 'Nothing Done' when no configuration started it (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/series/job/{job}`

Queues the given job for every series media group (list jobs like feeds once per enabled list) and returns how many were started. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `job` | path | string | yes | Job to start, one of: rss, rssseasons, rssseasonsall, data, datafull, checkmissing, checkmissingflag, checkreachedflag, structure, searchmissingfull, searchmissinginc, searchupgradefull, searchupgradeinc, searchmissingfulltitle, searchmissinginctitle, searchupgradefulltitle, searchupgradeinctitle, clearhistory, feeds, refresh, refreshinc |

Responses: `200` 'Job <job> started', or 'Nothing Done' (api.Jsonjobstarted); `400` Job is not allowed for this media type (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Job searchmissinginc started"
}
```

</details>

#### `GET /api/series/job/{job}/{name}`

Queues the given job for one series media group (list jobs like feeds once per enabled list) and returns how many were started. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `job` | path | string | yes | Job to start, one of: rss, rssseasons, rssseasonsall, data, datafull, checkmissing, checkmissingflag, checkreachedflag, structure, searchmissingfull, searchmissinginc, searchupgradefull, searchupgradeinc, searchmissingfulltitle, searchmissinginctitle, searchupgradefulltitle, searchupgradeinctitle, clearhistory, feeds, refresh, refreshinc |
| `name` | path | string | yes | Media group name without type prefix, e.g. EN |

Responses: `200` 'Job <job> started', or 'Nothing Done' (api.Jsonjobstarted); `400` Job is not allowed for this media type (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Job searchmissinginc started"
}
```

</details>

#### `GET /api/series/refresh/{id}`

Queues a metadata refresh of one series and its episodes from the configured sources. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | ID of the series in the dbseries table |

Responses: `200` Queued as a background job (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No media group has this entry (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

### music · data endpoints

Album metadata (dbalbums) and list entries (albums): list and delete.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/music` | List albums (metadata) |
| GET | `/api/music/list/{name}` | List the albums of a list |
| DELETE | `/api/music/{id}` | Remove an album from a list |

#### `GET /api/music`

Returns the albums of the dbalbums table (metadata independent of lists), paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Rows per page (default 100, max 1000) |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.Dbalbum}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "Country": "string",
      "CoverURL": "string",
      "CreatedAt": "string",
      "DiscogsMasterID": "string",
      "DiscogsReleaseID": "string",
      "Format": "string",
      "Genres": "string",
      "ID": 0,
      "...": "15 more fields"
    }
  ],
  "total": 1250
}
```

</details>

#### `GET /api/music/list/{name}`

Returns the album entries of one list (missing, quality profile, reached quality, root path, ...), paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Name of the list (case-insensitive), as configured in the media group |
| `limit` | query | integer | no | Rows per page; without it all rows are returned |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.Album}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "ArtistID": 0,
      "Blacklisted": true,
      "CreatedAt": "string",
      "DbalbumID": 0,
      "DontSearch": true,
      "DontUpgrade": true,
      "ID": 0,
      "Lastscan": "string",
      "...": "6 more fields"
    }
  ],
  "total": 1250
}
```

</details>

#### `DELETE /api/music/{id}`

Deletes one album list entry and its file rows. Files on disk are not touched.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | albums (list entry) ID |

Responses: `200` Deleted (api.Jsonsuccess); `401` Missing or wrong apikey (api.Jsonunauthorized); `500` Deleting the files or the row failed (api.Jsonerror)

<details><summary>Example response</summary>

```json
{
  "success": true
}
```

</details>

### music · artists endpoints

Artists: list them, import an artist into a list, discover series albums.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/music/artist/add/{name}/{listname}` | Add an artist and import their albums |
| GET | `/api/music/artists` | List artists |
| GET | `/api/music/discover/series/artist/{id}` | Import the series albums of an artist |

#### `GET /api/music/artist/add/{name}/{listname}`

Adds a MusicBrainz artist to dbartists and the given list (track_mode=albums), then imports all their albums in the background.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media config name (without 'music_' prefix) |
| `listname` | path | string | yes | List name within the media config |
| `artist_id` | query | string | yes | MusicBrainz artist ID |

Responses: `200` 'Artist <id> queued for import into <group>/<list>' (api.Jsonartistqueued); `400` artist_id missing, or media group/list not found (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Artist 0383dadf-2a4e-4d10-a46a-e9e041da8eb3 queued for import into music_Music/Music"
}
```

</details>

#### `GET /api/music/artists`

Returns the artists of the dbartists table (names and MusicBrainz/Discogs/Spotify IDs), paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Rows per page (default 100, max 1000) |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.Dbartist}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "ArtistType": "string",
      "BeginDate": "string",
      "Bio": "string",
      "Country": "string",
      "CreatedAt": "string",
      "Disambiguation": "string",
      "DiscogsID": "string",
      "EndDate": "string",
      "...": "8 more fields"
    }
  ],
  "total": 1250
}
```

</details>

#### `GET /api/music/discover/series/artist/{id}`

For every album of the tracked artist that belongs to a series (e.g. a compilation series), queues finding and adding the other albums of that series. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | artists (list entry) ID |

Responses: `200` 'Discover series albums queued for artist #<id> (<n> series found)', or 'No series albums found for artist #<id>' (api.Jsondiscoverseries); `400` Artist or media group not found (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Discover series albums queued for artist #42 (3 series found)"
}
```

</details>

### music · search endpoints

Search the indexers for one album, a group or its artists, preview results, clear search history.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/music/rss/search/list/{group}` | Preview the RSS search of a music group |
| GET | `/api/music/search/artists/missing/{name}` | Search missing albums by artist |
| GET | `/api/music/search/artists/upgrade/{name}` | Search album upgrades by artist |
| GET | `/api/music/search/history/clear/{name}` | Clear the download history of a group or list |
| GET | `/api/music/search/history/clearid/{id}` | Clear the download history of an album |
| GET | `/api/music/search/list/{id}` | Search an album and show the results |
| GET | `/api/music/search/missing/{name}` | Search missing albums of a group |

#### `GET /api/music/rss/search/list/{group}`

Reads the indexers' RSS feeds for one music group and returns the accepted and denied releases. Nothing is downloaded.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `group` | path | string | yes | Media group name without type prefix, e.g. EN |

Responses: `200` Releases the indexers returned, split into accepted and denied with the reason (api.Jsonresults); `204` Nothing Done - no media group or nothing to search (no body); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` failed with <search error> (plain JSON string) (string)

<details><summary>Example response</summary>

```json
{
  "accepted": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ],
  "denied": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ]
}
```

</details>

#### `GET /api/music/search/artists/missing/{name}`

Queues indexer searches by artist name (up to 20 random artists with missing albums) for a music media group; one search can find several albums. Accepted releases are downloaded. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media group name, or the name of one of its lists (the whole group is processed) |

Responses: `200` Search queued; the text names the list (api.Jsonartistsearchmissing); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group or list not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Artist search (missing) started for music list Music"
}
```

</details>

#### `GET /api/music/search/artists/upgrade/{name}`

Queues indexer searches by artist name (up to 20 random artists with albums below their quality cutoff) for a music media group. Accepted upgrades are downloaded. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media group name, or the name of one of its lists (the whole group is processed) |

Responses: `200` Search queued; the text names the list (api.Jsonartistsearchupgrade); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group or list not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Artist search (upgrade) started for music list Music"
}
```

</details>

#### `GET /api/music/search/history/clear/{name}`

Queues deleting the album download history of a music media group (or of one of its lists). Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media group name, or the name of one of its lists (the whole group is processed) |

Responses: `200` Queued as a background job (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group or list not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/music/search/history/clearid/{id}`

Deletes all download history rows of one album list entry, so its releases can be downloaded again. Returns the number of deleted rows.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | albums (list entry) ID |

Responses: `200` Number of deleted history rows (api.Jsoncount); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": 1
}
```

</details>

#### `GET /api/music/search/list/{id}`

Searches the indexers for one album list entry and waits for the result: returns the accepted and denied releases with the reasons. download=true also downloads the best accepted release.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | albums (list entry) ID |
| `searchByTitle` | query | string | no | true: also search by title |
| `download` | query | boolean | no | true: download the best accepted release |

Responses: `200` Releases the indexers returned, split into accepted and denied with the reason (api.Jsonresults); `204` Nothing Done - no media group or nothing to search (no body); `400` Invalid id (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` failed with <search error> (plain JSON string) (string)

<details><summary>Example response</summary>

```json
{
  "accepted": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ],
  "denied": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ]
}
```

</details>

#### `GET /api/music/search/missing/{name}`

Queues an incremental search for the missing albums of a music group; accepted releases are downloaded. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media group name, or the name of one of its lists (the whole group is processed) |

Responses: `200` Search queued; the text names the list (api.Jsonsearchstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group or list not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Search started for book list Books"
}
```

</details>

### music · jobs endpoints

Start jobs for one or all music groups, feeds date import, refresh album metadata.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/music/all/refresh` | Refresh album metadata (incremental) |
| GET | `/api/music/all/refreshall` | Refresh the metadata of all albums |
| GET | `/api/music/feeds/date/{name}/{listname}` | Import a music chart of a given date |
| GET | `/api/music/job/{job}` | Start a job for all music groups |
| GET | `/api/music/job/{job}/{name}` | Start a job for one music group |
| GET | `/api/music/refresh/{id}` | Refresh the metadata of one album |

#### `GET /api/music/all/refresh`

Queues a metadata refresh of the 100 least recently updated albums of each music media group. Returns immediately; the work runs in the job queue.

Responses: `200` Queued as a background job; 'Nothing Done' when no configuration started it (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/music/all/refreshall`

Queues a metadata refresh (MusicBrainz and the other music providers) of every album in the lists of all music media groups. Returns immediately; the work runs in the job queue.

Responses: `200` Queued as a background job; 'Nothing Done' when no configuration started it (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/music/feeds/date/{name}/{listname}`

Queues the feeds import of one music chart list for the given date: the URL is built from the list's chart_date_url_pattern and chart_date_format settings. Returns immediately; the import runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media config name (e.g. mycharts) |
| `listname` | path | string | yes | List name (e.g. offiziellecharts-compilations) |
| `date` | query | string | yes | Date in YYYY-MM-DD format |

Responses: `200` 'Feeds date import started for <list> (<date>)' (api.Jsonfeedsdate); `400` date missing or invalid, or list not found/disabled (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Feeds date import started for NewReleases (2026-11-01)"
}
```

</details>

#### `GET /api/music/job/{job}`

Queues the given job for every music media group (list jobs like feeds once per enabled list) and returns how many were started. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `job` | path | string | yes | Job to start, one of: rss, rssartists, rssartistsupgrade, data, datafull, checkmissing, checkmissingflag, checkreachedflag, structure, searchmissingfull, searchmissinginc, searchupgradefull, searchupgradeinc, searchmissingfulltitle, searchmissinginctitle, searchupgradefulltitle, searchupgradeinctitle, clearhistory, feeds, refresh, refreshinc |

Responses: `200` 'Job <job> started', or 'Nothing Done' (api.Jsonjobstarted); `400` Job is not allowed for this media type (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Job searchmissinginc started"
}
```

</details>

#### `GET /api/music/job/{job}/{name}`

Queues the given job for one music media group and returns how many were started. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `job` | path | string | yes | Job to start, one of: rss, rssartists, rssartistsupgrade, data, datafull, checkmissing, checkmissingflag, checkreachedflag, structure, searchmissingfull, searchmissinginc, searchupgradefull, searchupgradeinc, searchmissingfulltitle, searchmissinginctitle, searchupgradefulltitle, searchupgradeinctitle, clearhistory, feeds, refresh, refreshinc |
| `name` | path | string | yes | Media group name without type prefix, e.g. EN |

Responses: `200` 'Job <job> started', or 'Nothing Done' (api.Jsonjobstarted); `400` Job is not allowed for this media type (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Job searchmissinginc started"
}
```

</details>

#### `GET /api/music/refresh/{id}`

Queues a metadata refresh of one album. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | ID of the album in the dbalbums table |

Responses: `200` Queued as a background job (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No media group has this entry (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

### music · tags endpoints

Rewrite the audio tags of one album, an artist or all albums.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/music/tag/all` | Rewrite the audio tags of all albums |
| GET | `/api/music/tag/artist/{id}` | Rewrite the audio tags of an artist's albums |
| GET | `/api/music/tag/{id}` | Rewrite the audio tags of one album |

#### `GET /api/music/tag/all`

Queues rewriting the audio tags of every album of every music media group from the stored metadata. Returns immediately; the work runs in the job queue.

Responses: `200` Queued as a background job; 'Nothing Done' when no configuration started it (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/music/tag/artist/{id}`

Queues rewriting the audio tags of all albums of one artist from the stored metadata. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | ID of the artist in the dbartists table |

Responses: `200` Queued as a background job (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No media group has this entry (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/music/tag/{id}`

Queues rewriting the audio tags of the album's files from the stored metadata (no new matching). Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | ID of the album in the dbalbums table |

Responses: `200` Queued as a background job (api.Jsonstarted); `400` Invalid id (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No media group has this entry (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

### books · data endpoints

Book metadata (dbbooks) and list entries (books): list and delete.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/books` | List books (metadata) |
| GET | `/api/books/list/{name}` | List the books of a list |
| DELETE | `/api/books/{id}` | Remove a book from a list |

#### `GET /api/books`

Returns the books of the dbbooks table (metadata independent of lists), paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Rows per page (default 100, max 1000) |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.Dbbook}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "ASIN": "string",
      "AverageRating": 0,
      "CoverURL": "string",
      "CreatedAt": "string",
      "DbauthorID": 0,
      "DbbookSeriesID": 0,
      "Description": "string",
      "Genres": "string",
      "...": "16 more fields"
    }
  ],
  "total": 1250
}
```

</details>

#### `GET /api/books/list/{name}`

Returns the book entries of one list, paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Name of the list (case-insensitive), as configured in the media group |
| `limit` | query | integer | no | Rows per page; without it all rows are returned |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.Book}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "AuthorID": 0,
      "Blacklisted": true,
      "BookSeriesID": 0,
      "CreatedAt": "string",
      "DbbookID": 0,
      "DontSearch": true,
      "DontUpgrade": true,
      "ID": 0,
      "...": "7 more fields"
    }
  ],
  "total": 1250
}
```

</details>

#### `DELETE /api/books/{id}`

Deletes one book list entry and its file rows. Files on disk are not touched.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | books (list entry) ID |

Responses: `200` Deleted (api.Jsonsuccess); `401` Missing or wrong apikey (api.Jsonunauthorized); `500` Deleting the files or the row failed (api.Jsonerror)

<details><summary>Example response</summary>

```json
{
  "success": true
}
```

</details>

### books · search endpoints

Search the indexers for one book, a group or its authors, preview results, clear search history.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/books/rss/search/list/{group}` | Preview the RSS search of a book group |
| GET | `/api/books/search/authors/missing/{name}` | Search missing books by author |
| GET | `/api/books/search/authors/upgrade/{name}` | Search book upgrades by author |
| GET | `/api/books/search/history/clear/{name}` | Clear the download history of a group or list |
| GET | `/api/books/search/history/clearid/{id}` | Clear the download history of a book |
| GET | `/api/books/search/list/{id}` | Search a book and show the results |
| GET | `/api/books/search/missing/{name}` | Search missing books of a group |

#### `GET /api/books/rss/search/list/{group}`

Reads the indexers' RSS feeds for one book group and returns the accepted and denied releases. Nothing is downloaded.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `group` | path | string | yes | Media group name without type prefix, e.g. EN |

Responses: `200` Releases the indexers returned, split into accepted and denied with the reason (api.Jsonresults); `204` Nothing Done - no media group or nothing to search (no body); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` failed with <search error> (plain JSON string) (string)

<details><summary>Example response</summary>

```json
{
  "accepted": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ],
  "denied": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ]
}
```

</details>

#### `GET /api/books/search/authors/missing/{name}`

Queues indexer searches by author name (up to 20 random authors with missing books) for a book media group; one search can find several books. Accepted releases are downloaded. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media group name, or the name of one of its lists (the whole group is processed) |

Responses: `200` Search queued; the text names the list (api.Jsonauthorsearchmissing); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group or list not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Author search (missing) started for audiobook list Audiobooks"
}
```

</details>

#### `GET /api/books/search/authors/upgrade/{name}`

Queues indexer searches by author name (up to 20 random authors with books below their quality cutoff) for a book media group. Accepted upgrades are downloaded. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media group name, or the name of one of its lists (the whole group is processed) |

Responses: `200` Search queued; the text names the list (api.Jsonauthorsearchupgrade); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group or list not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Author search (upgrade) started for audiobook list Audiobooks"
}
```

</details>

#### `GET /api/books/search/history/clear/{name}`

Queues deleting the book download history of a book media group (or of one of its lists). Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media group name, or the name of one of its lists (the whole group is processed) |

Responses: `200` Queued as a background job (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group or list not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/books/search/history/clearid/{id}`

Deletes all download history rows of one book list entry, so its releases can be downloaded again. Returns the number of deleted rows.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | books (list entry) ID |

Responses: `200` Number of deleted history rows (api.Jsoncount); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": 1
}
```

</details>

#### `GET /api/books/search/list/{id}`

Searches the indexers for one book list entry and waits for the result: returns the accepted and denied releases with the reasons. download=true also downloads the best accepted release.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | books (list entry) ID |
| `searchByTitle` | query | string | no | true: also search by title |
| `download` | query | boolean | no | true: download the best accepted release |

Responses: `200` Releases the indexers returned, split into accepted and denied with the reason (api.Jsonresults); `204` Nothing Done - no media group or nothing to search (no body); `400` Invalid id (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` failed with <search error> (plain JSON string) (string)

<details><summary>Example response</summary>

```json
{
  "accepted": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ],
  "denied": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ]
}
```

</details>

#### `GET /api/books/search/missing/{name}`

Queues an incremental search for the missing books of a book group; accepted releases are downloaded. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media group name, or the name of one of its lists (the whole group is processed) |

Responses: `200` Search queued; the text names the list (api.Jsonsearchstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group or list not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Search started for book list Books"
}
```

</details>

### books · jobs endpoints

Start jobs for one or all book groups, feeds date import, refresh book metadata.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/books/feeds/date/{name}/{listname}` | Import a bestseller list of a given date |
| GET | `/api/books/job/{job}` | Start a job for all book groups |
| GET | `/api/books/job/{job}/{name}` | Start a job for one book group |
| GET | `/api/books/refresh/{id}` | Refresh the metadata of one book |

#### `GET /api/books/feeds/date/{name}/{listname}`

Queues the feeds import of one book bestseller list for the given date: the URL is built from the list's chart_date_url_pattern and chart_date_format settings. Returns immediately; the import runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media config name (e.g. mybooks) |
| `listname` | path | string | yes | List name (e.g. spiegel-hardcover) |
| `date` | query | string | yes | Date in YYYY-MM-DD format |

Responses: `200` 'Feeds date import started for <list> (<date>)' (api.Jsonfeedsdate); `400` date missing or invalid, or list not found/disabled (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Feeds date import started for NewReleases (2026-11-01)"
}
```

</details>

#### `GET /api/books/job/{job}`

Queues the given job for every book media group (list jobs like feeds once per enabled list) and returns how many were started. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `job` | path | string | yes | Job to start, one of: rss, rssauthors, rssauthorsupgrade, data, datafull, checkmissing, checkmissingflag, checkreachedflag, structure, searchmissingfull, searchmissinginc, searchupgradefull, searchupgradeinc, searchmissingfulltitle, searchmissinginctitle, searchupgradefulltitle, searchupgradeinctitle, clearhistory, feeds, refresh, refreshinc |

Responses: `200` 'Job <job> started', or 'Nothing Done' (api.Jsonjobstarted); `400` Job is not allowed for this media type (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Job searchmissinginc started"
}
```

</details>

#### `GET /api/books/job/{job}/{name}`

Queues the given job for one book media group and returns how many were started. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `job` | path | string | yes | Job to start, one of: rss, rssauthors, rssauthorsupgrade, data, datafull, checkmissing, checkmissingflag, checkreachedflag, structure, searchmissingfull, searchmissinginc, searchupgradefull, searchupgradeinc, searchmissingfulltitle, searchmissinginctitle, searchupgradefulltitle, searchupgradeinctitle, clearhistory, feeds, refresh, refreshinc |
| `name` | path | string | yes | Media group name without type prefix, e.g. EN |

Responses: `200` 'Job <job> started', or 'Nothing Done' (api.Jsonjobstarted); `400` Job is not allowed for this media type (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Job searchmissinginc started"
}
```

</details>

#### `GET /api/books/refresh/{id}`

Queues a metadata refresh of one book (OpenLibrary, Goodreads). Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | ID of the book in the dbbooks table |

Responses: `200` Queued as a background job (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No media group has this entry (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

### audiobooks · data endpoints

Audiobook metadata (dbaudiobooks) and list entries (audiobooks): list, delete, import an author.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/audiobooks` | List audiobooks (metadata) |
| GET | `/api/audiobooks/author/add/{name}/{listname}` | Add an author and import their audiobooks |
| GET | `/api/audiobooks/list/{name}` | List the audiobooks of a list |
| DELETE | `/api/audiobooks/{id}` | Remove an audiobook from a list |

#### `GET /api/audiobooks`

Returns the audiobooks of the dbaudiobooks table (metadata independent of lists), paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Rows per page (default 100, max 1000) |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.Dbaudiobook}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "ASIN": "string",
      "Abridged": true,
      "AudibleID": "string",
      "AverageRating": 0,
      "ChapterCount": 0,
      "CoverURL": "string",
      "CreatedAt": "string",
      "DbbookID": 0,
      "...": "14 more fields"
    }
  ],
  "total": 1250
}
```

</details>

#### `GET /api/audiobooks/author/add/{name}/{listname}`

Adds an Audnex author (by Audible ASIN) to the given list and imports all their audiobooks in the background.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media config name (without 'audiobook_' prefix) |
| `listname` | path | string | yes | List name within the media config |
| `author_id` | query | string | yes | Audnex/Audible author ASIN |

Responses: `200` 'Author <id> queued for import into <group>/<list>' (api.Jsonauthorqueued); `400` author_id missing, or media group/list not found (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Author B000APZOQA queued for import into audiobook_Audiobooks/Audiobooks"
}
```

</details>

#### `GET /api/audiobooks/list/{name}`

Returns the audiobook entries of one list, paginated, with the total count.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Name of the list (case-insensitive), as configured in the media group |
| `limit` | query | integer | no | Rows per page; without it all rows are returned |
| `page` | query | integer | no | Page number, starting at 1; only used together with limit |
| `order` | query | string | no | Sort order: column names with optional asc/desc, e.g. 'id desc' or 'year desc, title' |

Responses: `200` One page of rows and the total row count (api.Jsondatarows{data=[]database.Audiobook}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "AuthorID": 0,
      "Blacklisted": true,
      "BookSeriesID": 0,
      "CreatedAt": "string",
      "DbaudiobookID": 0,
      "DontSearch": true,
      "DontUpgrade": true,
      "ID": 0,
      "...": "7 more fields"
    }
  ],
  "total": 1250
}
```

</details>

#### `DELETE /api/audiobooks/{id}`

Deletes one audiobook list entry and its file rows. Files on disk are not touched.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | audiobooks (list entry) ID |

Responses: `200` Deleted (api.Jsonsuccess); `401` Missing or wrong apikey (api.Jsonunauthorized); `500` Deleting the files or the row failed (api.Jsonerror)

<details><summary>Example response</summary>

```json
{
  "success": true
}
```

</details>

### audiobooks · search endpoints

Search the indexers for one audiobook, a group or its authors, preview results, clear search history.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/audiobooks/rss/search/list/{group}` | Preview the RSS search of an audiobook group |
| GET | `/api/audiobooks/search/authors/missing/{name}` | Search missing audiobooks by author |
| GET | `/api/audiobooks/search/authors/upgrade/{name}` | Search audiobook upgrades by author |
| GET | `/api/audiobooks/search/history/clear/{name}` | Clear the download history of a group or list |
| GET | `/api/audiobooks/search/history/clearid/{id}` | Clear the download history of an audiobook |
| GET | `/api/audiobooks/search/list/{id}` | Search an audiobook and show the results |
| GET | `/api/audiobooks/search/missing/{name}` | Search missing audiobooks of a group |

#### `GET /api/audiobooks/rss/search/list/{group}`

Reads the indexers' RSS feeds for one audiobook group and returns the accepted and denied releases. Nothing is downloaded.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `group` | path | string | yes | Media group name without type prefix, e.g. EN |

Responses: `200` Releases the indexers returned, split into accepted and denied with the reason (api.Jsonresults); `204` Nothing Done - no media group or nothing to search (no body); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` failed with <search error> (plain JSON string) (string)

<details><summary>Example response</summary>

```json
{
  "accepted": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ],
  "denied": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ]
}
```

</details>

#### `GET /api/audiobooks/search/authors/missing/{name}`

Queues indexer searches by author name (up to 20 random authors with missing audiobooks) for an audiobook media group. Accepted releases are downloaded. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media group name, or the name of one of its lists (the whole group is processed) |

Responses: `200` Search queued; the text names the list (api.Jsonauthorsearchmissing); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group or list not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Author search (missing) started for audiobook list Audiobooks"
}
```

</details>

#### `GET /api/audiobooks/search/authors/upgrade/{name}`

Queues indexer searches by author name (up to 20 random authors with audiobooks below their quality cutoff) for an audiobook media group. Accepted upgrades are downloaded. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media group name, or the name of one of its lists (the whole group is processed) |

Responses: `200` Search queued; the text names the list (api.Jsonauthorsearchupgrade); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group or list not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Author search (upgrade) started for audiobook list Audiobooks"
}
```

</details>

#### `GET /api/audiobooks/search/history/clear/{name}`

Queues deleting the audiobook download history of an audiobook media group (or of one of its lists). Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media group name, or the name of one of its lists (the whole group is processed) |

Responses: `200` Queued as a background job (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group or list not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/audiobooks/search/history/clearid/{id}`

Deletes all download history rows of one audiobook list entry, so its releases can be downloaded again. Returns the number of deleted rows.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | audiobooks (list entry) ID |

Responses: `200` Number of deleted history rows (api.Jsoncount); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": 1
}
```

</details>

#### `GET /api/audiobooks/search/list/{id}`

Searches the indexers for one audiobook list entry and waits for the result: returns the accepted and denied releases with the reasons. download=true also downloads the best accepted release.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | audiobooks (list entry) ID |
| `searchByTitle` | query | string | no | true: also search by title |
| `download` | query | boolean | no | true: download the best accepted release |

Responses: `200` Releases the indexers returned, split into accepted and denied with the reason (api.Jsonresults); `204` Nothing Done - no media group or nothing to search (no body); `400` Invalid id (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` failed with <search error> (plain JSON string) (string)

<details><summary>Example response</summary>

```json
{
  "accepted": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ],
  "denied": [
    {
      "additional_reason": {},
      "additional_reason_int": 0,
      "additional_reason_str": "string",
      "dbid": 0,
      "dont_search": true,
      "dont_upgrade": true,
      "id_searched": true,
      "info": {},
      "...": "13 more fields"
    }
  ]
}
```

</details>

#### `GET /api/audiobooks/search/missing/{name}`

Queues an incremental search for the missing audiobooks of a audiobook group; accepted releases are downloaded. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Media group name, or the name of one of its lists (the whole group is processed) |

Responses: `200` Search queued; the text names the list (api.Jsonsearchstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group or list not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Search started for book list Books"
}
```

</details>

### audiobooks · jobs endpoints

Start jobs for one or all audiobook groups and refresh audiobook metadata.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/audiobooks/all/refresh` | Refresh audiobook metadata (incremental) |
| GET | `/api/audiobooks/all/refreshall` | Refresh the metadata of all audiobooks |
| GET | `/api/audiobooks/job/{job}` | Start a job for all audiobook groups |
| GET | `/api/audiobooks/job/{job}/{name}` | Start a job for one audiobook group |
| GET | `/api/audiobooks/refresh/{id}` | Refresh the metadata of one audiobook |

#### `GET /api/audiobooks/all/refresh`

Queues a metadata refresh of the 100 least recently updated audiobooks of each audiobook media group. Returns immediately; the work runs in the job queue.

Responses: `200` Queued as a background job; 'Nothing Done' when no configuration started it (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/audiobooks/all/refreshall`

Queues a metadata refresh (Audnex, Audible) of every audiobook in the lists of all audiobook media groups. Returns immediately; the work runs in the job queue.

Responses: `200` Queued as a background job; 'Nothing Done' when no configuration started it (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/audiobooks/job/{job}`

Queues the given job for every audiobook media group (list jobs like feeds once per enabled list) and returns how many were started. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `job` | path | string | yes | Job to start, one of: rss, rssauthors, rssauthorsupgrade, data, datafull, checkmissing, checkmissingflag, checkreachedflag, structure, searchmissingfull, searchmissinginc, searchupgradefull, searchupgradeinc, searchmissingfulltitle, searchmissinginctitle, searchupgradefulltitle, searchupgradeinctitle, clearhistory, feeds, refresh, refreshinc |

Responses: `200` 'Job <job> started', or 'Nothing Done' (api.Jsonjobstarted); `400` Job is not allowed for this media type (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Job searchmissinginc started"
}
```

</details>

#### `GET /api/audiobooks/job/{job}/{name}`

Queues the given job for one audiobook media group and returns how many were started. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `job` | path | string | yes | Job to start, one of: rss, rssauthors, rssauthorsupgrade, data, datafull, checkmissing, checkmissingflag, checkreachedflag, structure, searchmissingfull, searchmissinginc, searchupgradefull, searchupgradeinc, searchmissingfulltitle, searchmissinginctitle, searchupgradefulltitle, searchupgradeinctitle, clearhistory, feeds, refresh, refreshinc |
| `name` | path | string | yes | Media group name without type prefix, e.g. EN |

Responses: `200` 'Job <job> started', or 'Nothing Done' (api.Jsonjobstarted); `400` Job is not allowed for this media type (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Media group not found (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "Job searchmissinginc started"
}
```

</details>

#### `GET /api/audiobooks/refresh/{id}`

Queues a metadata refresh of one audiobook. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | ID of the audiobook in the dbaudiobooks table |

Responses: `200` Queued as a background job (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No media group has this entry (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

### audiobooks · tags endpoints

Rewrite the audio tags of one audiobook, an author or all audiobooks.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/audiobooks/tag/all` | Rewrite the audio tags of all audiobooks |
| GET | `/api/audiobooks/tag/author/{id}` | Rewrite the audio tags of an author's audiobooks |
| GET | `/api/audiobooks/tag/{id}` | Rewrite the audio tags of one audiobook |

#### `GET /api/audiobooks/tag/all`

Queues rewriting the audio tags of every audiobook of every audiobook media group from the stored metadata. Returns immediately; the work runs in the job queue.

Responses: `200` Queued as a background job; 'Nothing Done' when no configuration started it (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No configuration of this media type (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/audiobooks/tag/author/{id}`

Queues rewriting the audio tags of all audiobooks of one author from the stored metadata. Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | ID of the author in the dbauthors table |

Responses: `200` Queued as a background job (api.Jsonstarted); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No media group has this entry (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

#### `GET /api/audiobooks/tag/{id}`

Queues rewriting the audio tags of the audiobook's files from the stored metadata (no new matching). Returns immediately; the work runs in the job queue.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | integer | yes | ID of the audiobook in the dbaudiobooks table |

Responses: `200` Queued as a background job (api.Jsonstarted); `400` Invalid id (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` No media group has this entry (api.Jsonnotfound); `409` The job is already queued (api.Jsonconflict); `500` The job could not be queued (api.Jsonservererror)

<details><summary>Example response</summary>

```json
{
  "data": "started"
}
```

</details>

### queue endpoints

Jobs waiting in or running from the job queue, the job history, and cancelling a queued job.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/queue` | List queued and running jobs |
| DELETE | `/api/queue/cancel/{id}` | Cancel a queued or running job |
| GET | `/api/queue/history` | Job history |

#### `GET /api/queue`

Returns the jobs that are waiting in the queues or currently running (not the finished ones), keyed by queue ID.

Responses: `200` Queued and running jobs keyed by queue ID (api.Jsondata{data=object}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": {
    "<key>": {
      "Added": "string",
      "ID": 0,
      "Name": "string",
      "Queue": "string",
      "SchedulerID": 0,
      "Started": "string"
    }
  }
}
```

</details>

#### `DELETE /api/queue/cancel/{id}`

Cancels one job of the queue (IDs from /api/queue) and removes it; a running job is told to stop.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes | Queue job ID |

Responses: `200` Canceled (api.Jsonsuccessmessage); `400` Missing or invalid queue ID (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` {'success':false,'error':'Queue job not found'} (api.Jsonoperation)

<details><summary>Example response</summary>

```json
{
  "message": "Queue job canceled successfully",
  "success": true
}
```

</details>

#### `GET /api/queue/history`

Returns the job history from the job_histories table (job, media group, list, start and end time), newest first, 100 rows by default.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Number of rows (default 100) |
| `page` | query | integer | no | Page number, starting at 1 |
| `order` | query | string | no | SQL order, default 'ID desc' |

Responses: `200` Job history rows, newest first (api.Jsondata{data=[]database.JobHistory}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "CreatedAt": "string",
      "Ended": "string",
      "ID": 0,
      "JobCategory": "string",
      "JobGroup": "string",
      "JobType": "string",
      "Started": "string",
      "UpdatedAt": "string"
    }
  ]
}
```

</details>

### scheduler endpoints

Scheduled jobs: list them, pause or resume all or one, or run one now.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/scheduler/list` | List schedules |
| POST | `/api/scheduler/queue/{id}` | Run one schedule now |
| GET | `/api/scheduler/start` | Start the scheduler |
| POST | `/api/scheduler/start/{id}` | Resume one schedule |
| GET | `/api/scheduler/stop` | Stop the scheduler |
| POST | `/api/scheduler/stop/{id}` | Pause one schedule |

#### `GET /api/scheduler/list`

Returns all schedules keyed by ID: job name, media group, interval or cron expression, queue, last and next run, and whether it is running or paused.

Responses: `200` Schedules keyed by ID (api.Jsondata{data=object}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": {
    "<key>": {
      "Cfgpstr": "string",
      "CronID": 0,
      "CronSchedule": "string",
      "ID": 0,
      "Interval": "string",
      "IsRunning": true,
      "JobFunc": "string",
      "JobID": 0,
      "...": "7 more fields"
    }
  }
}
```

</details>

#### `POST /api/scheduler/queue/{id}`

Queues one run of the schedule's job now, also for a paused schedule. Returns 409 when the job is already queued or running.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes | ID of the schedule, as returned by /api/scheduler/list |

Responses: `200` Finished (api.Jsonok); `400` Invalid schedule ID format (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Schedule not found (api.Jsonnotfound); `409` Job is already queued or running (api.Jsonconflict)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/scheduler/start`

Starts the scheduler again after /api/scheduler/stop.

Responses: `200` Finished (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `POST /api/scheduler/start/{id}`

Resumes a schedule paused with /api/scheduler/stop/{id}.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes | ID of the schedule, as returned by /api/scheduler/list |

Responses: `200` Finished (api.Jsonok); `400` Invalid schedule ID format (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Schedule not found (api.Jsonnotfound)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/scheduler/stop`

Stops the scheduler: no scheduled jobs are queued until it is started again. Jobs that are already queued or running continue.

Responses: `200` Finished (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `POST /api/scheduler/stop/{id}`

Pauses one schedule: it queues no jobs until it is started again. In memory only - a restart or scheduler reload starts it again. Schedule IDs come from /api/scheduler/list.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes | ID of the schedule, as returned by /api/scheduler/list |

Responses: `200` Finished (api.Jsonok); `400` Invalid schedule ID format (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Schedule not found (api.Jsonnotfound)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

### config endpoints

Read, change, reload and delete configuration entries.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/config/all` | Get the whole configuration |
| DELETE | `/api/config/clear` | Reset the configuration |
| DELETE | `/api/config/delete/{name}` | Delete one configuration section |
| GET | `/api/config/get/{name}` | Get one configuration section |
| GET | `/api/config/refresh` | Reload config.toml |
| GET | `/api/config/type/{type}` | List configuration sections of a type |
| POST | `/api/config/update/{name}` | Add or replace one configuration section |

#### `GET /api/config/all`

Returns every configuration section, keyed by name (general, imdb, quality_SD, downloader_sab, ...). Passwords and API keys are redacted.

Responses: `200` All configuration entries (keys shown are examples) (api.Jsondata{data=api.Jsonconfigall}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": {
    "downloader_sabnzbd": {
      "AddPaused": true,
      "DelugeDlTo": "string",
      "DelugeMoveAfter": true,
      "DelugeMoveTo": "string",
      "DlType": "string",
      "Enabled": true,
      "Hostname": "string",
      "Name": "string",
      "...": "5 more fields"
    },
    "general": {
      "AcoustIDAPIKey": "string",
      "AcoustIDLimiterCalls": 0,
      "AcoustIDLimiterSeconds": 0,
      "AudibleLimiterCalls": 0,
      "AudibleLimiterSeconds": 0,
      "AudnexLimiterCalls": 0,
      "AudnexLimiterSeconds": 0,
      "CacheAutoExtend": true,
      "...": "118 more fields"
    },
    "imdb": {
      "ImdbIDSize": 0,
      "Indexedlanguages": [
        "string"
      ],
      "Indexedtypes": [
        "string"
      ],
      "Indexfull": true,
      "UseMemory": true
    },
    "indexer_nzbgeek": {
      "Addquotesfortitlequery": true,
      "Apikey": "string",
      "CheckTitleOnIDSearch": true,
      "Customapi": "string",
      "Customrsscategory": "string",
      "Customrssurl": "string",
      "Customurl": "string",
      "DisableCompression": true,
      "...": "18 more fields"
    },
    "list_imdb_top250": {
      "ChartArtistAttribute": "string",
      "ChartArtistXPath": "string",
      "ChartDateFormat": "string",
      "ChartDateURLPattern": "string",
      "ChartDefaultArtist": "string",
      "ChartEntryNodeXPath": "string",
      "ChartTitleAttribute": "string",
      "ChartTitleXPath": "string",
      "...": "67 more fields"
    },
    "movie_EN": {
      "AudibleRegion": "string",
      "CfgQuality": {},
      "CfgScheduler": {},
      "Data": [
        {}
      ],
      "DataImport": [
        {}
      ],
      "DataImportMap": {
        "<key>": {}
      },
      "DataLen": 0,
      "DataMap": {
        "<key>": {}
      },
      "...": "22 more fields"
    },
    "notification_pushover": {
      "Apikey": "string",
      "AppriseURLs": "string",
      "Command": "string",
      "Name": "string",
      "NotificationType": "string",
      "Outputto": "string",
      "Recipient": "string",
      "SMTPFromEmail": "string",
      "...": "7 more fields"
    },
    "path_movies": {
      "AllowedAudioExtensions": [
        "string"
      ],
      "AllowedAudioExtensionsLen": 0,
      "AllowedAudioExtensionsNoRename": [
        "string"
      ],
      "AllowedAudioExtensionsNoRenameLen": 0,
      "AllowedBookExtensions": [
        "string"
      ],
      "AllowedBookExtensionsLen": 0,
      "AllowedBookExtensionsNoRename": [
        "string"
      ],
      "AllowedBookExtensionsNoRenameLen": 0,
      "...": "39 more fields"
    },
    "...": "3 more fields"
  }
}
```

</details>

#### `DELETE /api/config/clear`

Replaces the whole configuration with example entries and writes config.toml. Everything you configured is lost - make a copy of config.toml first. Returns the new configuration.

Responses: `200` The remaining configuration (api.Jsondata{data=api.Jsonconfigall}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": {
    "downloader_sabnzbd": {
      "AddPaused": true,
      "DelugeDlTo": "string",
      "DelugeMoveAfter": true,
      "DelugeMoveTo": "string",
      "DlType": "string",
      "Enabled": true,
      "Hostname": "string",
      "Name": "string",
      "...": "5 more fields"
    },
    "general": {
      "AcoustIDAPIKey": "string",
      "AcoustIDLimiterCalls": 0,
      "AcoustIDLimiterSeconds": 0,
      "AudibleLimiterCalls": 0,
      "AudibleLimiterSeconds": 0,
      "AudnexLimiterCalls": 0,
      "AudnexLimiterSeconds": 0,
      "CacheAutoExtend": true,
      "...": "118 more fields"
    },
    "imdb": {
      "ImdbIDSize": 0,
      "Indexedlanguages": [
        "string"
      ],
      "Indexedtypes": [
        "string"
      ],
      "Indexfull": true,
      "UseMemory": true
    },
    "indexer_nzbgeek": {
      "Addquotesfortitlequery": true,
      "Apikey": "string",
      "CheckTitleOnIDSearch": true,
      "Customapi": "string",
      "Customrsscategory": "string",
      "Customrssurl": "string",
      "Customurl": "string",
      "DisableCompression": true,
      "...": "18 more fields"
    },
    "list_imdb_top250": {
      "ChartArtistAttribute": "string",
      "ChartArtistXPath": "string",
      "ChartDateFormat": "string",
      "ChartDateURLPattern": "string",
      "ChartDefaultArtist": "string",
      "ChartEntryNodeXPath": "string",
      "ChartTitleAttribute": "string",
      "ChartTitleXPath": "string",
      "...": "67 more fields"
    },
    "movie_EN": {
      "AudibleRegion": "string",
      "CfgQuality": {},
      "CfgScheduler": {},
      "Data": [
        {}
      ],
      "DataImport": [
        {}
      ],
      "DataImportMap": {
        "<key>": {}
      },
      "DataLen": 0,
      "DataMap": {
        "<key>": {}
      },
      "...": "22 more fields"
    },
    "notification_pushover": {
      "Apikey": "string",
      "AppriseURLs": "string",
      "Command": "string",
      "Name": "string",
      "NotificationType": "string",
      "Outputto": "string",
      "Recipient": "string",
      "SMTPFromEmail": "string",
      "...": "7 more fields"
    },
    "path_movies": {
      "AllowedAudioExtensions": [
        "string"
      ],
      "AllowedAudioExtensionsLen": 0,
      "AllowedAudioExtensionsNoRename": [
        "string"
      ],
      "AllowedAudioExtensionsNoRenameLen": 0,
      "AllowedBookExtensions": [
        "string"
      ],
      "AllowedBookExtensionsLen": 0,
      "AllowedBookExtensionsNoRename": [
        "string"
      ],
      "AllowedBookExtensionsNoRenameLen": 0,
      "...": "39 more fields"
    },
    "...": "3 more fields"
  }
}
```

</details>

#### `DELETE /api/config/delete/{name}`

Removes one configuration section, reloads the affected parts and writes config.toml (comments in the file are lost). Returns the remaining configuration.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Type Name: ex. quality_SD |

Responses: `200` The remaining configuration (api.Jsondata{data=api.Jsonconfigall}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": {
    "downloader_sabnzbd": {
      "AddPaused": true,
      "DelugeDlTo": "string",
      "DelugeMoveAfter": true,
      "DelugeMoveTo": "string",
      "DlType": "string",
      "Enabled": true,
      "Hostname": "string",
      "Name": "string",
      "...": "5 more fields"
    },
    "general": {
      "AcoustIDAPIKey": "string",
      "AcoustIDLimiterCalls": 0,
      "AcoustIDLimiterSeconds": 0,
      "AudibleLimiterCalls": 0,
      "AudibleLimiterSeconds": 0,
      "AudnexLimiterCalls": 0,
      "AudnexLimiterSeconds": 0,
      "CacheAutoExtend": true,
      "...": "118 more fields"
    },
    "imdb": {
      "ImdbIDSize": 0,
      "Indexedlanguages": [
        "string"
      ],
      "Indexedtypes": [
        "string"
      ],
      "Indexfull": true,
      "UseMemory": true
    },
    "indexer_nzbgeek": {
      "Addquotesfortitlequery": true,
      "Apikey": "string",
      "CheckTitleOnIDSearch": true,
      "Customapi": "string",
      "Customrsscategory": "string",
      "Customrssurl": "string",
      "Customurl": "string",
      "DisableCompression": true,
      "...": "18 more fields"
    },
    "list_imdb_top250": {
      "ChartArtistAttribute": "string",
      "ChartArtistXPath": "string",
      "ChartDateFormat": "string",
      "ChartDateURLPattern": "string",
      "ChartDefaultArtist": "string",
      "ChartEntryNodeXPath": "string",
      "ChartTitleAttribute": "string",
      "ChartTitleXPath": "string",
      "...": "67 more fields"
    },
    "movie_EN": {
      "AudibleRegion": "string",
      "CfgQuality": {},
      "CfgScheduler": {},
      "Data": [
        {}
      ],
      "DataImport": [
        {}
      ],
      "DataImportMap": {
        "<key>": {}
      },
      "DataLen": 0,
      "DataMap": {
        "<key>": {}
      },
      "...": "22 more fields"
    },
    "notification_pushover": {
      "Apikey": "string",
      "AppriseURLs": "string",
      "Command": "string",
      "Name": "string",
      "NotificationType": "string",
      "Outputto": "string",
      "Recipient": "string",
      "SMTPFromEmail": "string",
      "...": "7 more fields"
    },
    "path_movies": {
      "AllowedAudioExtensions": [
        "string"
      ],
      "AllowedAudioExtensionsLen": 0,
      "AllowedAudioExtensionsNoRename": [
        "string"
      ],
      "AllowedAudioExtensionsNoRenameLen": 0,
      "AllowedBookExtensions": [
        "string"
      ],
      "AllowedBookExtensionsLen": 0,
      "AllowedBookExtensionsNoRename": [
        "string"
      ],
      "AllowedBookExtensionsNoRenameLen": 0,
      "...": "39 more fields"
    },
    "...": "3 more fields"
  }
}
```

</details>

#### `GET /api/config/get/{name}`

Returns one configuration section by its name, e.g. quality_SD or downloader_sab. Passwords and API keys are redacted.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Type Name: ex. quality_SD |

Responses: `200` The entry; its type depends on the section (media group shown) (api.Jsondata{data=config.MediaTypeConfig}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": {
    "AudibleRegion": "string",
    "CfgQuality": {
      "BackupSearchForAlternateTitle": true,
      "BackupSearchForTitle": true,
      "CheckTitle": true,
      "CheckTitleOnIDSearch": true,
      "CheckUntilFirstFound": true,
      "CheckYear": true,
      "CheckYear1": true,
      "CutoffPriority": 0,
      "...": "35 more fields"
    },
    "CfgScheduler": {
      "CronCacheRefresh": "string",
      "CronDatabaseBackup": "string",
      "CronDatabaseCheck": "string",
      "CronDownloadCheck": "string",
      "CronFeeds": "string",
      "CronFeedsRefreshAudiobooks": "string",
      "CronFeedsRefreshAudiobooksFull": "string",
      "CronFeedsRefreshBooks": "string",
      "...": "63 more fields"
    },
    "Data": [
      {}
    ],
    "DataImport": [
      {}
    ],
    "DataImportMap": {
      "<key>": {}
    },
    "DataLen": 0,
    "DataMap": {
      "<key>": {}
    },
    "...": "22 more fields"
  }
}
```

</details>

#### `GET /api/config/refresh`

Reloads config.toml from disk after manual edits: quality priorities, schedules, download clients, indexers and notifications are rebuilt.

Responses: `200` Configuration reloaded from the file (api.Jsonconfigreloaded); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "config reloaded"
}
```

</details>

#### `GET /api/config/type/{type}`

Returns all configuration sections of one type, e.g. every quality profile or every downloader.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `type` | path | string | yes | Type Name: ex. quality |

Responses: `200` Entries of the section, keyed like /api/config/all (api.Jsondata{data=api.Jsonconfigall}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": {
    "downloader_sabnzbd": {
      "AddPaused": true,
      "DelugeDlTo": "string",
      "DelugeMoveAfter": true,
      "DelugeMoveTo": "string",
      "DlType": "string",
      "Enabled": true,
      "Hostname": "string",
      "Name": "string",
      "...": "5 more fields"
    },
    "general": {
      "AcoustIDAPIKey": "string",
      "AcoustIDLimiterCalls": 0,
      "AcoustIDLimiterSeconds": 0,
      "AudibleLimiterCalls": 0,
      "AudibleLimiterSeconds": 0,
      "AudnexLimiterCalls": 0,
      "AudnexLimiterSeconds": 0,
      "CacheAutoExtend": true,
      "...": "118 more fields"
    },
    "imdb": {
      "ImdbIDSize": 0,
      "Indexedlanguages": [
        "string"
      ],
      "Indexedtypes": [
        "string"
      ],
      "Indexfull": true,
      "UseMemory": true
    },
    "indexer_nzbgeek": {
      "Addquotesfortitlequery": true,
      "Apikey": "string",
      "CheckTitleOnIDSearch": true,
      "Customapi": "string",
      "Customrsscategory": "string",
      "Customrssurl": "string",
      "Customurl": "string",
      "DisableCompression": true,
      "...": "18 more fields"
    },
    "list_imdb_top250": {
      "ChartArtistAttribute": "string",
      "ChartArtistXPath": "string",
      "ChartDateFormat": "string",
      "ChartDateURLPattern": "string",
      "ChartDefaultArtist": "string",
      "ChartEntryNodeXPath": "string",
      "ChartTitleAttribute": "string",
      "ChartTitleXPath": "string",
      "...": "67 more fields"
    },
    "movie_EN": {
      "AudibleRegion": "string",
      "CfgQuality": {},
      "CfgScheduler": {},
      "Data": [
        {}
      ],
      "DataImport": [
        {}
      ],
      "DataImportMap": {
        "<key>": {}
      },
      "DataLen": 0,
      "DataMap": {
        "<key>": {}
      },
      "...": "22 more fields"
    },
    "notification_pushover": {
      "Apikey": "string",
      "AppriseURLs": "string",
      "Command": "string",
      "Name": "string",
      "NotificationType": "string",
      "Outputto": "string",
      "Recipient": "string",
      "SMTPFromEmail": "string",
      "...": "7 more fields"
    },
    "path_movies": {
      "AllowedAudioExtensions": [
        "string"
      ],
      "AllowedAudioExtensionsLen": 0,
      "AllowedAudioExtensionsNoRename": [
        "string"
      ],
      "AllowedAudioExtensionsNoRenameLen": 0,
      "AllowedBookExtensions": [
        "string"
      ],
      "AllowedBookExtensionsLen": 0,
      "AllowedBookExtensionsNoRename": [
        "string"
      ],
      "AllowedBookExtensionsNoRenameLen": 0,
      "...": "39 more fields"
    },
    "...": "3 more fields"
  }
}
```

</details>

#### `POST /api/config/update/{name}`

Saves the JSON body as the named configuration section (general, imdb, media, downloader, indexer, list, path, notification, regex, quality, scheduler), reloads the affected parts and writes config.toml (comments in the file are lost). Redacted secrets keep their stored value.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `config` | body | object | yes | The new configuration entry as JSON; its shape depends on the section in name (see /api/config/get/{name}) |
| `name` | path | string | yes | Type Name: ex. quality_SD |

Responses: `200` The whole configuration after the change (api.Jsondata{data=api.Jsonconfigall}); `400` Unknown section or invalid entry (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": {
    "downloader_sabnzbd": {
      "AddPaused": true,
      "DelugeDlTo": "string",
      "DelugeMoveAfter": true,
      "DelugeMoveTo": "string",
      "DlType": "string",
      "Enabled": true,
      "Hostname": "string",
      "Name": "string",
      "...": "5 more fields"
    },
    "general": {
      "AcoustIDAPIKey": "string",
      "AcoustIDLimiterCalls": 0,
      "AcoustIDLimiterSeconds": 0,
      "AudibleLimiterCalls": 0,
      "AudibleLimiterSeconds": 0,
      "AudnexLimiterCalls": 0,
      "AudnexLimiterSeconds": 0,
      "CacheAutoExtend": true,
      "...": "118 more fields"
    },
    "imdb": {
      "ImdbIDSize": 0,
      "Indexedlanguages": [
        "string"
      ],
      "Indexedtypes": [
        "string"
      ],
      "Indexfull": true,
      "UseMemory": true
    },
    "indexer_nzbgeek": {
      "Addquotesfortitlequery": true,
      "Apikey": "string",
      "CheckTitleOnIDSearch": true,
      "Customapi": "string",
      "Customrsscategory": "string",
      "Customrssurl": "string",
      "Customurl": "string",
      "DisableCompression": true,
      "...": "18 more fields"
    },
    "list_imdb_top250": {
      "ChartArtistAttribute": "string",
      "ChartArtistXPath": "string",
      "ChartDateFormat": "string",
      "ChartDateURLPattern": "string",
      "ChartDefaultArtist": "string",
      "ChartEntryNodeXPath": "string",
      "ChartTitleAttribute": "string",
      "ChartTitleXPath": "string",
      "...": "67 more fields"
    },
    "movie_EN": {
      "AudibleRegion": "string",
      "CfgQuality": {},
      "CfgScheduler": {},
      "Data": [
        {}
      ],
      "DataImport": [
        {}
      ],
      "DataImportMap": {
        "<key>": {}
      },
      "DataLen": 0,
      "DataMap": {
        "<key>": {}
      },
      "...": "22 more fields"
    },
    "notification_pushover": {
      "Apikey": "string",
      "AppriseURLs": "string",
      "Command": "string",
      "Name": "string",
      "NotificationType": "string",
      "Outputto": "string",
      "Recipient": "string",
      "SMTPFromEmail": "string",
      "...": "7 more fields"
    },
    "path_movies": {
      "AllowedAudioExtensions": [
        "string"
      ],
      "AllowedAudioExtensionsLen": 0,
      "AllowedAudioExtensionsNoRename": [
        "string"
      ],
      "AllowedAudioExtensionsNoRenameLen": 0,
      "AllowedBookExtensions": [
        "string"
      ],
      "AllowedBookExtensionsLen": 0,
      "AllowedBookExtensionsNoRename": [
        "string"
      ],
      "AllowedBookExtensionsNoRenameLen": 0,
      "...": "39 more fields"
    },
    "...": "3 more fields"
  }
}
```

</details>

### quality endpoints

Quality rows (resolution, source, codec, audio) and the priorities of each quality profile.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/quality` | List quality patterns |
| POST | `/api/quality` | Add or update a quality pattern |
| GET | `/api/quality/all` | Wanted quality priorities of all profiles |
| GET | `/api/quality/complete` | All quality priorities of all profiles |
| GET | `/api/quality/get/{name}` | Wanted quality priorities of a profile |
| DELETE | `/api/quality/{id}` | Delete a quality pattern |

#### `GET /api/quality`

Returns all rows of the qualities table: the resolution, quality, codec and audio patterns (strings or regex) the parser uses, with their priorities.

Responses: `200` All quality rows (api.Jsondata{data=[]database.Qualities}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "CreatedAt": "string",
      "ID": 0,
      "Name": "string",
      "Priority": 0,
      "QualityType": 0,
      "Regex": "string",
      "Regexgroup": 0,
      "Strings": "string",
      "...": "3 more fields"
    }
  ]
}
```

</details>

#### `POST /api/quality`

Inserts the quality pattern when its id is 0 or unknown, otherwise updates it; then reloads the patterns. Returns the updated qualities list.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `quality` | body | database.Qualities | yes | Quality row to save; an ID that does not exist yet creates a new row |

Responses: `200` All quality rows after the change (api.Jsondata{data=[]database.Qualities}); `400` Save failed (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "CreatedAt": "string",
      "ID": 0,
      "Name": "string",
      "Priority": 0,
      "QualityType": 0,
      "Regex": "string",
      "Regexgroup": 0,
      "Strings": "string",
      "...": "3 more fields"
    }
  ]
}
```

</details>

#### `GET /api/quality/all`

Returns the computed priorities of the wanted combinations of every quality profile.

Responses: `200` Priorities of all quality profiles (api.Jsondata{data=[]parser.Prioarr}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "AudioFormatID": 0,
      "AudioID": 0,
      "CodecID": 0,
      "Priority": 0,
      "QualityGroup": "string",
      "QualityID": 0,
      "ResolutionID": 0
    }
  ]
}
```

</details>

#### `GET /api/quality/complete`

Returns the computed priorities of every resolution/quality/codec/audio combination of every quality profile, including the unwanted ones.

Responses: `200` Every combination with its priority (api.Jsondata{data=[]parser.Prioarr}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "AudioFormatID": 0,
      "AudioID": 0,
      "CodecID": 0,
      "Priority": 0,
      "QualityGroup": "string",
      "QualityID": 0,
      "ResolutionID": 0
    }
  ]
}
```

</details>

#### `GET /api/quality/get/{name}`

Returns the computed priorities of all wanted resolution/quality/codec/audio combinations of one quality profile - the order releases are preferred in.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Quality profile name, e.g. SD |

Responses: `200` Priorities of the quality profile (api.Jsondata{data=[]parser.Prioarr}); `401` Missing or wrong apikey (api.Jsonunauthorized); `404` Quality profile not found (api.Jsonnotfound)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "AudioFormatID": 0,
      "AudioID": 0,
      "CodecID": 0,
      "Priority": 0,
      "QualityGroup": "string",
      "QualityID": 0,
      "ResolutionID": 0
    }
  ]
}
```

</details>

#### `DELETE /api/quality/{id}`

Deletes one row of the qualities table, reloads the patterns and returns the remaining qualities.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes | ID of the qualities row |

Responses: `200` The remaining quality rows (api.Jsondata{data=[]database.Qualities}); `400` Delete failed (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "CreatedAt": "string",
      "ID": 0,
      "Name": "string",
      "Priority": 0,
      "QualityType": 0,
      "Regex": "string",
      "Regexgroup": 0,
      "Strings": "string",
      "...": "3 more fields"
    }
  ]
}
```

</details>

### cache endpoints

In-memory caches: list, rebuild, clear, add and remove entries.

| Method | Path | Summary |
|---|---|---|
| POST | `/api/cache/add` | Add a cache entry |
| DELETE | `/api/cache/clear/{type}` | Clear one cache type |
| GET | `/api/cache/list` | List cache types |
| GET | `/api/cache/refresh` | Rebuild the caches |
| DELETE | `/api/cache/remove/{key}` | Remove a cache entry |
| DELETE | `/api/db/clearcache` | Clear the in-memory caches |

#### `POST /api/cache/add`

Adds an entry to one cache type (see /api/cache/list) - for debugging cache problems.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `cache` | body | api.apiCacheAddJSON | yes | Cache entry data |

Responses: `200` Entry added (api.Jsoncacheadded); `400` Invalid cache type (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "Cache entry added successfully"
}
```

</details>

#### `DELETE /api/cache/clear/{type}`

Removes all entries of one cache type (see /api/cache/list).

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `type` | path | string | yes | Cache type to clear |

Responses: `200` 'Cache type <type> cleared successfully' (api.Jsoncachecleared); `400` Missing or invalid cache type (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "Cache type CacheMovie cleared successfully"
}
```

</details>

#### `GET /api/cache/list`

Returns the available cache types with a description of each.

Responses: `200` Cache types with a description (api.Jsondata{data=api.Jsoncachelist}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": {
    "available_types": [
      "CacheMovie",
      "CacheSeries",
      "CacheDBMovie"
    ],
    "description": {
      "<key>": "string"
    }
  }
}
```

</details>

#### `GET /api/cache/refresh`

Rebuilds all database caches (titles, IDs, files, histories) from the database. The request waits until done.

Responses: `200` Finished (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `DELETE /api/cache/remove/{key}`

Removes one entry, by its key, from the caches.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `key` | path | string | yes | Cache key to remove |

Responses: `200` Entry removed (api.Jsoncacheremoved); `400` Missing cache key (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "Cache entry removed successfully"
}
```

</details>

#### `DELETE /api/db/clearcache`

Clears all in-memory caches (titles, IDs, files, histories). They are rebuilt on the next use or cache refresh.

Responses: `200` Finished (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

### database endpoints

Database maintenance: backup, integrity check, vacuum, cleanup, row deletes, slugs and the IMDB database.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/db/backup` | Back up the database |
| GET | `/api/db/cleanuporphans` | Delete orphaned rows |
| DELETE | `/api/db/clear/{name}` | Delete all rows of a table |
| DELETE | `/api/db/delete/{name}/{id}` | Delete one row of a table |
| GET | `/api/db/integrity` | Check database integrity |
| DELETE | `/api/db/oldjobs` | Delete old job history |
| GET | `/api/db/vacuum` | Vacuum the database |
| GET | `/api/fillimdb` | Rebuild the local IMDB database |
| GET | `/api/slug` | Regenerate URL slugs |

#### `GET /api/db/backup`

Writes a backup of data.db to ./backup/data.db.<migration>.<date>_<time> and removes backups beyond max_database_backups. With database_backup_stop_tasks the scheduler and workers are paused during the backup. The request waits until it is done.

Responses: `200` Finished (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/db/cleanuporphans`

Deletes child rows whose parent rows no longer exist, following the schema's foreign keys (e.g. files of deleted list entries). Returns the number of deleted rows per table.

Responses: `200` Deleted rows per table (api.Jsondata{data=object}); `401` Missing or wrong apikey (api.Jsonunauthorized); `500` Cleanup stopped early (api.Jsonerror)

<details><summary>Example response</summary>

```json
{
  "data": {
    "<key>": 0
  }
}
```

</details>

#### `DELETE /api/db/clear/{name}`

Deletes every row of the given table and vacuums the database. Cannot be undone - make a backup first.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Table name, e.g. job_histories |

Responses: `200` Finished (api.Jsonok); `400` Unknown table (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `DELETE /api/db/delete/{name}/{id}`

Deletes the row with the given id from the given table. Related rows in other tables are not deleted (see /api/db/cleanuporphans).

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Database table to delete from, e.g. movies, dbmovies, series |
| `id` | path | string | yes | Value of the id column of the row to delete |

Responses: `200` Finished (api.Jsonok); `400` Unknown table (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/db/integrity`

Runs SQLite's integrity check on data.db and returns its result lines ('ok' when the database is healthy).

Responses: `200` Result of PRAGMA integrity_check, 'ok' when the database is fine (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `DELETE /api/db/oldjobs`

Deletes job_histories rows created more than the given number of days ago. days=0 deletes nothing.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `days` | query | integer | yes | Keep the jobs of this many days |

Responses: `200` Finished (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` days missing or empty, or a database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/db/vacuum`

Runs SQLite VACUUM on data.db to reclaim free space. Blocks database writes while it runs.

Responses: `200` Finished (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized); `403` Database error (api.Jsonforbidden)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/fillimdb`

Runs init_imdb: downloads the IMDB datasets and rebuilds the local IMDB database (imdb.db). The request waits until it is finished, which can take several minutes.

Responses: `200` Import started in the background (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

#### `GET /api/slug`

Fills the slug columns of all tables that have one. By default only empty slugs are filled; force=true regenerates all of them.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `force` | query | string | no | Set to 'true' to regenerate all slugs, not just empty ones |

Responses: `200` Finished (api.Jsonok); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "ok"
}
```

</details>

### organize endpoints

Organizer tools: test the naming template, organize a folder, and match an album folder to a release.

| Method | Path | Summary |
|---|---|---|
| POST | `/api/album/force-match` | Organize an album folder with a given release |
| POST | `/api/naming` | Test the naming template |
| POST | `/api/structure` | Organize one folder |

#### `POST /api/album/force-match`

Matches a music or audiobook folder against the given MusicBrainz release ID or Audible ASIN instead of searching. With preview it returns the rename plan; otherwise it organizes the folder.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `config` | body | api.apiAlbumForceMatchJSON | yes | Album folder, media group, paths and the release ID to match it to (forced_id); preview=true only shows the result |

Responses: `200` Preview, or the result when apply=true (structure.AlbumForceMatchPreview); `400` Invalid group type, config or folder, or the match failed (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "artist": "string",
  "folder_target": "string",
  "title": "string",
  "tracks": [
    {
      "db_runtime_ms": 0,
      "disc_number": 0,
      "source": "string",
      "target": "string",
      "title": "string",
      "track_number": 0
    }
  ],
  "upgrade": {
    "allowed": true,
    "existing": [
      {}
    ],
    "new_files": 0,
    "new_priority": 0,
    "old_priority": 0
  },
  "year": 0
}
```

</details>

#### `POST /api/naming`

Renders the folder and file name the organizer would use for a movie or series episode of the database, with the media group's naming template and a sample file path. Nothing is moved.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `config` | body | api.apiNameInput | yes | Media group, file path and movie or series ID to build the folder and file name for |

Responses: `200` Parsed file and the generated folder and file name (api.JSONNaming); `400` Media, group or organizer not found, or the file could not be parsed (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "filename": "string",
  "foldername": "string",
  "m": {
    "File": "string",
    "FirstIDX": 0,
    "FirstYearIDX": 0,
    "ListID": 0,
    "Str": "string",
    "TempID": 0,
    "TempTitle": "string",
    "Title": "string",
    "...": "50 more fields"
  }
}
```

</details>

#### `POST /api/structure`

Runs the organizer on one folder: parses and matches the files, then moves and renames them into the library of the given media group and path template (movies and series). Optionally forces a database ID and turns off the runtime check, the disallowed-name check or deleting wrong-language files.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `config` | body | api.apiStructureJSON | yes | Folder to organize, the media group, and the source and target path entries |

Responses: `200` Empty object {} - the organize run finished (object); `400` Media group, path or folder not found (api.Jsonbadrequest); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{}
```

</details>

### parse endpoints

Parse a release name or file the way the searcher and organizer do.

| Method | Path | Summary |
|---|---|---|
| POST | `/api/parse/file` | Parse a file including media info |
| POST | `/api/parse/string` | Parse a release name |

#### `POST /api/parse/file`

Like /api/parse/string, but also reads the file with ffprobe/mediainfo (resolution, codecs, runtime, languages) before computing the quality priority and looking up the database IDs. The path must exist on the server. Returns the parse result.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `toparse` | body | api.apiparse | yes | Release name or file path to parse, and the media group whose settings are used |

Responses: `200` Parsed release information (api.Jsondata{data=database.ParseInfo}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": {
    "File": "string",
    "FirstIDX": 0,
    "FirstYearIDX": 0,
    "ListID": 0,
    "Str": "string",
    "TempID": 0,
    "TempTitle": "string",
    "Title": "string",
    "...": "50 more fields"
  }
}
```

</details>

#### `POST /api/parse/string`

Parses a release or file name like the importer does (title, year, IDs, resolution, quality, codec, audio, ...), computes the quality priority for the given quality profile and looks up the matching database IDs. Returns the parse result and an error, if any. Movies and series only.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `toparse` | body | api.apiparse | yes | Release name or file path to parse, and the media group whose settings are used |

Responses: `200` Parsed release information (api.Jsondataerror{data=database.ParseInfo}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": {
    "File": "string",
    "FirstIDX": 0,
    "FirstYearIDX": 0,
    "ListID": 0,
    "Str": "string",
    "TempID": 0,
    "TempTitle": "string",
    "Title": "string",
    "...": "50 more fields"
  },
  "error": ""
}
```

</details>

### trakt endpoints

Trakt authorization and reading a Trakt user list.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/trakt/authorize` | Get the Trakt authorization URL |
| GET | `/api/trakt/token/{code}` | Store the Trakt authorization code |
| GET | `/api/trakt/user/{user}/{list}` | Read a Trakt user list (auth test) |

#### `GET /api/trakt/authorize`

Returns the URL to open in a browser to authorize this application at Trakt. After approving, pass the shown code to /api/trakt/token/{code}.

Responses: `200` Trakt authorization URL to open in a browser; empty when Trakt is not set up (api.Jsontraktauthurl); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": "https://trakt.tv/oauth/authorize?client_id=abc123&redirect_uri=urn%3Aietf%3Awg%3Aoauth%3A2.0%3Aoob&response_type=code&state=state"
}
```

</details>

#### `GET /api/trakt/token/{code}`

Exchanges the code from the Trakt authorization page for an access token, saves it (config/trakt_token.json) and returns the stored token.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `code` | path | string | yes | Code shown by Trakt after authorizing |

Responses: `200` The stored token; data is null when Trakt is not set up (api.Jsondata{data=apiexternal_v2.OAuthToken}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": {
    "access_token": "string",
    "expiry": "string",
    "refresh_token": "string",
    "scope": "string",
    "token_type": "string"
  }
}
```

</details>

#### `GET /api/trakt/user/{user}/{list}`

Reads a Trakt user list with the stored token and returns the first 10 entries (movies and shows) plus any error - a quick test of the Trakt authorization.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `user` | path | string | yes | Trakt username (slug) that owns the list |
| `list` | path | string | yes | Slug of the user's Trakt list |

Responses: `200` List items, and the error text if Trakt failed (api.Jsondataerror{data=[]trakt.TraktUserListItem}); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "data": [
    {
      "listed_at": "string",
      "movie": {},
      "rank": 0,
      "show": {},
      "type": "string"
    }
  ],
  "error": ""
}
```

</details>

### statistics endpoints

Library, download and worker statistics, and Go runtime statistics.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/debugstats` | Runtime and worker statistics |
| GET | `/api/statistics` | All statistics |
| GET | `/api/statistics/movies` | Movie statistics |
| GET | `/api/statistics/series` | Series statistics |
| GET | `/api/statistics/workers` | Worker statistics |

#### `GET /api/debugstats`

Returns Go runtime information (garbage collector and memory statistics as JSON strings, OS, CPU count, goroutines) and the worker pool statistics. Also returns freed memory to the operating system.

Responses: `200` Runtime and worker statistics (api.Statsresults); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "GC Stats": "string",
  "GOARCH": "string",
  "GOOS": "string",
  "Mem Stats": "string",
  "NumCPU": 0,
  "NumGoroutine": 0,
  "WorkerStats": {
    "ListQueue": {
      "<key>": {}
    },
    "ListSchedule": {
      "<key>": {}
    },
    "WorkerFiles": {},
    "WorkerIndex": {},
    "WorkerIndexRSS": {},
    "WorkerMeta": {},
    "WorkerParse": {},
    "WorkerRSS": {},
    "...": "1 more fields"
  }
}
```

</details>

#### `GET /api/statistics`

Returns all statistics in one response: movies, series, music, books, audiobooks, storage, HTTP requests, workers and system. Gathered with a 30 second limit.

Responses: `200` Statistics (api.OverallStatistics); `401` Missing or wrong apikey (api.Jsonunauthorized); `500` Query failed (api.Jsonerror)

<details><summary>Example response</summary>

```json
{
  "audiobooks": {
    "available": 0,
    "by_list": {
      "<key>": 0
    },
    "by_quality": {
      "<key>": 0
    },
    "missing": 0,
    "quality_reached": 0,
    "total": 0,
    "upgrade_available": 0
  },
  "books": {
    "available": 0,
    "by_list": {
      "<key>": 0
    },
    "by_quality": {
      "<key>": 0
    },
    "missing": 0,
    "quality_reached": 0,
    "total": 0,
    "upgrade_available": 0
  },
  "http": {
    "client_stats": {
      "<key>": {}
    },
    "success_rate": 0,
    "total_clients": 0,
    "total_requests": 0
  },
  "movies": {
    "available_movies": 0,
    "by_list": {
      "<key>": 0
    },
    "by_quality": {
      "<key>": 0
    },
    "missing_movies": 0,
    "quality_reached": 0,
    "total_movies": 0,
    "total_size_bytes": 0,
    "upgrade_available": 0
  },
  "music": {
    "available": 0,
    "by_list": {
      "<key>": 0
    },
    "by_quality": {
      "<key>": 0
    },
    "missing": 0,
    "quality_reached": 0,
    "total": 0,
    "upgrade_available": 0
  },
  "series": {
    "available_episodes": 0,
    "available_series": 0,
    "by_list": {
      "<key>": 0
    },
    "by_quality": {
      "<key>": 0
    },
    "missing_episodes": 0,
    "missing_series": 0,
    "quality_reached": 0,
    "total_episodes": 0,
    "...": "4 more fields"
  },
  "storage": {
    "by_path": {
      "<key>": {}
    },
    "partial": true,
    "total_file_count": 0,
    "total_paths": 0
  },
  "system": {
    "gc_count": 0,
    "go_routines": 0,
    "goarch": "string",
    "goos": "string",
    "last_gc_time": "string",
    "memory_alloc_mb": 0,
    "memory_sys_mb": 0,
    "num_cpu": 0,
    "...": "2 more fields"
  },
  "...": "1 more fields"
}
```

</details>

#### `GET /api/statistics/movies`

Returns the movie library statistics: total, available and missing movies, quality reached, upgrades available, counts per quality and per list, and total size.

Responses: `200` Statistics (api.MovieStatistics); `401` Missing or wrong apikey (api.Jsonunauthorized); `500` Query failed (api.Jsonerror)

<details><summary>Example response</summary>

```json
{
  "available_movies": 0,
  "by_list": {
    "<key>": 0
  },
  "by_quality": {
    "<key>": 0
  },
  "missing_movies": 0,
  "quality_reached": 0,
  "total_movies": 0,
  "total_size_bytes": 0,
  "upgrade_available": 0
}
```

</details>

#### `GET /api/statistics/series`

Returns the series library statistics: series, seasons and episodes (total, available, missing), quality reached, upgrades available, counts per quality and per list, and total size.

Responses: `200` Statistics (api.SeriesStatistics); `401` Missing or wrong apikey (api.Jsonunauthorized); `500` Query failed (api.Jsonerror)

<details><summary>Example response</summary>

```json
{
  "available_episodes": 0,
  "available_series": 0,
  "by_list": {
    "<key>": 0
  },
  "by_quality": {
    "<key>": 0
  },
  "missing_episodes": 0,
  "missing_series": 0,
  "quality_reached": 0,
  "total_episodes": 0,
  "...": "4 more fields"
}
```

</details>

#### `GET /api/statistics/workers`

Returns the statistics of the worker pools (queued, running and finished jobs per pool).

Responses: `200` Worker pool statistics (worker.Stats); `401` Missing or wrong apikey (api.Jsonunauthorized)

<details><summary>Example response</summary>

```json
{
  "ListQueue": {
    "<key>": {
      "Added": "string",
      "ID": 0,
      "Name": "string",
      "Queue": "string",
      "SchedulerID": 0,
      "Started": "string"
    }
  },
  "ListSchedule": {
    "<key>": {
      "Cfgpstr": "string",
      "CronID": 0,
      "CronSchedule": "string",
      "ID": 0,
      "Interval": "string",
      "IsRunning": true,
      "JobFunc": "string",
      "JobID": 0,
      "...": "7 more fields"
    }
  },
  "WorkerFiles": {
    "CompletedTasks": 0,
    "DroppedTasks": 0,
    "FailedTasks": 0,
    "RunningWorkers": 0,
    "SubmittedTasks": 0,
    "SuccessfulTasks": 0,
    "WaitingTasks": 0
  },
  "WorkerIndex": {
    "CompletedTasks": 0,
    "DroppedTasks": 0,
    "FailedTasks": 0,
    "RunningWorkers": 0,
    "SubmittedTasks": 0,
    "SuccessfulTasks": 0,
    "WaitingTasks": 0
  },
  "WorkerIndexRSS": {
    "CompletedTasks": 0,
    "DroppedTasks": 0,
    "FailedTasks": 0,
    "RunningWorkers": 0,
    "SubmittedTasks": 0,
    "SuccessfulTasks": 0,
    "WaitingTasks": 0
  },
  "WorkerMeta": {
    "CompletedTasks": 0,
    "DroppedTasks": 0,
    "FailedTasks": 0,
    "RunningWorkers": 0,
    "SubmittedTasks": 0,
    "SuccessfulTasks": 0,
    "WaitingTasks": 0
  },
  "WorkerParse": {
    "CompletedTasks": 0,
    "DroppedTasks": 0,
    "FailedTasks": 0,
    "RunningWorkers": 0,
    "SubmittedTasks": 0,
    "SuccessfulTasks": 0,
    "WaitingTasks": 0
  },
  "WorkerRSS": {
    "CompletedTasks": 0,
    "DroppedTasks": 0,
    "FailedTasks": 0,
    "RunningWorkers": 0,
    "SubmittedTasks": 0,
    "SuccessfulTasks": 0,
    "WaitingTasks": 0
  },
  "...": "1 more fields"
}
```

</details>

### web-only endpoints

Used by the web interface: these need a login session (and for POST the CSRF token) instead of the apikey, so they cannot be called from Swagger, curl or scripts.

| Method | Path | Summary |
|---|---|---|
| GET | `/api/admin` | [Web only] Web interface (HTML) |
| GET | `/api/admin/statistics` | [Web only] Statistics page (HTML) |
| POST | `/api/admin/table/{name}/delete/{index}` | [Web only] Delete a table row (web interface) |
| POST | `/api/admin/table/{name}/insert` | [Web only] Insert a table row (web interface) |
| POST | `/api/admin/table/{name}/update/{index}` | [Web only] Update a table row (web interface) |

#### `GET /api/admin`

Returns the dashboard of the web interface as HTML; opens the setup wizard while the configuration still has its initial placeholders. Web interface only: needs a login session cookie from /api/login and does not accept the apikey, so it cannot be called from Swagger or with ?apikey=.

Responses: `200` HTML content (string); `401` Unauthorized (api.Jsonerror)

<details><summary>Example response</summary>

```json
"string"
```

</details>

#### `GET /api/admin/statistics`

Returns the statistics dashboard of the web interface as HTML. Web interface only: needs a login session cookie from /api/login and does not accept the apikey, so it cannot be called from Swagger or with ?apikey=.

Responses: `200` Statistics dashboard HTML (string); `500` Internal server error (string)

<details><summary>Example response</summary>

```json
"string"
```

</details>

#### `POST /api/admin/table/{name}/delete/{index}`

Deletes a row of a database table from the web interface's table editor. Web interface only: needs a login session cookie from /api/login plus the session's CSRF token (X-CSRF-Token header), and does not accept the apikey, so it cannot be called from Swagger or with ?apikey=.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Database table, e.g. qualities or movies |
| `index` | path | integer | yes | Value of the id column of the row |

Responses: `200` Result of the delete (api.Jsonoperation); `400` {'success':false,'error':'invalid index'} (api.Jsonoperation)

<details><summary>Example response</summary>

```json
{
  "error": "",
  "success": true
}
```

</details>

#### `POST /api/admin/table/{name}/insert`

Inserts a row into a database table from the web interface's table editor (form or JSON). Web interface only: needs a login session cookie from /api/login plus the session's CSRF token (X-CSRF-Token header), and does not accept the apikey, so it cannot be called from Swagger or with ?apikey=.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Database table, e.g. qualities or movies |
| `data` | body | object | yes | Column values of the row as JSON object, or form fields named field-<column> |

Responses: `200` Result of the insert (api.Jsonoperation); `400` {'success':false,'error':'...'} (api.Jsonoperation)

<details><summary>Example response</summary>

```json
{
  "error": "",
  "success": true
}
```

</details>

#### `POST /api/admin/table/{name}/update/{index}`

Updates a row of a database table from the web interface's table editor. Web interface only: needs a login session cookie from /api/login plus the session's CSRF token (X-CSRF-Token header), and does not accept the apikey, so it cannot be called from Swagger or with ?apikey=.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | path | string | yes | Database table, e.g. qualities or movies |
| `index` | path | integer | yes | Value of the id column of the row |
| `data` | body | object | yes | Column values of the row as JSON object, or form fields named field-<column> |

Responses: `200` Result of the update (api.Jsonoperation); `400` {'success':false,'error':'...'} (api.Jsonoperation)

<details><summary>Example response</summary>

```json
{
  "error": "",
  "success": true
}
```

</details>
