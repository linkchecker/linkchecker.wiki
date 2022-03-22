Apache has a "feature" of declaring a iso8859-1 charset when redirecting pages, e.g. in static setups where /subdir gets redirected to /subdir/index.htm.

Additionally, the charset is not set on the default page ("/", an alias to index.htm).

This might cause problems in character set detection when using special characters in links in those pages, so make sure to manually set the correct charset also for these cases.

More info at https://bz.apache.org/bugzilla/show_bug.cgi?id=65699, https://bz.apache.org/bugzilla/show_bug.cgi?id=65974
and
https://github.com/linkchecker/linkchecker/issues/554

Using
```
# AddDefaultCharset UTF-8 does not solve this!
Header always edit Content-Type iso-8859-1 utf-8
# the front page has no charset set at all!
Header always edit Content-Type  "text/html$" "text/html; charset=utf-8"
```
fixes it for the time being.