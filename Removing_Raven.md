Ravenports was designed to not clutter the filesystem by putting files all over the place. There are basically three locations you have to wipe if you want to remove it completely:

* **/raven**
This is the default prefix for the packages. So if you install any official binary packages, their content goes here. There is e.g. _/raven/bin_ for binaries, _/raven/etc_ for configuration files, _/raven/lib_ for libraries, and so on.

* **/var/db/ravensw** (previously: **/var/db/pkg-raven**) or **/var/db/rvn**
The package database that helps _ravensw_ or _rvn_ keep track of installed packages lives here.

* **/var/ravenports**
If you used _ravenadm_ to fetch the actual ports, this directory will also exist. It holds the packages built as well as build logs, distfiles and so on, too.

Deleting these three paths will remove Ravenports from your system and enable you to start fresh if desired.