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
Default: **/var/ravenports/primary/packages**

## [I] Compiler cache directory
This is the directory used by ccache.  The use of ccache is recommended in most use cases, but the capability is disabled by default.  Default: **none**.  To enable ccache, create a directory (e.g. /var/db/ccache-raven) and then update this option to use the new directory.

## [J] Build base directory
This is the directory upon which all the builders will mount.  Subdirectories are created as necessary, but are removed when the builder shuts down.  If ravenadm is abruptly stopped, the next invocation of ravenadm will remove the work fragments from the build base.  When ravenadm is not use in, this directory should be empty.
Default: **/usr/obj/ravenports**

## [K] Num. concurrent builders
When the profile is first created, the host system is analyzed.  The default value is selected depending on the available RAM and the number of CPUs on the host system.  Values can range from 1 to 32.  A "builder" is a self-contained environment in which to build software.  A beefy system can host several builders simultaneously.  If the dependency chain allows it, ports are built concurrently.  High concurrency can load a system noticeably.  Some systems continue to work well under high load (e.g. DragonFly) while others may experience bottlenecks in mounts or swapping.  The use of solid state drives makes a huge difference.

##  [L] Max. jobs per builder
Most ports support parallel make jobs.  This option sets the upper limit on the number of make jobs used per builder.  Like the previous option, the default is dynamically selected on each host system as a function of RAM and number of CPUs.  If RAM or swap space is an issue, it's better to increase jobs-per-builder and reduce the number of builders.  While the defaults are usually pretty good, users can experiment with higher or lower builder and max jobs settings, which also are affected by the types of ports being built.

##  [M] Avoid use of tmpfs
Ravenadm leverages tmpfs (a type of RAM disk) extensively.  This significantly raises the RAM requirements for ravenadm.  Modern computers generally have enough RAM to satisfy these elevated requirements.  However, if the machine does not support tmpfs, or if the kernel was compiled not to support tmpfs (not recommended), or if the memory is at a premium, the build can occur on mechanical or solid-state disks instead.  If tmpfs is disable (again, not recommended) then it is recommended to have the build-base on a solid-state drive.  In all cases, it is recommended to have a generous amount of swap configured (e.g. 4 times the amount of RAM at least).  Default: **false**

## [N] Fetch prebuilt packages
This is not a recommended option.  What it does is cause ravenadm to query the host pkg(8) to look for external non-ravenadm repositories that have valid versions of the packages requested.  When found, those packages are downloaded and placed into the packages directory as if ravenadm built them.  It can save significant built time.  Default: **false**

## [O] Display using ncurses
This option controls the use of curses during the run.  The curses display is dynamic and quite pretty.  Generally it is only unwanted when ravenadm is run by a cron daemon or if the user terminal does not support curses.  Default: **true**

## [P] Always record options
Normally when the user explicitly sets ports options to match the defaults, a cookie is set that means "the user already said he wants the defaults".  If the options of the port changes later, the user is not explicitly informed.  The system will continue to use the new defaults.   However, if this menu option is set to "true", the values of the option settings are explicitly written out, which means that if the port changes its option later, the option dialog will appear and ask the user to choose the option settings again.  Most people are happy to let the default values "float" and don't care to be bothered by new options settings.  Those users that want to see every change should set this value to "true".  Default: **false**

## [Q] Assume default options
This is equivalent to BATCH mode.  What this means is that ravenadm is that when ravenadm looks for saved options, in BATCH mode it will just assume the default option values if saved options are not found.  The opposite value will cause ravenadm to stop while it's spooling up for a build and ask the user to define the missing options.  The default value is **true** meaning ravenadm operates in BATCH mode (ravenadm only interrupts for options when the currently saved options are invalid).  Those users that insist on reviewing options at least once will want to set this to "false".

## [V]   Set version defaults (e.g. perl, ruby, mysql ...)
The "V" key will cause the version menu to appear:
```
ravenadm configuration profile: primary
===============================================================================
   [A] Firebird SQL server        floating
   [B] Lua (language)             5.3
   [C] MySQL-workalike server     oracle-5.5
   [D] Perl (language)            5.24
   [E] PHP (language)             floating
   [F] PostgreSQL server          floating
   [G] Python 3 (language)        floating
   [H] Ruby (language)            floating
   [I] SSL/TLS library            floating
   [J] TCL/TK toolkit             floating

   [RET] Return to main configuration menu
```
By default, all versions are "floating" which means that ports are built using an internally defined default.  For example, the default version of PostgreSQL is 9.6.  All ports that require PostgreSQL will depend on version 9.6 unless overridden here.

When the associated key is selected, another submenu appears with the available versions that can be selected:
```
ravenadm configuration profile: primary
===============================================================================
Options for default version of PostgreSQL:

   [A] floating (Ravenports choses default, may change over time)
   [B] 9.2
   [C] 9.3
   [D] 9.4
   [E] 9.5
   [F] 9.6

Current setting: floating
 Change setting:
```
Select the associated key to define a specific version or choose a "floating" version which will likely change over time (potentially causing disruption, especially in a production environment).

## [>] Switch/create profiles
The ">" key will allow ravenadm to switch between already defined profiles, or to create a new profile as needed:
```
ravenadm configuration profile: primary
===============================================================================
   [1] Switch to "primary" profile
   [2] Switch to "secondary" profile
   [3] Create new profile
   [4] Do nothing (return to previous screen)

Select profile number:
```
If a new profile is created, it is filled with default values and the user has the opportunity to customize those values.

## [<] Delete alternative profile
This option appears when there is more than 1 profile defined in ravenadm.  You can never delete the currently selected profile, but it is possible to delete all inactive profiles.
```
ravenadm configuration profile: primary
===============================================================================
   [2] Delete "secondary" profile
   [3] Do nothing (return to previous screen)

Select profile number (cannot be undone):
```

## [ESC] Exit without saving changes
Whenever some values have been altered, they must be saved to be permanent.  Selecting the ESCAPE key before saving the changes will discard them

## [RET] Save changes (starred)
Normally pressing the ENTER key (aka RETURN key) will exit the menu.  However, if changes have been made, an asterisk will appear next to the new value.  Whenever at least one change has been made, pressing the RETURN key will save those changes.
