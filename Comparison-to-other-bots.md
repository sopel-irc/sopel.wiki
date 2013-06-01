This is an incomplete comparison of Willie, jenni, and phenny.

# Core features
| Feature | Willie | jenni | phenny |
| ------- | ------ | ----- | ------ |
| Language | Python | Python | Python |
| OS Support | Linux, Windows | Linux | ? |
| License | EFL2 | EFL2 | EFL2 |
| Last stable release | 3.2.0, April 2013 | [N/A](#note1) | [N/A](#note1) |
| Download sources | Fedora, AUR, PIP, Git, tarball | Git, tarball | Git, tarball |
| Dynamic module reloading | Yes | Yes | Yes |
| Documented module API | [Yes](http://willie.dftba.net/docs) | No | No
| IDE-friendly API | [Soon](#note2) | No | No |
| SSL support | Yes | No | No |
| Quickstart wizard | Yes | No | No |
| Configuration | INI-like, dynamic | Python, static | Python, static |
| Daemonizable | Yes | No | No |
| Daemonizable with systemd | Soon | No | No |
| Persistent user/channel settings database | Yes | No | No |
| Safe inter-module communication | Yes | No | No |
| RFC-compliant nick comparison | Yes | No | No |
| Command rate-limiting | Yes | Yes | No |
| Command rate-limit override system | Yes | No | No |
| Bot administration authentication | nick, hostmask | nick, hostmask | nick |
| Channel administration authentication | IRC modes | Freenode services | N/A |

1. <a name=note1 />phenny and jenni do not have discrete versioned releases. They are available as git repos or snapshot tarballs only.
2. <a name=note2 />With the upcoming version 4.0.0, Willie will support decorators for setting attributes on callables. This gives IDEs a better idea of what's available and necessary for them.

# Module features
| Feature | Willie | jenni | phenny |
| ------- | ------ | ----- | ------ |
| Dynamic topic masks | Yes | No | No |
| Clock with per-user time zones | Yes, dynamic zones | Yes, static zones | Yes, static zones |
| Clock with per-channel time zones | Yes, dynamic zones | No | No |
| Weather information | Yahoo!, configurable default location | NOAA | NOAA |
| Meeting bot | Yes | No | No |


## Information provided for URLs
| Feature | Willie | jenni | phenny |
| ------- | ------ | ----- | ------ |
| Bugzilla bug data | Yes | No | No |
| Reddit post/user data | Yes | No | No |
| YouTube video data | Yes | No | No |
| Title | Yes | Yes | Yes |