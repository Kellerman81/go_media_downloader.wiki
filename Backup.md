# Backup targets

Backup targets copy new files of your media groups to a cloud storage, a NAS or another disk. The copying is done by [rclone](https://rclone.org), which supports S3 and S3-compatible storage (AWS, MinIO, Wasabi, Backblaze B2, Cloudflare R2, …), SFTP, FTP, WebDAV, Google Drive, OneDrive, Box, Azure Blob, Dropbox and many more. A target can also delete the local file after the copy, to keep only the cloud copy.

## Setup

1. rclone: the Docker image contains it, so leave **rclone_path** (General → External Tools) empty. Without Docker, install rclone yourself (from [rclone.org](https://rclone.org/downloads/) or your distribution's packages) and leave **rclone_path** empty when `rclone` is in PATH, else set the path to the binary (**Find** looks for it). To use another rclone version in Docker, put that binary into a mounted folder (for example `/config/rclone`) and set **rclone_path** to it.
2. Create the remotes on the Backup configuration page (Configuration → Backup), in the panel **Cloud storages (rclone remotes)**: enter a name, choose the storage type, and the form shows that type's settings (for S3, choosing the provider shows only the settings of that provider; rarely needed ones are under *Advanced settings*). **Create remote** writes it into the rclone config file, passwords obscured as rclone does. **Test** lists the remote's top level, **Delete** removes it. The list shows how to use a remote in a target (`mys3:<folder>`). Storages that log in through a browser (Google Drive, OneDrive, Box, Dropbox, …) need a token: run `rclone authorize "drive"` (the type's name) on a computer with a browser and paste what it prints between `{` and `}` into the **token** field; the form says so for these types. You can still use `rclone config` instead, or copy an existing file.
   The config file is **rclone_config** (General → External Tools). Empty: `config/rclone.conf` in the app's config folder (in Docker inside the mounted config folder, so the remotes survive an update of the container), unless that file doesn't exist and rclone's default file (`~/.config/rclone/rclone.conf`) does: then that one, so an existing setup keeps working.
3. Add a target under **Configuration → Backup**, then press **Test** on the **Backups** page (Library Tasks → Backups). Test creates the remote folder if it is missing and lists it.

## Settings ([[backup]])

* **name**: The target's name. Renaming a target starts it anew, so its files are copied again.
* **enabled**: Copy files to this target. Default: `false`
* **remote**: Where the files go, as rclone writes it: `<remote>:<path>` with a remote of the config file (`b2:my-bucket/media`, `gdrive:Backup/Media`), an rclone connection string (`:sftp,host=nas.local,user=me:/backup`) or a local folder.
* **media_groups**: The media groups whose library files (`data` folders) are copied, for example `["movie_EN", "serie_EN"]`. Possible groups: movies, series, music, audiobooks, books and comics. Below the remote every group gets a folder with its name, and the files keep their paths below the group's library folder: `<remote>/movie_EN/Title (2020)/Title (2020).mkv`.
* **copy_after_days**: Days after a file was added to the library before it is copied, for example to wait until an upgrade has replaced it. `0`: at the next run. Default: `0`
* **backup_existing**: Off: only files added after the target's first run are copied. On: every file of the groups is copied, at most 500 new files queued per run, so a big library takes a while. Default: `false`
* **remove_local**: Delete the local file after the copy (see below). Default: `false`
* **remove_local_after_days**: With `remove_local`: days after the copy before the local file is deleted. `0`: in the same run. Default: `0`
* **bwlimit**: Bandwidth limit of the uploads, passed to rclone as `--bwlimit`: a rate (`10M` = 10 MiB/s) or a timetable (`08:00,2M 23:00,off`). Empty: no limit.

```toml
[[backup]]
name = "Cloud"
enabled = true
remote = "b2:my-bucket/media"
media_groups = ["movie_EN", "serie_EN"]
copy_after_days = 7
remove_local = false
bwlimit = "08:00,5M 23:00,off"
```

## How it works

* The job **Run Backups** runs every hour while a target is enabled. **Run now** on the Backups page starts it at once.
* Each file is copied together with the files beside it that share its name: subtitles, `.nfo`, lyrics.
* A failed copy is tried again in the next runs, up to 5 times. After that it shows as failed, and **Retry failed** lets it run again. The log and the Backups page say why it failed.
* A file that is gone before its copy (an upgrade replaced it, or it was deleted) leaves the queue. The upgrade's new file is copied as a new file. The old copy stays on the remote.
* **Removing local files**: before deleting, rclone checks that the remote copy exists with the same size. Then the local file and its files of the same name are deleted. The file's record is removed, and the movie, episode, album, audiobook, book or comic is marked *don't search* and *don't upgrade*, so it isn't downloaded again. The Library shows it without a file. The Backups page lists where each file went (also in the database table `backup_files`).
* The Backups page shows per target the waiting, copied, locally removed and failed files, the last run and the newest 30 files. The **Config Check** reports enabled targets without media groups and a missing rclone.
