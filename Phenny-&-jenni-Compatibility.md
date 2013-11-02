Willie is, by and large, compatible with Phenny and Jenni. It is a goal of the project that modules written for those bots will work with Willie, with a minimal amount of effort.

Prior to the release of Willie v4.1.0, the following compatibility issues were known:

* Configuration files are incompatible. A tool exists to assist in converting them to Willie's newer, more versatile format.
* Imports of `web` and `tools` must be changed to `willie.web` and `willie.tools` respectively (or `from willie import web, tools`).
* Imports of `icao` are broken, as `icao.py` is not included in Willie. This likely only breaks phenny's weather module, the functionality of which is replaced and improved in Willie.
* Imports of `bot` and `irc` are broken. There is not necessarily a simple solution, but the only module this is likely to affect is `reload`, the functionality of which is replaced and improved in Willie.
* Callables that used the deprecated function signature from phenny (e.g. `def f_time(self, origin, match, args):` rather than `def f_time(phenny, input):`) are not supported. This will not affect the vast majority of modules. Those that are affected can likely be made to work (though not necessarily meet current style guidelines) by removing the `origin`, `match`, and `args` arguments, adding a `trigger` argument, and making the following replacements:

|Replace this: | With this: |
|---|---|
|`origin`|`trigger`|
|`match`|`trigger.match`|
|`args[0]`|`trigger.bytes`|
|`args[1]`|`trigger.sender`|

There may be other issues, but they are not known at this time.