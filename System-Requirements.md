Willie is designed to run on Linux with Python 2.7. It would probably work in other Unixy OSes, and partially works on Windows.

Willie has no external dependencies, besides Python. However, some of the modules do have dependencies. If you don't want to use a specific module, you do not need its dependencies. Additionally, Willie's user settings database will require either the MySQLdb or sqlite module, depending on which type of database you use. Below is a listing of some of the module dependencies.

* [feedparser](https://code.google.com/p/feedparser/) - nws, rss, weather
* [pytz](https://launchpad.net/pytz) - remind, clock, seen, tell
* [lxml](https://github.com/lxml/lxml) - xkcd, weather
* [praw](https://github.com/praw-dev/praw) - reddit-info
* [enchant](http://packages.python.org/pyenchant/) - spellcheck
* [pygeoip](https://github.com/appliedsec/pygeoip) - ip. You will also need the appropriate database files, which Willie will download automatically if they are not found.

Most of these packages can be installed via your Linux distribution's software repository, or through the `pip` command (which is also probably in your repo). If you install Willie through your distribution's package manager (on Fedora or Arch), all of these dependencies will be installed for you.

To support Willie's database, you must have support for either MySQL or SQLite, depending on which database type you want to use.