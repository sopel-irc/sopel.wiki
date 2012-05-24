#Jenni / Willie System Requirements
Jenni is designed to run on Linux with Python 2.7. It would probably work in other Unixy OSes. Windows is not currently supported, but we're [looking into it](https://github.com/embolalia/jenni/issues/24).

Jenni can be run with no third-party modules. However, some of the addons do require some modules. If an addon is not installed or blacklisted in your configuration, you do not need its dependencies. Additionally, Jenni's user settings database will require either the MySQLdb or sqlite module, depending on which type of database you use. Below is a listing of some of the addon dependencies.

* [MySQLDB](http://sourceforge.net/projects/mysql-python/)  -  user settings database
* [simplejson](http://pypi.python.org/pypi/simplejson) (included in repository) - dftba, twit
* [feedparser](https://code.google.com/p/feedparser/) - nws
* [pytz](https://launchpad.net/pytz) - remind
* [lxml](https://github.com/lxml/lxml) - xkcd
* [reddit](https://github.com/mellort/reddit_api) - reddit-info