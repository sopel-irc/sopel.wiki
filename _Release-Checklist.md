This is a checklist of things we need to do when a new version is released, for internal reference:

* Update version number in willie/__init__.py
* Update version number anywhere else (like where?)
* Update API docs on willie.dftba.net and command docs on GitHub
* Add a new git tag at the last commit, and push it to GitHub
* Make a copy of the release tarball and point willie.dftba.net's link to use it
* Make/update .deb and .rpm packages
* Take appropriate steps to push update to software repositories that include Willie