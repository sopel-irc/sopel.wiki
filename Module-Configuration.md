This page contains documentation for all modules within Willie's main
modules directory. If you have added modules without rebuilding the
documentation, or are using a secondary modules directory, those modules
will not be shown here.

Modules
=======
url
---
| [url] | example | purpose |
| ---- | ------- | ------- |
| exclude | https?://git\.io/.* | A list of regular expressions for URLs for which the title should not be shown. |
| exclusion_char | ! | A character (or string) which, when immediately preceding a URL, will stop the URL's title from being shown. |
bucket
------
This module has configuration options that are not documented. Go bludgeon the author.
github
------
| [github] | example | purpose |
| -------- | ------- | ------- |
    | Oauth_token | 5868e7af57496cc3ae255868e7af57496cc3ae25 | The OAuthentication token to connect to your github repo |
| repo | embolalia/willie | The GitHub repo you're working from. |
meetbot
-------
This module has configuration options that are not documented. Go bludgeon the author.
radio
-----
| [radio] | example | purpose |
| ------- | ------- | ------- |
    | URL | http://127.0.0.1:8000/ | URL to the ShoutCAST administration page |
| sID | 1 | Stream ID (only required for multi-stream servers.) |
twit
----
These values are all found by signing up your bot at
[api.twitter.com](http://api.twitter.com).

| [twitter] | example | purpose |
| --------- | ------- | ------- |
| consumer_key | 09d8c7b0987cAQc7fge09 | OAuth consumer key |
| consumer_secret | LIaso6873jI8Yasdlfi76awer76yhasdfi75h6TFJgf | OAuth consumer secret |
| access_token | 564018348-Alldf7s6598d76tgsadfo9asdf56uUf65aVgdsf6 | OAuth access token |
| access_token_secret | asdfl7698596KIKJVGvJDcfcvcsfdy85hfddlku67 | OAuth access token secret |