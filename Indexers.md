# Indexer Types

Nothing really different here - only one type

General Parameters - all required!:
* Name: Name of Template
* type: one of the accepted downloader types
* enabled: state of the template - will it be used or not

## Newznab

Works for newznab and torznab

Parameters:
* url: Url of your indexer
* apikey: Apikey for the indexer
* userid (if needed): User id for rss queries
* rss_enabled: Should the indexer be used for RSS queries?
* custom_api (optional): Default: apikey - if the indexer uses a differnet name for the url you can specify it here - ex. for nzbfinder enter api_token
* custom_url (optional): You can also enter the complete url prefix yourself - please make sure to include the apikey - dl, cat, imdb and tvdb will be added - ex: https://server/api?apikey=23333
* custom_rss_url (optional): Specify your RSS Url if needed. ex: https://server/api?apikey=23333
* custom_rss_category (optional): Default: t - You can enter the prefix for the rss category url parameter here - nzbfinder uses id
* add_quotes_for_title_query: Do we need to write queries for strings in Quotes?
* max_rss_entries: How many entries should be returned during a single rss call? Default 100
* rss_entries_loop: How many loops should be made. System will scan the rss feed until it finds the first element from the last scan
* limiter_seconds: After how many seconds will the limiter be reset?
* limiter_calls: How many calls should be possible in a limiter window? limiter_calls in limiter_seconds
* max_age: Maximum age of the releases - skip or set to 0 to ignore
* output_as_json: By Default Nzb Queries return as xml - sometimes json might work better or faster or less resource intensive - try for your self which works best for you or at all. ex jackett as indexer doesn't support json output

Example:
```
[[indexers]]
name="nzbgeek"
type="newznab"
url="https://api.nzbgeek.info"
apikey=""
userid="0"
enabled='true'
rss_enabled='true'
custom_api = '' 
custom_url = '' 
custom_rss_url = ''
custom_rss_category = '' 
add_quotes_for_title_query='false'
max_rss_entries = 100
rss_entries_loop = 5
limiter_seconds=1
limiter_calls=1
max_age=2300
output_as_json='true' 
```