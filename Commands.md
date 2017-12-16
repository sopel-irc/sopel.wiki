### This list is very very out of date

It is not maintained. The best way to get the list of available commands is with the `.commands` command.

Help on individual commands can be invoked by using `.help` and the command name (without the dot on the command name).

----

| Commands | Purpose | Example | Module |
| -------- | ------- | ------- | ------ |
| .ban | <br />    This give admins the ability to ban a user.<br />    The bot must be a Channel Operator for this command to work.<br />     |  | adminchannel |
| .bing | Queries Bing for the specified input. | .bing swhack | search |
| .blocks | <br />    Manage sopel's blocking features.<br />    https://github.com/sopel-irc/sopel/wiki/Making-Sopel-ignore-people<br />     |  | coretasks |
| .bytes | Show the input as pretty printed bytes. | .bytes ㋡ | codepoints |
| .c<br />.calc | Google calculator. | .c 5 + 3 | calc |
| .chairs | <br />    Set the meeting chairs.<br />    https://github.com/sopel-irc/sopel/wiki/Using-the-meetbot-module<br />     | .chairs Tyrope Jason elad | meetbot |
| .commands | Return a list of Willie's commands |  | help |
| .roll<br />.dice<br />.d | <br />    .dice <formula> - Rolls dice using the XdY format, also does basic math and<br />    drop lowest (XdYvZ).<br />     |  | dice |
| .duck<br />.ddg | Queries Duck Duck Go for the specified input. |  | search |
| .endmeeting | <br />    End a meeting.<br />    https://github.com/sopel-irc/sopel/wiki/Using-the-meetbot-module<br />     | .endmeeting | meetbot |
| .ety | Look up the etymology of a word | .ety word | etymology |
| .twitinfo | Show information about the given Twitter account | .twitinfo aplsuk | twit |
| .tweet | Tweet with Willie's account. Admin-only. | .tweet Hello World! | twit |
| .findissue<br />.findbug | Search for a GitHub issue by keyword or ID. usage: .findissue search keywords/ID (optional) You can specify the first keyword as "CLOSED" to search closed issues. |  | github |
| .fucking_weather<br />.fw | *No documentation found.* |  | fuckingweather |
| .g<br />.google | Queries Google for the specified input. | .g swhack | search |
| .gc | Returns the number of Google results for the specified input. | .gc extrapolate | search |
| .gcs<br />.comp | Compare the number of Google search results | .gcs foo bar | search |
| .countdown | <br />    .countdown <year> <month> <day> - displays a countdown to a given date.<br />     |  | countdown |
| .tld | Show information about the given Top Level Domain. |  | tld |
| .twit | Show the last tweet by the given user | .twit aplusk | twit |
| .iplookup<br />.ip | IP Lookup tool | .iplookup 8.8.8.8 | ip |
| .isop | Show if you are an operator in the current channel |  | adminchannel |
| .makeissue<br />.makebug | Create a GitHub issue, also known as a bug report. Syntax: .makeissue Title of the bug report |  | github |
| .isup | isup.me website status checker |  | isup |
| .kick | <br />    Kick a user from the channel.<br />     |  | adminchannel |
| .kickban<br />.kb | <br />   This gives admins the ability to kickban a user.<br />   The bot must be a Channel Operator for this command to work<br />   .kickban [#chan] user1 user!*@* get out of here<br />    |  | adminchannel |
| .listops | <br />    List channel operators in the given channel, or current channel if none is<br />    given.<br />     |  | coretasks |
| .rss |  .rss operation channel site_name url -- operation can be either 'add', 'del', or 'list' no further operators needed if 'list' used  |  | rss |
| .mangle | Repeatedly translate the input until it makes no sense. |  | translate |
| .action | <br />    Log an action in the meeting log<br />    https://github.com/sopel-irc/sopel/wiki/Using-the-meetbot-module<br />     | .action elad will develop a meetbot | meetbot |
| .agreed | <br />    Log an agreement in the meeting log.<br />    https://github.com/sopel-irc/sopel/wiki/Using-the-meetbot-module<br />     | .agreed bowties are not cool | meetbot |
| .info | <br />    Log an informational item in the meeting log<br />    https://github.com/sopel-irc/sopel/wiki/Using-the-meetbot-module<br />     | .info all board members present | meetbot |
| .link | <br />    Log a link in the meeting log.<br />    https://github.com/sopel-irc/sopel/wiki/Using-the-meetbot-module<br />     | .link http://example.com | meetbot |
| .subject | <br />    Change the meeting subject.<br />    https://github.com/sopel-irc/sopel/wiki/Using-the-meetbot-module<br />     | .subject roll call | meetbot |
| .mangle2 |  Research version of mangle  |  | translate |
| .movie<br />.imdb | <br />    Returns some information about a movie, like Title, Year, Rating, Genre and IMDB Link.<br />     | .movie Movie Title | movie |
| .nws |  Look up weather watches, warnings, and advisories.  |  | nws |
| .o<br />.urban | Call a webservice. | .o servicename arg1 arg2 arg3 | oblique |
| .part | Part the specified channel. This is an admin-only command. | .part #example | admin |
| .py | Evaluate a Python expression. | .py len([1,2,3]) | calc |
| .quiet | <br />    This gives admins the ability to quiet a user.<br />    The bot must be a Channel Operator for this command to work<br />     |  | adminchannel |
| .quit | Quit from the server. This is an owner-only command. |  | admin |
| .radio |  Radio functions, valid parameters: on, off, song, now, next, soon, stats.  |  | radio |
| .rand | .rand <arg1> <arg2> - Generates a random integer between <arg1> and <arg2>. |  | rand |
| .redditor | Show information about the given Redditor |  | reddit-info |
| .newoplist |  If you need to use this, then it means you found a bug  |  | coretasks |
| .in | Gives you a reminder in the given amount of time. | .in 3h45m Go to class | remind |
| .roulette | Play a game of Russian Roulette |  | roulette |
| .roulette-stop | Reset a game of Russian Roulette |  | roulette |
| .search | Searches Google, Bing, and Duck Duck Go. | .search nerdfighter | search |
| .seen | Reports when and where the user was last seen. |  | seen |
| .tmask | <br />    Set the mask to use for .topic in the current channel. %s is used to allow<br />    substituting in chunks of text.<br />     |  | adminchannel |
| .showmask | Show the topic mask for the current channel. |  | adminchannel |
| .title | Show the title of a URL |  | url |
| .slap<br />.slaps | .slap <target> - Slaps <target> |  | slap |
| .snippet | *No documentation found.* |  | oblique |
| .spellcheck<br />.spell | <br />    Says whether the given word is spelled correctly, and gives suggestions if<br />    it's not.<br />     | .spellcheck stuff | spellcheck |
| .startmeeting | <br />    Start a meeting.<br />    https://github.com/sopel-irc/sopel/wiki/Using-the-meetbot-module<br />     | .startmeeting title or .startmeeting | meetbot |
| .startrss |  Begin reading RSS feeds  |  | rss |
| .suggest | Suggest terms starting with given input |  | search |
| .t<br />.time | Returns the current time. | .t UTC | clock |
| .topic | <br />    This gives ops the ability to change the topic.<br />     |  | adminchannel |
| .tr | Translates a phrase, with an optional language hint. |  | translate |
| .u | Look up unicode information. | .u 203D | codepoints |
| .unban | <br />    This give admins the ability to unban a user.<br />    The bot must be a Channel Operator for this command to work.<br />     |  | adminchannel |
| .unquiet | <br />   This gives admins the ability to unquiet a user.<br />   The bot must be a Channel Operator for this command to work<br />    |  | adminchannel |
| .channeltz | <br />    Set the preferred time zone for the channel.<br />     |  | clock |
| .setchanneltimeformat<br />.setctf | <br />    Sets your preferred format for time. Uses the standard strftime format. You<br />    can use http://strftime.net or your favorite search engine to learn more.<br />     | .settf %FT%T%z | clock |
| .settz | <br />    Set your preferred time zone. Most timezones will work, but it's best to<br />    use one from http://dft.ba/-tz<br />     |  | clock |
| .settimeformat<br />.settf | <br />    Sets your preferred format for time. Uses the standard strftime format. You<br />    can use http://strftime.net or your favorite search engine to learn more.<br />     | .settf %FT%T%z | clock |
| .setlocation<br />.setwoeid | Set your default weather location. | .setlocation Columbus, OH | weather |
| .version | Display the latest commit version, if Willie is running in a git repo. |  | version |
| .wa | Wolfram Alpha calculator | .wa circumference of the sun * pi | calc |
| .weather | .weather location - Show the weather at the given location. | .weather London | weather |
| .wiki<br />.wik<br />.w | Look up something on Wikipedia |  | wikipedia |
| .wt<br />.define<br />.dict | Look up a word on Wiktionary. | .wt bailiwick | wiktionary |
| .xkcd | <br />    .xkcd - Finds an xkcd comic strip. Takes one of 3 inputs:<br />    If no input is provided it will return a random comic<br />    If numeric input is provided it will return that comic<br />    If non-numeric input is provided it will return the first google result for those keywords on the xkcd.com site<br />     |  | xkcd |
| .ytlast<br />.ytnew<br />.ytlatest | *No documentation found.* | .ytlast vlogbrothers | youtube |
| .yt<br />.youtube | Search YouTube | .yt how to be a nerdfighter FAQ | youtube |
