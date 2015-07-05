# This page is out of date!!
**Core configuration is now auto-doc'd. You can see it in the 6.0 alpha docs [here](http://willie.dftba.net/6.0.0a1/docs/#the-core-configuration-section).**

---
---

Below is a list of all known configuration options for the core bot. In the config file, lists are separated by commas without spaces. True/False values can be specified with the word True or False.

## Settings list
| Name | Purpose | Example |
| ------- | ------- | ------- |
| admins | The list of people (other than the owner) who can administer the bot | elad,Tyrope |
| auth_method | The method to use to authenticate with the server. Can be `nickserv`, `authserv`, `sasl`, or `server` | sasl |
| auth_password | The password to use to authenticate with the server. | hunter2 |
| auth_target | The user to use for nickserv authentication | NickServ |
| auth_username | The username/account to use to authenticate with the server. (May not apply, depending on `auth_method`.) | willie |
| bind_host | Bind the connection to a specific IP | None |
| ca_certs | The path of the CA Certs pem file | /etc/pki/tls/cert.pem |
| channels | A list of the channels to join when the bot connects | #tech,#YourPants |
| default_time_format | Probably what it says? | TODO |
| default_timezone | What it says, maybe | America/New_York |
| delay | Uh. | 42 |
| dotdir | Who even knows anymore? [TODO](https://github.com/embolalia/willie/blob/master/willie/irc.py#L124) | something |
| enable | A whitelist of the only modules you want to enable | admin,url |
| exclude | A list of modules which should not be loaded | bucket,reddit |
| exit_on_error | [Magic](https://github.com/embolalia/willie/blob/master/willie/__init__.py#L75)? I really don't know. [TODO](https://github.com/embolalia/willie/blob/master/willie/irc.py#L538) | ? |
| extra | A list of other directories you'd like to include modules from | /home/you/willie/other_modules |
| help_prefix | The prefix to use in help | . |
| homedir | Another magic undocumented value | . |
| host | The server to connect to | irc.dftba.net |
| host_blocks | A list of hostmasks which Willie should ignore. Regular expression syntax is used. | .\*@.\*\\.spam\\.net |
| log_raw | False if you do not want to keep a log of the raw lines as sent to and received from the server | False |
| logdir | Directory in which to place logs. | /home/you/.willie/logs/or/something |
| logging_channel | The channel to send logs to | #test |
| logging_level | The level of logs to display. Can be any of the standard [Python logging levels](https://docs.python.org/2/library/logging.html#logging-levels) | WARNING |
| modes | User modes to set on connection. | BT |
| name | The "real name" of you bot for WHOIS responses | Willie Embosbot, http://willie.dftba.net |
| nick | The nickname for the bot | Willie |
| nick_blocks | A list of nicks which Willie should ignore. Regular expression syntax is used. | sp[aA]me?r* |
| owner | The IRC name of the owner of the bot. | Embolalia |
| pid_file_path | Presumably what it says? [TODO](https://github.com/embolalia/willie/blob/master/willie/irc.py#L282) | /something/I/guess.pid |
| port | the port to connect to | 6667 |
| prefix | The prefix to add to the beginning of commands. (i.e, the `.` in `.t`) Regular expression syntax is used. | \\. |
| timeout | The amount of time acceptable between pings before timing out | 42? (TODO) |
| use_ssl | Whether to use a SSL secured connection | False |
| user | The "user" for your bot (the part that comes before the @ in the hostname) | willie |
| verbose | Verbosity level. If None, all debug messages are discarded. Valid options are warning, verbose, and None | verbose |
| verify_ssl | Whether to require a trusted SSL certificate | True |