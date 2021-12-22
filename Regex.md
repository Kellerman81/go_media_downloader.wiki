# Regex Types

General Parameters - all required!:
* Name: Name of Template

## Regex

Specify Required or Rejected Rules for Search jobs

Parameters:
* rejected: Array of regex Strings. If the releases matches any of these it will be ignored
* required: Array of regex Strings. If the releases matches any of these it will be accepted (if not ignored)

Example:
```
[[regex]]
  name = "enseries"
  rejected = ["(?i)(\\b|_)(2160p|810p|360p|pal|ntsc)(\\b|_)", "(?i)(\\b|_)(bonus|trailer|sample)(\\b|_)", "(?i)(\\b|_)extra(s)?(\\b|_)", "(?i)(\\b|_)(ac3)?md(\\b|_)", "(?i)(\\b|_)mic(dubbed)?(\\b|_)", "(?i)(\\b|_)(cd|disc|disk|dvd|part)[ .\\-)]?(1|2|3|4|5|9|r)(\\b|_)", "(?i)(_|-)(a|b|c|d)(\\b|_)", "(?i)(\\b|_)(imageset|getb8|1bet|galaxxxy|asap|3d|buymore)(\\b|_)", "(?i)(\\b|_)(fre|fr|truefr)(nch|sub|subs)?(\\b|_)", "(?i)(\\b|_)ita(lian)?(\\b|_)", "(?i)(\\b|_)spa(nish)?(\\b|_)", "(?i)(\\b|_)rus(ian)?(\\b|_)", "(?i)(\\b|_)(tur|tr)(kish)?(\\b|_)", "(?i)(\\b|_)(dut|nl)(ch)?(\\b|_)", "(?i)(\\b|_)kor(ean|sub|subs)?(\\b|_)", "(?i)(\\b|_)(dan|dk|pol)(ish|sub|subs)?(\\b|_)", "(?i)(\\b|_)swe(dish|sub|subs)?(\\b|_)", "(?i)(\\b|_)heb(rew|sub|subs|dub)?(\\b|_)", "(?i)(\\b|_)(castellano|tamil|hindi|nordic|br|JAPANESE|CHINESE)(\\b|_)", "(?i)(\\b|_)moto(2|3)(\\b|_)", "(?i)(\\b|_)sub(s|bed)?(\\b|_)", "(?i)(\\b|_)cam(rip)?(\\b|_)", "(?i)(\\b|_)(webscr|screener|webscreener|ts|r5|hdcam|hqcam)(\\b|_)", "(?i)(\\b|_)ger(man)?(\\b|_)", "(?i)(\\b|_)(deu|und|wie|der|das|ein|eine)(tsch)?(\\b|_)"]
  required = []
```

### Regex Tips

You can check your Regex filters for example on regex101.com

You can call http://192.168.1.10:9090/api/quality/:name/:config?apikey=mysecure  where :name is the name of the quality template and :config the name of the media group (media.series or media.movies) - this will list all accepted qualities and the priority

Also you can call one of the following urls to list all accepted and rejected releases and the reason. - :id is the id of the movie or episode
* http://192.168.1.10:9090/api/series/episodes/search/list/:id?apikey=mysecure
* http://192.168.1.10:9090/api/movies/search/list/:id?apikey=mysecure
* http://192.168.1.10:9090/api/movies/rss/search/list/:config?apikey=mysecure
* http://192.168.1.10:9090/api/series/rss/search/list/:config?apikey=mysecure