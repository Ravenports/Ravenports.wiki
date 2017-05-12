# Configure Menu

Executing "ravenadm configure" will bring up a screen similar to:
```
ravenadm configuration profile: secondary
===============================================================================
   [A] System root directory      /raven/share/raven/sysroot/DragonFly
   [B] Toolchain directory        /raven/share/raven/toolchain
   [C] Localbase directory        /raven
   [D] Conspiracy directory       /mech/var/ravenports/conspiracy
   [E] Custom ports directory     none
   [F] Distfiles directory        /var/ravenports/distfiles
   [G] Profile directory (logs+)  /var/ravenports/secondary
   [H] Packages directory         /var/ravenports/secondary/packages
   [I] Compiler cache directory   none
   [J] Build base directory       /usr/obj/ravenports
   [K] Num. concurrent builders   3
   [L] Max. jobs per builder      3
   [M] Avoid use of tmpfs         false
   [N] Fetch prebuilt packages    false
   [O] Display using ncurses      true
   [P] Always record options      false
   [Q] Assume default options     true

   [V]   Set version defaults (e.g. perl, ruby, mysql ...)
   [>]   Switch/create profiles
   [<]   Delete alternative profile
   [RET] Exit
```
To configure ravenadm, press the indicated key (A .. Q, V, >, <, escape, or return).  The following describes what each option does.  Note that the options are case-insensitive, e.g. 'b' is the same as 'B'.

## [A] System root directory
This indicates the directory that contains the specialized build environment that is reproduced for each port.  This setting should not be changed by most people.  It is possible to create a new build environment (which involves shifting the localbase from /raven) but this is an advance topic.  Leave this setting at the default.

## [B] Toolchain directory
This directory contains a specific version of the GNU compiler collection and binutils.  This is the compiler used to build most ports.  As with the system root, it is specifically crafted.  The entire ports collection is tested against this toolchain.  Again, unless you are an expert and know exactly what you doing, leave this setting at the default.

## [C] Localbase directory
This setting is tied to [A] and [B].  They have to be modified as a group, so again, do not change this setting if you are not an expert that has already modified [A] and [B] correctly.

## [D] Conspiracy directory
This is the directory to which the Ravenports buildsheet will be downloaded.  It can be any directory that currently exists.  Default: **/var/ravenports/conspiracy**

## [E] Custom ports directory
This directory contains custom versions of port which are used preferentially to the official versions.  This option would be used in production environments that require specific versions of software that differs from the official version.  This is an expert topic.  Default: **none**

## [F] Distfiles directory
This directory holds all the previously downloaded distribution files.  It is recommended that this setting be common amongst all profiles as there is little advantage to having multiple distribution file caches.  This directory must exist.  Default: **/var/ravenports/distfiles**

## [G] Profile directory
This directory contains subdirectories specific to the given profile.  Specifically it holds the build logs and the cache of saved port options.  It will also hold the profile's packages unless overridden.  This directory must exist:
Default: **/var/ravenports/primary**

## [H] Packages directory
This directory specified where the built packages are placed.  If the default value is overridden, the indicated directory must exist, otherwise it will be automatically created.
Default: **/var/ravenports/primary/packages

## [I] Compiler cache directory
This is the directory used by ccache.  The use of ccache is recommended in most use cases, but the capability is disabled by default.  Default: **none**.  To enable ccache, create a directory (e.g. /var/db/ccache-raven) and then update this option to use the new directory.

## [J] Build base directory
This is the directory upon which all the builders will mount.  Subdirectories are created as necessary, but are removed when the builder shuts down.  If ravenadm is abruptly stopped, the next invocation of ravenadm will remove the work fragments from the build base.  When ravenadm is not use in, this directory should be empty.
Default: **/usr/obj/ravenports**

## [K] Num. concurrent builders
When the profile is first created, the host system is analyzed.  The default value is selected depending on the available RAM and the number of CPUs on the host system.  Values can range from 1 to 32.  A "builder" is a self-contained environment in which to build software.  A beefy system can host several builders simultaneously.  If the dependency chain allows it, ports are built concurrently.  High concurrency can load a system noticeably.  Some systems continue to work well under high load (e.g. DragonFly) while others may experience bottlenecks in mounts or swapping.  The use of solid state drives makes a huge difference.
