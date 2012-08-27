Willie is designed to run on Linux with Python 2.7, though Python 2.6 will work for most features. It would probably work in other Unixy OSes, and seems to work on Windows too.

Willie has no external dependencies, besides Python. However, some of the modules do have dependencies. If a module is not installed or blacklisted in your configuration, you do not need its dependencies. Additionally, Willie's user settings database will require either the MySQLdb or sqlite module, depending on which type of database you use. Below is a listing of some of the module dependencies.

* [MySQLDB](http://sourceforge.net/projects/mysql-python/)  -  user settings database, bucket
* [simplejson](http://pypi.python.org/pypi/simplejson) (included in repository) - dftba, twit
* [feedparser](https://code.google.com/p/feedparser/) - nws
* [pytz](https://launchpad.net/pytz) - remind
* [lxml](https://github.com/lxml/lxml) - xkcd
* [reddit](https://github.com/mellort/reddit_api) - reddit-info