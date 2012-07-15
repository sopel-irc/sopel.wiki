## Basic Commands
| Commands | Example | Purpose |
| ------- | ------- | ------- |
| .bing | .bing John Green | Show the first Bing result |
| .bomb<br>.cutwire | .bomb Tyrope<br>.cutwire blue | Shove a bomb down a user's pants, and watch them try to defuse it |
| .calc<br>.c | .calc 1+1 | Calculates with Google Calculator |
| .chanstat<br>.chanstats | .chanstat | Shows a link to the #YourPants channel stats |
| .commands | .commands | Shows a list of Willie's commands |
| .dice| .dice 1d20+5| Roll a dice using common d20 notation. (supported symbols: dD()+-*/) |
| .duck | .duck Hank Green | Show the first Duck Duck Go result |
| .ety | .ety word | Looks up the etymology of a word |
| .fml | .fml | shows a random entry/message from fmylife.com |
| .gcs | .gcs Hank John | "Google Fight" the given words |
| .gc | .gc Hank Green | Show the total number of Google results |
| .g | .g John Green | Show the first Google result |
| .in | .in 3 hours Go to class | Reminds the user of something after a given time |
| .isup | .isup embolalia.net | Asks isup.me if the given site is available |
| .mangle | .mangle bananas are a tasty fruit | Retranslates message until it's meaningless |
| .ning | .ning embolalia | Shows a link to a Nerdfighter Ning user profile |
| .q | .q | Shows a random quote |
| .rand | .rand 100 200 | Shows a random number between the two given |
| .search | .search Vlogbrothers | Show the first Google, Bing, and Duck Duck Go results |
| .seen | .seen Embolalia | Says when the user was last seen active |
| .shorten | .shorten http://embolalia.net<br>.shorten http://embolalia.net yourcode | Shortens with DFT.BA, using a custom code (if provided) |
| .slap | .slap Tyrope | Attacks a user |
| .suggest | .suggest vlog | Suggest possible searches starting with the given letters |
| .tweet | .tweet message | Tweets the message from @IRCWillie |
| .twitinfo | .twitinfo NerdfighterIRC | Shows twitter stats on the user |
| .twit | .twit NerdfighterIRC | Shows the user's last Twitter message |
| .t | .t<br>.t MST | Displays the time in the given time zone (or GMT, if none is given) |
| .urban | .urban DFTBA | Looks up the urban dictionary definition of a word |
| .version | .version | Shows the current version of jenni that is running |
| .wa | .wa distance from Earth to its moon | Evaluates with Wolfram Alpha |
| .weather | .weather KALB<br>.weather London | Shows weather for a location |
| .why | .why | Gives a random, meaningless answer to "why?" |
| .wik | .wik Baarle-Nassau | Links to, and shows an excerpt of, a Wikipedia article |
| .w | .w defenestration | Looks up a word on Wiktionary |
| .yp | .yp joshua | Shows a link to a YourPants user's profile |
| .yt<br>.youtube | .yt Vlogbrothers<br>.youtube Vlogbrothers | Show the first YouTube search result's video information |
| .ytlast<br>.ytnew | .ytlast vlogbrothers<br>.ytnew hankgames | Show the information of the latest video on the specified youtube channel |
| .<>meter | .awesomemeter Tyrope | Says the user is a pseudorandom percent <whatever> |
| s/ | s/find/replace<br>Embolalia: s/find/replace | Repeats the last thing you or the specified user said, with the first argument replaced by the second |
| Willie, help! | Willie, help! | Shows a brief help message |
| Willie, help <>? | Willie, help calc? | Shows help information for a command |
| Willie, tell<br>Willie, ask | Willie, tell Embolalia I love his bot. | Tells the user the message the next time they're seen |
| Willie, [] <>? | Willie, Parlez-vous français?<br>Willie, fr Parlez-vous français? | Attempts to translate the message, optionally using the specified language |

For information about meeting related commands, see the [Meetbot wiki page](Using-the-meetbot-module).
## Advanced commands
These commands do something a little more specific or complicated.

| Commands | Example | Purpose |
| ------- | ------- | ------- |
| .head | .head http://embolalia.net | Shows the HTTP HEAD information of a page |
| .ip | .ip 66.172.33.23 | Shows information on an IP address |
| .npl | .npl | Show time from NPL (EST only) |
| .o | .o ud ffs | Uses <a href="https://github.com/nslater/oblique/wiki">Oblique</a> |
| .stats | .stats | Shows command usage statistics |
| .title | .title http://embolalia.net | Shows the title of a webpage (this is automatic now) |
| .tld | .tld nl | Shows information on an Internet Top Level Domain |
| .tock | .tock | Show time from USNO (GMT only) |
| .u | .u ‽<br>.u interrobang<br>.u 203d | Shows information on a Unicode character |
| .val | .val http://nerdfighteria.net | Checks a webpage using the W3C Markup Validator. |


## Settings commands
Willie can give you weather and time information based on the location you specify.

To specify your location for **weather**, say "Willie, I live near ICAO", without quotes and substituting ICAO with the <a href="https://en.wikipedia.org/wiki/International_Civil_Aviation_Organization_airport_code">ICAO code</a> for the nearest airport. (You can look this up on Wikipedia. Some other location formats will also work, but this is the most reliable.) For example, "Willie, I live near KALB"

To specify your location for **time**, say "Willie, I'm in the TZ/name timezone", without quotes and substituting TZ/name with the <a href="https://en.wikipedia.org/wiki/List_of_tz_database_time_zones">TZ Database</a> code for your time zone. Short codes, like EST or CET will also work, but the TZDB code will automatically do daylight savings. For example, "Willie, I'm in the America/New_York timezone"

You can set a "topic mask" for a channel with .tmask. A topic mask is a way to easily use the same format for your topic every time. To specify which parts you want to change, put %s. These will be replaced by the arguments you use in .topic. Arguments to .topic have to be separated by ~ and you must provide all of the arguments every time. Here is an example of setting and using a topic mask

.tmask Welcome to #Minecraft! | Survival: %s | Creative: %s

.topic ONLINE % OFFLINE

~~Willie has changed the topic to Welcome to #Minecraft! | Survival: ONLINE | Creative: OFFLINE

## Admin-only commands
These commands are only available to people on Willie's admin list.

| Commands | Example | Purpose |
| ------- | ------- | ------- |
| .ban | .ban Embolalia!*@* | Bans the given hostmask |
| .blocks | untested | Has something to do with blocking users |
| .deop | .deop<br>.deop Tyrope | Removes ChanOps from specified user, or user who sent command |
| .devoice | .devoice<br>.devoice Embolalia | Removes Voice from specified user, or user who sent command |
| .join | .join #YourPants<br>.join #secret password | Make Willie join the specified channel, with the given password (optional) |
| .kickban | .kickban Embolalia Embolalia!*@* reason | Kicks and bans a user and hostmask with the reason |
| .kick | .kick Tyrope<br>.kick Tyrope reason | Kicks the user, with the reason (if given) |
| .me | .me #YourPants barks<br>.me Tyrope barks | Send an ACTION (/me) to the given channel or user |
| .mode | .mode +B<br>.mode -B | Sets the given mode on Willie |
| .msg | .msg #YourPants Hello!<br>.msg Tyrope Hello! | Send a message to the given channel or user |
| .off<br>.on | .off<br>.on | Turns certain AI functions on or off |
| .op | .op<br>.op Tyrope | Gives ChanOps to specified user, or user who sent command |
| .part | .part #YourPants | Make Willie leave the specified channel |
| .py | .py len([1,2,3]) | Evaluates a Python expression |
| .quiet | .quiet Embolalia | Quiets the specified user |
| .quit | .quit | Make Willie quit (owner only) |
| .raw | untested | Send raw output. Completely untested. |
| .tweetwatcher | .tweetwatcher on<br>.tweetwatcher off | Starts or stops watching for new tweets from John and Hank |
| .unban | .unban Embolalia!*@* | Unbans the given hostmask |
| .unquiet | .unquiet Embolalia | Quiets the specified user |
| .voice | .voice<br>.voice Embolalia | Gives Voice to specified user, or user who sent command |
| Willie, reload | Willie, reload calc<br>Willie, reload *<br>Willie, reload ALL THE THINGS | Reloads one or all modules |
| Willie, update | Willie, update calc | Pulls all changes from the Git repository, and reloads the given module |

## Blacklisted, irrelevant, or unsupported
These commands are either blacklisted from Willie, are specific to a channel other than #YourPants, don't quite work, or we just don't know why they're available at all, yet are available in the code.

| Commands | Example | Purpose |
| ------- | ------- | ------- |
| .addpoint<br>.rmpoint | .addpoint<br>.rmpoint Embolalia | Add or remove a karma point |
| .beats | .beats | Displays the current time in Swatch beats |
| .bit | .bit http://bit.ly/t1BRlv | Shows statistics on a bit.ly URL (not currently working) |
| .bytes | .bytes expression | Shows the expression as pretty printed bytes |
| .class | .class OSU CSE 360 | Look up a class with Schedulizer |
| .nws | .nws 43210<br>.nws Franklin, Ohio | Look up weather alerts, warnings, and watches for the given US ZIP code or county |
| .office | .office | Attempts to determine if anyone is in the OSU Open Source Club office |
| .osu | .osu | Shows if classes have been canceled at the Ohio State University |
| .rmuser | .rmuser Embolalia | Remove a user from the karma database |
| .roulette<br>roulette-stop | .roulette<br>.roulette-stop | Play or stop a game of Russian Roulette |
| .scores | .scores | Lists all users and their karma scores |
| .setpoint | .setpoint #YourPants Tyrope 16 2 | Set a user's karma points |
| .snippit | ??? | I'll be perfectly honest here: I'm not sure yet what this does |
| .southpark | .southpark times | Shows upcoming episodes of South Park (use cleartimes and clearnewep to clear cache) |
| .tex | .tex x² | Render a string in LaTeX |
| .twss | .twss | Says a random "That's what she said" joke. Will also respond to a joke when said in channel |
| .uno-help | .uno-help | Links to https://github.com/myano/jenni/wiki/Uno, where you can learn how to use the UNO feature |
| .whois | .whois Tyrope | Shows /whois information for the user |
| .yi | .yi | Shows whether it is currently yi |

Other things: lengthen DFT.BA, note last url by user, makes a few clever responses to a couple things, shows title of a url, shows youtube info, autorejoin when kicked, verifies that members of Admin list are identified with NickServ (untested), set mode +B on connect, 