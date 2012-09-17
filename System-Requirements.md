Willie is designed to run on Linux with Python 2.7. It would probably work in other Unixy OSes, and partially works on Windows.

Willie has no external dependencies, besides Python. However, some of the modules do have dependencies. If you don't want to use a specific module, you do not need its dependencies. Additionally, Willie's user settings database will require either the MySQLdb or sqlite module, depending on which type of database you use. Below is a listing of some of the module dependencies.

* [MySQLDB](http://sourceforge.net/projects/mysql-python/)  - bucket, optionally for preferences db
* [feedparser](https://code.google.com/p/feedparser/) - nws, rss
* [pytz](https://launchpad.net/pytz) - remind
* [lxml](https://github.com/lxml/lxml) - xkcd
* [reddit](https://github.com/mellort/reddit_api) - reddit-info
* enchant - spellcheck
* tweepy - twitter