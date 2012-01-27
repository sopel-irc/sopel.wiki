## Basic Commands
| Commands | Example | Purpose |
| ------- | ------- | ------- |
| .calc<br>.c | .calc 1+1 | Calculates with Google Calculator |
| .wa | .wa distance from Earth to its moon | Evaluates with Wolfram Alpha |
| .t | .t<br>.t MST | Displays the time in the given time zone (or GMT, if none is given) |
| .shorten | .shorten http://embolalia.net<br>.shorten http://embolalia.net yourcode | Shortens with DFT.BA, using a custom code (if provided) |
| .ety | .ety word | Looks up the etymology of a word |
| .urban | .urban DFTBA | Looks up the urban dictionary definition of a word |
| s/ | s/find/replace<br>Embolalia: s/find/replace | Repeats the last thing you or the specified user said, with the first argument replaced by the second |
| Willie, help <>? | Willie, help calc? | Shows help information for a command |
| .commands | .commands | Shows a list of Willie's commands |
| Willie, help! | Willie, help! | Shows a brief help message |
| .isup | .isup embolalia.net | Asks isup.me if the given site is available |
| .in | .in 3 hours Go to class | Reminds the user of something after a given time |
| .g | .g John Green | Show the first Google result |
| .gc | .gc Hank Green | Show the total number of Google results |
| .gcs | .gcs Hank John | "Google Fight" the given words |
| .bing | .bing John Green | Show the first Bing result |
| .duck | .duck Hank Green | Show the first Duck Duck Go result |
| .search | .search Vlogbrothers | Show the first Google, Bing, and Duck Duck Go results |
| .yt<br>.youtube | .yt Vlogbrothers<br>.youtube Vlogbrothers | Show the first YouTube search result's video information |
| .suggest | .suggest vlog | Suggest possible searches starting with the given letters |
| .seen | .seen Embolalia | Says when the user was last seen active |
| Willie, tell<br>Willie, ask | Willie, tell Embolalia I love his bot. | Tells the user the message the next time they're seen |
| Willie, [] <>? | Willie, Parlez-vous français?<br>Willie, fr Parlez-vous français? | Attempts to translate the message, optionally using the specified language |
| .mangle | .mangle bananas are a tasty fruit | Retranslates message until it's meaningless |
| .twit | .twit NerdfighterIRC | Shows the user's last Twitter message |
| .twitinfo | .twitinfo NerdfighterIRC | Shows twitter stats on the user |
| .tweet | .tweet message | Tweets the message from @IRCWillie |
| .weather | .weather KALB<br>.weather London | Shows weather for a location |
| .wik | .wik Baarle-Nassau | Links to, and shows an excerpt of, a Wikipedia article |
| .w | .w defenestration | Looks up a word on Wiktionary |
| .topic | .topic Cats: Are they cute enough? | Changes the topic of a channel |
| .bomb<br>.cutwire | .bomb Tyrope<br>.cutwire blue | Shove a bomb down a user's pants, and watch them try to defuse it |
| .<>meter | .awesomemeter Tyrope | Says the user is a pseudorandom percent <whatever> |
| .q | .q | Shows a random quote |
| .rand | .rand 100 200 | Shows a random number between the two given |
| .slap | .slap Tyrope | Attacks a user |
| .version | .version | Shows the current version of jenni that is running |
| .why | .why | Gives a random, meaningless answer to "why?" |
| .yp | .yp joshua | Shows a link to a YourPants user's profile |
| .ning | .ning embolalia | Shows a link to a Nerdfighter Ning user profile |
| .chanstat | .chanstat | Shows a link to the #YourPants channel stats |
| .fml | .fml | shows a random entry/message from fmylife.com |
## Advanced commands
These commands do something a little more specific or complicated.

| Commands | Example | Purpose |
| ------- | ------- | ------- |
| .tock | .tock | Show time from USNO (GMT only) |
| .npl | .npl | Show time from NPL (EST only) |
| .u | .u ‽<br>.u interrobang<br>.u 203d | Shows information on a Unicode character |
| .head | .head http://embolalia.net | Shows the HTTP HEAD information of a page |
| .title | .title http://embolalia.net | Shows the title of a webpage (this is automatic now) |
| .stats | .stats | Shows command usage statistics |
| .ip | .ip 66.172.33.23 | Shows information on an IP address |
| .o | .o ud ffs | Uses <a href="https://github.com/nslater/oblique/wiki">Oblique</a> |
| .val | .val http://nerdfighteria.net | Checks a webpage using the W3C Markup Validator. |
| .tld | .tld nl | Shows information on an Internet Top Level Domain |

## Admin-only commands
These commands are only available to people on Willie's admin list.

| Commands | Example | Purpose |
| ------- | ------- | ------- |
| .py | .py len([1,2,3]) | Evaluates a Python expression |
| .join | .join #YourPants<br>.join #secret password | Make Willie join the specified channel, with the given password (optional) |
| .part | .part #YourPants | Make Willie leave the specified channel |
| .quit | .quit | Make Willie quit (owner only) |
| .msg | .msg #YourPants Hello!<br>.msg Tyrope Hello! | Send a message to the given channel or user |
| .me | .me #YourPants barks<br>.me Tyrope barks | Send an ACTION (/me) to the given channel or user |
| .mode | .mode +B<br>.mode -B | Sets the given mode on Willie |
| .raw | untested | Send raw output. Completely untested. |
| .blocks | untested | Has something to do with blocking users |
| .op | .op<br>.op Tyrope | Gives ChanOps to specified user, or user who sent command |
| .deop | .deop<br>.deop Tyrope | Removes ChanOps from specified user, or user who sent command |
| .voice | .voice<br>.voice Embolalia | Gives Voice to specified user, or user who sent command |
| .devoice | .devoice<br>.devoice Embolalia | Removes Voice from specified user, or user who sent command |
| .kick | .kick Tyrope<br>.kick Tyrope reason | Kicks the user, with the reason (if given) |
| .ban | .ban Embolalia!*@* | Bans the given hostmask |
| .unban | .unban Embolalia!*@* | Unbans the given hostmask |
| .quiet | .quiet Embolalia | Quiets the specified user |
| .unquiet | .unquiet Embolalia | Quiets the specified user |
| .kickban | .kickban Embolalia Embolalia!*@* reason | Kicks and bans a user and hostmask with the reason |
| .off<br>.on | .off<br>.on | Turns certain AI functions on or off |
| .tweetwatcher | .tweetwatcher on<br>.tweetwatcher off | Starts or stops watching for new tweets from John and Hank |
| Willie, reload | Willie, reload calc<br>Willie, reload *<br>Willie, reload ALL THE THINGS | Reloads one or all modules |
| Willie, update | Willie, update calc | Pulls all changes from the Git repository, and reloads the given module |

## Blacklisted, irrelevant, or unsupported
These commands are either blacklisted from Willie, are specific to a channel other than #YourPants, don't quite work, or we just don't know why they're available at all, yet are available in the code.

| Commands | Example | Purpose |
| ------- | ------- | ------- |
| .beats | .beats | Displays the current time in Swatch beats |
| .yi | .yi | Shows whether it is currently yi |
| .bytes | .bytes expression | Shows the expression as pretty printed bytes |
| .snippit | ??? | I'll be perfectly honest here: I'm not sure yet what this does |
| .bit | .bit http://bit.ly/t1BRlv | Shows statistics on a bit.ly URL (not currently working) |
| .whois | .whois Tyrope | Shows /whois information for the user |
| .tex | .tex x² | Render a string in LaTeX |
| .nws | .nws 43210<br>.nws Franklin, Ohio | Look up weather alerts, warnings, and watches for the given US ZIP code or county |
| .osu | .osu | Shows if classes have been canceled at the Ohio State University |
| .office | .office | Attempts to determine if anyone is in the OSU Open Source Club office |
| .roulette<br>roulette-stop | .roulette<br>.roulette-stop | Play or stop a game of Russian Roulette |
| .class | .class OSU CSE 360 | Look up a class with Schedulizer |
| .addpoint<br>.rmpoint | .addpoint<br>.rmpoint Embolalia | Add or remove a karma point |
| .scores | .scores | Lists all users and their karma scores |
| .setpoint | .setpoint #YourPants Tyrope 16 2 | Set a user's karma points |
| .rmuser | .rmuser Embolalia | Remove a user from the karma database |
| .southpark | .southpark times | Shows upcoming episodes of South Park (use cleartimes and clearnewep to clear cache) |
| .twss | .twss | Says a random "That's what she said" joke. Will also respond to a joke when said in channel |
| .uno-help | .uno-help | Links to https://github.com/myano/jenni/wiki/Uno, where you can learn how to use the UNO feature |

Other things: lengthen DFT.BA, note last url by user, makes a few clever responses to a couple things, shows title of a url, shows youtube info, autorejoin when kicked, verifies that members of Admin list are identified with NickServ (untested), set mode +B on connect, 