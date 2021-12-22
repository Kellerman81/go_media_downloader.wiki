# Scheduler Types

General Parameters - all required!:
* Name: Name of Template

Warning: A Template with the Name "Default" must exist!

## Scheduler

Define your wanted intervals for all the possible jobs.

Cron Format: "seconds minutes hours days month 'day of week'"

Cron Advice: You can use Ranges "12-14" or multiple elements "12,14,16" or "*/3" for every 3 hours for example

Interval Format: "'number''string'" String has to be "m" for Minutes, "h" for Hours or "d" for days - ex. "8h" for every 8 hours

For jobs running only every few days I suggest to use cron since interval jobs look at the start time and cron jobs at the date.

Skip or leave empty to disable the scheduler

Parameters all also possible with cron_ for cron scheduler instead of interval scheduler - you can also combine both - if a job is already running and a new one should start of the same type it will be ignored:
* interval_feeds: Interval your feeds will be queried
* interval_feeds_refresh_movies: Interval when an incremental meta data refresh will be run on movies
* interval_feeds_refresh_movies_full: Interval when a full meta data refresh will be run on movies
* interval_feeds_refresh_series: Interval when an incremental meta data refresh will be run on series
* interval_feeds_refresh_series_full: Interval when a full meta data refresh will be run on series
* interval_imdb: Interval in which your imdb database will be refreshed. Don't do it to fast it will be slow on non SSD systems - For me it takes 3 to 10 minutes to build
* interval_indexer_missing/upgrade: Interval in which we will perform an incremental release scan for missing or upgradable entries (only searches for imdbid or thetvdbid)
* interval_indexer_missing/upgrade_full: Interval in which we will perform an full release scan for missing or upgradable entries (a lot of api calls!) (only searches for imdbid or thetvdbid)
* interval_indexer_missing/upgrade_title: Interval in which we will perform an incremental release scan for missing or upgradable entries (also searches for titles)
* interval_indexer_missing/upgrade_full_title: Interval in which we will perform an full release scan for missing or upgradable entries (also searches for titles)
* interval_rss: Interval in which we will do a RSS call to look for newly added stuff
* interval_scan_data: Interval in which we will look into the target folders for added stuff
* interval_scan_data_missing: Interval in which we will look into the target folders for missing stuff
* interval_scan_data_import: Interval in which we will look into the source folders for new stuff to put into the target folders
* interval_database_backup: Interval in which we will perform a backup of the database - will be saved to /Backup/
* interval_database_check: Interval in which we will perform an integrity check of the database - the program will shutdown if an error is detected

Example:
```
[[scheduler]]
  cron_feeds = "0 0 */8 * * *"
  cron_feeds_refresh_movies = ""
  cron_feeds_refresh_movies_full = ""
  cron_feeds_refresh_series = ""
  cron_feeds_refresh_series_full = ""
  cron_imdb = ""
  cron_indexer_missing = ""
  cron_indexer_missing_full = ""
  cron_indexer_missing_full_title = "0 0 9 3,13,27 * *"
  cron_indexer_missing_title = "0 */90 * * * *"
  cron_indexer_rss = "0 */15 * * * *"
  cron_indexer_upgrade = ""
  cron_indexer_upgrade_full = ""
  cron_indexer_upgrade_full_title = "0 0 8 4 * *"
  cron_indexer_upgrade_title = "0 0 */3 * * *"
  cron_scan_data = "0 0 */1 * * *"
  cron_scan_data_import = "0 */15 * * * *"
  cron_scan_data_missing = "0 0 2 */3 * *"
  interval_feeds = ""
  interval_feeds_refresh_movies = ""
  interval_feeds_refresh_movies_full = ""
  interval_feeds_refresh_series = ""
  interval_feeds_refresh_series_full = ""
  interval_imdb = ""
  interval_indexer_missing = ""
  interval_indexer_missing_full = ""
  interval_indexer_missing_full_title = ""
  interval_indexer_missing_title = ""
  interval_indexer_rss = ""
  interval_indexer_upgrade = ""
  interval_indexer_upgrade_full = ""
  interval_indexer_upgrade_full_title = ""
  interval_indexer_upgrade_title = ""
  interval_scan_data = ""
  interval_scan_data_import = ""
  interval_scan_data_missing = ""
  interval_database_backup = "8h"
  interval_database_check = "4h"
  name = "Default"
```


### Cron Examples
* cron_feeds="0 0 2 * * *" to update the feeds at 2 in the morning
* cron_feeds="0 0 2,11 * * *" to update the feeds at 2 and 11 in the morning
* cron_feeds="0 0 5 * * sat" to update the feeds at 5 every saturday
* cron_feeds="0 */15 * * * *" to update the feeds every 15 minutes
* cron_feeds="0 0 0 1 * *" to update the feeds once a month
* 0 */15 12-16 * * sat == Every 15 minutes, between 12:00 PM and 04:59 PM, only on Saturday
* 0 0 11 * * 7#4 == At 11:00 AM, on the fourth Sunday of the month
* 0 0 11 * * 7L == At 11:00 AM, on the last Sunday of the month

Cron Definition: https://en.wikipedia.org/wiki/Cron  
Cron Tester: https://www.jstoolset.com/cron