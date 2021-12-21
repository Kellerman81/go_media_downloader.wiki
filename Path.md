# Path Types

Nothing really different here - only one type

General Parameters - all required!:
* Name: Name of Template
* type: one of the accepted downloader types
* enabled: state of the template - will it be used or not

## Path

Parameters:
* allowed_video_extensions: Array of Video extension to only import/scan
* allowed_video_extensions_no_rename: Array of Video extension to only import/scan - for a import job here the video file will not be renamed. Works on target path template
* allowed_other_extensions: Array of Other extensions to also import
* allowed_other_extensions_no_rename: Array of Other extensions to also import- for a import job here the file will not be renamed. Works on target path template
* disallowed: Array of path elements which are not allowed for a import job. Works on target path template
* delete_disallowed: If a disallowed element was found - should the source be deleted (whole folder!). Works on target path template
* blocked: Array of files to skip
* min_size: Minimum Release size for indexer scans in MB. Works on source path template
* max_size: Maximum Release size for indexer scans in MB. Works on source path template
* min_video_size: Minimum Video file size for imports in MB. Works on target path template
* check_runtime: Should the Video file runtime be checked for imports? Might cause some releases to be not imported - also it will not import a release splitted into two or more files. Works on target path template
* max_runtime_difference: Number of minutes the release is allowed to be different (+ and -). Works on target path template
* delete_wrong_runtime: Should releases with a wrong runtime be deleted. Works on target path template
* upgrade: If you enter true here old video files will be removed after the new one is imported. Works on target path template
* use_presort: Do you want to use a Presort folder (prevents overwrite of files) - make sure to set upgrade to false if this is true!. Works on target path template
* presort_folder_path: Enter the presort folder path here. Works on target path template
* move_replaced: Should old files be moved to some kind of archive?. Works on target path template
* move_replaced_target_path: The path of that archive. Works on target path template
* allowed_languages: Array of language strings accepted as return from fprobe - don't forget to enter '' since some releases don't have a language identifier
* delete_wrong_language: Should Releases with a wrong language be deleted? Works on target path template
* cleanup_size_mb: If the folder has a size of x MB or lower it will be deleted. Works on source and target path template
* upgrade_scan_interval: Number of days to be between every upgrade scan. Oldest Scan date will be scanned first
* missing_scan_interval: Number of days to be between every missing scan. Oldest Scan date will be scanned first
* missing_scan_release_date_pre: Number of days before the release we want to start scanning for it. 0 = disabled=all will be scanned

Example:
```
[[paths]]
name="path"
path='/folder'
allowed_video_extensions=['.avi','.mkv','.mp4','.divx','.m4v','.mpg'] 
allowed_other_extensions=['.idx','.sub','.srt'] 
allowed_video_extensions_no_rename=[]
allowed_other_extensions_no_rename=[] 
disallowed=['codec.exe','setup.exe','/codec/','\codec\','If_you_get_error','password','cd1','cd2']
blocked=["!old","@Recycle",".@__thumb"]
min_size = 70
max_size = 1500
upgrade='true'
upgrade_scan_interval = 3
missing_scan_interval = 1
missing_scan_release_date_pre = 5min_video_size = 70
cleanup_size_mb=25
allowed_languages=['German','Deutsch','deu','ger','']
delete_disallowed=false
delete_wrong_language=false
move_replaced=false
move_replaced_target_path="/media/movies/!replaced"
check_runtime = 'true'
max_runtime_difference = 15
delete_wrong_runtime = false
use_presort=false
presort_folder_path="/media/movies_presort"
```