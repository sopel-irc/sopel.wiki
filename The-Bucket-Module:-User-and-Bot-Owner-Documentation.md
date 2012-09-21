Bucket is a simple module that was built to allow Willie to imitate the behavior and features of [#xkcd's bucket bot](https://github.com/zigdon/xkcd-Bucket). It was built with intention to be easier to extend and modify, and also add some features we were missing on #xkcd's bucket.

While basic things like quotes, factoids and inventory are working, we still haven't (and probably won't) implement some other bucket features. This document contains explanations for users who wants to use the bucket module, and for developers who might want to extend it. We will, of course, try to keep it up to date.
## For End Users:
In this document, we assume the bot that is running the bucket module is named Lemon. If your bot is not named Lemon, replace Lemon with the nick of the bot.
### Teaching Factoids
Teaching factoids is relatively simple.
`Lemon: a is b` Will make Lemon respond "a is b" every time someone types Lemon: a
Similarly, `Lemon: bowties are not cool` will make lemon respond "bowties are not cool" every time someone types Lemon: bowties.

By default, Lemon will respond to triggers only when addressed, unless the trigger is longer than 6 characters. Lemon ignores punctuation, but counts it as it checks the length of the trigger. Therefor, if your trigger is ``hello``, and you simply say ``hello``, Lemon will not respond. But, if you say ``hello!``, Lemon will respond, even if you did not mention its name.

In addition to is and are, there are some other "special" verbs one can use when teaching factoids:

| Verb | Example | Purpose |
| ------- | ------- | ------- |
| \<reply\> | Lemon: hello \<reply\> Hi there! | Used when you want Lemon not to say "hello is hi there" but instead just say "hi there" every time someone says hello |
| \<action\> | Lemon: sit \<action\> sits | Like \<reply\>, but with CTCP ACTION (similar to /me does something on most clients) |
| \<directreply\> | Lemon: what's up \<directreply\> Don't ask me, I'm just a bot | Similar to \<reply\> but will only trigger when Lemon was addressed, even if the trigger is longer than 6 characters |
| \<directaction\> | Lemon: activate cake mode \<directaction\> Turns into a cake | Similar to \<action\> but will only trigger when Lemon was addressed, even if the trigger is longer than 6 characters |

In addition to special verbs, there are also special in-factoid variables. The following table describes those
 

| variable | Description |
| ------- |  ------- |
| $who | Will be replaced with the nickname of the person who triggered the factoid |
| $item | Will be replaced with a random item from Lemon's inventory. If empty, it'll be bananas. |
| $newitem | Will be replaced with a random item from Lemon's known items table, and the said item will be added to the inventory |
| $giveitem | Will be replaced with a random item from Lemon's inventory, removing said item from the inventory and thus 'giving' it to the user |

Usage example might be:

``Lemon: give me stuff <reply> Hi $who! Why don't you take this $giveitem? I already took your $newitem in return, thanks!``

More variables might be added in a later time.

### Accessing the Inventory
If you have read Discworld, you must be familiar with The Luggage, the one and only traveling trunk which follow its owner everywhere in time and space, swallow their enemies and whenever you open it you can just find your laundry, which has been cleaned and scented with Lavender.

Well, Lemon's inventory is a bit like that. It can't slay your enemies, it can't do your laundry, but it can, however, contain everything. The inventory is not channel specific, hence, in a way, follows you around.

To put something in the inventory, use one of the following commands:
* ``Lemon: take this item`` 
* ``/me gives lemon item``

when item is whatever you want to put in it, from an apple to the Eiffel Tower or the entire universe.

If you want to see what Lemon is holding at the moment, simply say ``Lemon: inventory`` and Lemon will output a list of the items it carries.

Another option, but a rather not nice one, is stealing items from Lemon. This might change in the future, but currently, the commands are ``/me takes lemon's item`` or ``/me steals lemon's item``

### Quotes: For Those Funny Moments
Sometimes, people says a funny, memorable, or just silly line, that you might want to remember for later. Lemon has the solution for you, quotes!

For example, if someone said "something blah blah blah something", the command to remember is ``Lemon: remember someone blah`` when the first parameter is the name of the person you quote, and the second is part of the line which you want to quote. Lemon will then look back in its short term memory (which is limited to last 10 lines per person) and save it in the database.

To see someone's quotes, simply say: ``Lemon: someone quotes``.

Another feature of quotes is the option to output random quote. If you say ``Lemon: random quote`` it will output a random quote from all the quotes in the database, instead of limiting itself to a specific user.

### Shut Up: When Lemon Starts to Annoy
``Lemon: shut up`` will make Lemon stop responding to everything unless addressed.

When you decided you want Lemon talking again, simply say ``Lemon: come back``

### Advanced Options: Literal, Undo and Delete
To get a list of factoids for a specific trigger, use ``Lemon: literal trigger`` replacing trigger with the trigger that you are interested in.

If you dislike one of the factoids, you can delete it using the delete command ``Lemon: delete #99`` (replace 99 with the factoid ID number).

In case you mess up when creating a factoid, typing ``Lemon: undo last`` will delete the last factoid saved in the channel you are in.

### Advanced Options: Special Factoids
The following factoids has a unique importance in the bucket module.

|factoid name (trigger)|explanation|
|----------------------|-----------|
|don't know|When bucket doesn't know something, and addressed, this factoid will be invoked. You can fill it with any error message you'd  want, including "Out of cheese error, redo from start" or "divide by cucumber error"|
|pickup full|When someone gives bucket an item, but the inventory is full, this factoid will be invoked. $item will be replaced by the item given by the user, and it is recommended to also use $giveitem in this factoid, to clear some inventory space.|
|duplicate item|When the users gives bucket an item it already has in the inventory, this factoid will be invoked. $item will be replaced by the item given by the user|
|takes item|When a user gives bucket an item, and it is not one of the conditions above, this factoid will be invoked. $item will be replaced by the item given by the user|

### Advanced Options: Factoid Search
In case you have many factoids with the same trigger, and you want to search in it, you can simply type ``Lemon: trigger ~= /search term/`` replacing trigger with the factoid trigger and search term with, you guessed it, your search term.
## For Bot Owners:
As it was intended as a drop-in replacement, the bucket module uses the same database format as the original bucket. As a result, we have DB fields we are not using, but that shouldn't worry you.

Since our code is not built to handle cases in which your DB will be empty when running it, you need to run the configuration utility to populate the database with some basic factoids. These can be edited later.

Running bucket with an empty database is not supported.

*** More documentation will be available later ***