In order to keep the bot easy to set up and run, and avoid bunches of unknown code cluttering things up and creating maintenance burden, there are a few things that should be considered before a module is added to the default set. None of them is a hard requirement, but they're important.

* Is the module useful to a broad audience? Not everyone has to find it useful, but it should be something common.
* Does the module require configuration to be useful? Preferably, the module should at least do *something* without being configured. The included link safety module, for example, benefits from configuration but gracefully degrades without it.
* Is the module robust? Sometimes, it's better not to include a module than to include a really buggy version of it, even if it's useful.