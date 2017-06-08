# Files and Patches

This chapter describes significant files and how patches work.

## Special files

All files listed below are to be located in the **files** subdirectory.

### pkg-message-[subpackage]

To display a message when the package is installed, place the message in files/pkg-message. This capability is often useful to display additional installation steps to be taken after a pkg install or to display licensing information.  If files/pkg-message-[subpackage].in is present, it must be listed in SUB_FILES.  It is an error if both are present.

### pkg-message-[subpackage]-[opsys]

This is an operating system-specific message that is appended to any existing pkg-message.  The [opsys] must be one of the supported platforms written in lowercase, e.g. files/pkg-message-single-dragonfly or files/pkg-message-server-sunos.in.  

### pkg-message-[subpackage]-[opsys]-[arch]

This is an operating and architecture specific message that is appended to any existing pkg-message definitions.  The [opsys] is subject to the same rules and above and the [arch] is one of the standard architecture definitions, e.g. files/pkg-message-complete-freebsd-i386 or files/pkg-message-client-netbsd-x86_64.in.

### pkg-message-[subpackage]-[arch]

This is an architecture-specific message that applies to all supported platforms.  The rules for [arch] are the same as above, e.g. files/pkg-message-single-i386 or files/pkg-message-complete-aarch64.in.  The message is appended to any previously defined messages. 

### pkg-install-[subpackage]

If the port needs to execute commands when the binary package is installed with **pkg add **or **pkg install**, use the pkg-install file to define them. This script will automatically be added to the package. It will be run twice by pkg, the first time as ${SH} pkg-install ${PKGNAME} PRE-INSTALL before the package is installed, and the second time as ${SH} pkg-install ${PKGNAME} POST-INSTALL after it has been installed. $2 can be tested to determine which mode the script is being run in. The PKG_PREFIX environmental variable will be set to the package installation directory.

### pkg-upgrade-[subpackage]

This file defines the script to be executed when a package is upgraded.

It will be run twice by pkg, the first time as ${SH} pkg-upgrade ${PKGNAME} PRE-UPGRADE before the package is upgraded, and the second time as ${SH} pkg-upgrade ${PKGNAME} POST-UPGRADE after it has been upgraded. $2 can be tested to determine which mode the script is being run in. The PKG_PREFIX environmental variable will be set to the package installation directory.

### pkg-deinstall-[subpackage]

This file defines the script to be executed when a package is removed.

This script will be run twice by pkg delete The first time as ${SH} pkg-deinstall ${PKGNAME} DEINSTALL before the port is de-installed and the second time as ${SH} pkg-deinstall ${PKGNAME} POST-DEINSTALL after the port has been de-installed. $2 can be tested to determine which mode the script is being run in. The PKG_PREFIX environmental variable will be set to the package installation directory.

### Other package variations:

These should work as one would expect (details to be confirmd):

* pkg-pre-install-[subpackage]
* pkg-pre-upgrade-[subpackage]
* pkg-pre-deinstall-[subpackage]
* pkg-post-install-[subpackage]
* pkg-post-upgrade-[subpackage]
* pkg-post-deinstall-[subpackage]

## Making use of SUB_FILES and SUB_LIST

SUB_FILES and SUB_LIST are useful for dynamic values in port files, such as the installation PREFIX in pkg-message-single.

SUB_FILES specifies a list of files to be automatically modified. Each file in the SUB_FILES list must have a corresponding _file.in_ present in FILESDIR. A modified version will be created as ${WRKDIR}/_file_. Files defined as a value of USE_RC_SUBR are automatically added to SUB_FILES.

SUB_LIST is a list of VAR=VALUE pairs. For each pair, %%VAR%% will be replaced with VALUE in each file listed in SUB_FILES. Two common pairs are automatically defined: PREFIX and LOCALBASE. Any line beginning with @comment followed by a space, will be deleted from resulting files after a variable substitution.

This example replaces %%ARCH%% with the system architecture in a pkg-message-single:
```
SUB_FILES=	pkg-message-single
SUB_LIST=	ARCH=${ARCH}
```
Note that for this example, pkg-message-single.in must exist in FILESDIR.

Example of a good pkg-message-single.in:
```
Now it is time to configure this package.
Copy %%PREFIX%%/share/examples/putsy/%%ARCH%%.conf into your home directory
as .putsy.conf and edit it.
```

## Patches

In the preparation of the port, files that have been added or changed can be recorded with diff(1) for later feeding to patch(1). Doing this with a typical file involves saving a copy of the original file before making any changes using a .orig suffix.

There is capacity for common patches and operating system-specific patches.  The OS-specific patches are applied after the common patches are applied.  The common patches are applied after the vendor-supplied PATCHFILES are applied.

### General rules for patching

Common patch files are stored in the _patches_ subdirectory.  OS-specific patches are stored in a directory with the lower case name of the operating system, e.g. _./dragonfly_ or _./freebsd_.  All patches must be relative to WRKSRC. The WRKSRC is a subdirectory of WRKDIR, the directory where the distfile is extracted. The patch names are to follow these rules:

* Avoid having more than one patch modify the same file. For example, having both patch-foobar.c and patch-foobar.c2 making changes to ${WRKSRC}/foobar.c makes them fragile and difficult to debug.  An exception is allowed for when an OS-specific patch changes a file already changed by a common patch.

* When creating names for patch files, replace each underscore (\_) with two underscores (\_\_) and each slash (/) with one underscore (\_). For example, to patch a file named src/freeglut_joystick.c, name the corresponding patch patch-src_freeglut__joystick.c. Do not name patches like patch-aa or patch-ab. Always use the path and file name in patch names.

* A patch may modify multiple files if the changes are related and the patch is named appropriately. For example, patch-add-missing-stdlib.h.

* Only use characters [-+._a-zA-Z0-9] for naming patches. In particular, do not use :: as a path separator, use _ instead.

* Minimize the amount of non-functional whitespace changes in patches. It is common in the Open Source world for projects to share large amounts of a code base, but obey different style and indenting rules. When taking a working piece of functionality from one project to fix similar areas in another, please be careful: the resulting patch may be full of non-functional changes. It not only increases the size of the ports repository but makes it hard to find out what exactly caused the problem and what was changed at all.

If a file must be deleted, do it in the post-extract target rather than as part of the patch.

### Source files with DOS line endings

Quite often, software being ported uses the CR/LF convention in source files. This may cause problems with further patching, compiler warnings, or script execution (like /bin/sh^M not found.) To quickly convert all files from CR/LF to just LF, add this entry to the port specification:
```
USES=                   dos2unix
```
A list of specific files to convert can be given:
```
USES=                   dos2unix
DOS2UNIX_FILES=         util.c util.h
```
Use DOS2UNIX_REGEX to convert a group of files across subdirectories. Its argument is a find(1)-compatible regular expression. More on the format is in re_format(7). This option is useful for converting all files of a given extension. For example, convert all source code files, leaving binary files intact:
```
USES=                   dos2unix
DOS2UNIX_REGEX=	        .*\.([ch]|cpp)
```
A similar option is DOS2UNIX_GLOB, which runs find for each element listed in it.
```
USES=                   dos2unix
DOS2UNIX_GLOB=          *.c *.cpp *.h
```
The base directory for the conversion can be set. This is useful when there are multiple distfiles and several contain files which require line-ending conversion.
```
USES=                   dos2unix
DOS2UNIX_WRKSRC=        ${WRKDIR}
```

## Other files

Any file needed to build the port can be placed in the _files_ subdirectory.  If the file is specific to an operating system, it may be placed in the OS subdirectory (the same one used for OS-specific patches).  Note that the _patches_ subdirectory must *only* contain common patches and never any non-patch files.

| Previous Chapter: [Manifests](../wiki/Chapter-6) | [home](Ravenporters_Guide) | Next Chapter: [Scripts](../wiki/Chapter-8)  |
| ----- |:-----:| -----:|