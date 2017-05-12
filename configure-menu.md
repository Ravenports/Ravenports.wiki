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

### [C] Localbase directory
This setting is tied to [A] and [B].  They have to be modified as a group, so again, do not change this setting if you are not an expert that has already modified [A] and [B] correctly.

### [D] Conspiracy directory
This is the directory to which the Ravenports buildsheet will be downloaded.  It can be any directory that currently exists.  Default: **/var/ravenports/conspiracy**

### [E] Custom ports directory
This directory contains custom versions of port which are used preferentially to the official versions.  This option would be used in production environments that require specific versions of software that differs from the official version.  This is an expert topic.  Default: **none**

