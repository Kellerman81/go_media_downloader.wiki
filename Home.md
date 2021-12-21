Welcome to the go_media_downloader wiki!

Before the first run you have to define your configuration (config.toml) - this wiki will hopefully help with that

Steps: You can rearrange as much as you want.
* Define your general settings -> [General](https://github.com/Kellerman81/go_media_downloader/wiki/General)

* Define your groups - do you want to use the software for movies and/or series -> [Groups](https://github.com/Kellerman81/go_media_downloader/wiki/Groups)

* Define your paths - where do you want to download media to - where is your media located -> [Paths](https://github.com/Kellerman81/go_media_downloader/wiki/Path)

* Define your lists - where do you manage your wanted entries -> [Lists](https://github.com/Kellerman81/go_media_downloader/wiki/Lists)

* Define your qualities -> [Qualities](https://github.com/Kellerman81/go_media_downloader/wiki/Qualities)

* Define your indexers - where do you want to search for releases -> [Indexers](https://github.com/Kellerman81/go_media_downloader/wiki/Indexers)

* Define your regex - which releases do you want to filter out -> [Regex](https://github.com/Kellerman81/go_media_downloader/wiki/Regex)

* Define your downloaders - which software do you use for your donwloads -> [Downloader](https://github.com/Kellerman81/go_media_downloader/wiki/Downloader)

* Define your schedulers - when and how often do you want to run stuff -> [Scheduler](https://github.com/Kellerman81/go_media_downloader/wiki/Scheduler)

If you change your configuration after the start by editing the file you have to tell it to reload - Use http://'server':'port'/api/config/refresh?apikey='apikey'

Also after the start you can check your priorities of the qualities: http://'server':'port'/api/quality/'qualitytemplatename'/'groupname'?apikey='apikey'