Apache has a "feature" of declaring a iso8859-1 charset when redirecting pages, e.g. in static setups where /subdir gets redirected to /subdir/index.htm.

This might cause problems in character set detection, so make sure to manually set the correct charset also for these cases.

More info at https://bz.apache.org/bugzilla/show_bug.cgi?id=65699
and
https://github.com/linkchecker/linkchecker/issues/554