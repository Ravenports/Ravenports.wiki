# Files and Patches
All files listed below are to be located in the **files** subdirectory.

### Triggers

A subpackage may have multiple triggers, but they all have to be captured in the same file.  The file format is 
[Universal Configuration Language (UCL)](https://github.com/vstakhov/libucl/blob/master/README.md) which is validated during the specification generation.

rvn triggers are executed at the end of installation, removal, and upgrade operations.  The associated script is only executed once even if the trigger was hit multiple times, although the arguments to the script might increase with multiple hits.

The scripts are triggered when files and directories matching the pattern definitions are installed or upgraded.  The trigger scripts are exclusively written in Lua.

#### format

The trigger files consist of one or more named objects whose elements are described below.

     dir_path     An array of strings exactly matching the full path of a
                  directory.  Each time a package creates a directory in this
                  array, or installs a file within that directory's tree, the
                  script is triggered.  If glob or regular expression matching
                  of directories is desired, use the file_glob or file_regexp
                  definitions to accomplish that.

     file_path    An array of strings exactly matching the full path of a
                  file.  Each time a package installs or upgrades a file in
                  this array, the script is triggered.

     file_glob    An array of glob patterns matching the full path of a file.
                  Each time a package installs or upgrades a file matching a
                  pattern in this array, the script is triggered.

     file_regexp  An array of regular expressions matching the full path of a
                  file.  Each time a package installs or upgrades a file
                  matching a pattern in this array, the script is triggered.

     cleanup      This is a string which contains an entire Lua script which
                  is run when the package that created the trigger is removed.

     trigger      This is a string that contains the entire Lua script that is
                  run at the end of the install or upgrade operation.  Every
                  directory or file that triggered the script is passed as an
                  argument to the script.

There must be at least least one path array defined as well as "clean" and/or "trigger" strings.

#### triggers-[subpackage].ucl.in

See the rvn-lua-scripts.5 man page for information about Lua scripts.
The following variables are predefined: pkg_namebase, pkg_subpackage, pkg_variant, pkg_prefix, pkg_rootdir, and the boolean pkg_upgrade.
In particular, pkg_prefix could be used in the cleanup/trigger component rather than relying on "%%PREFIX%% template replacements.
The pkg_variant could be used by the script if the behavior of the trigger is affected by the variant that hosts it.  If the behavior is
also affected by the operating system or architecture, template replacements will have to be used.

example:

```
giomodules: {
  dir_path: ["%%PREFIX%%/lib/gio/modules"]
  cleanup: <<EOS
os.remove("%%PREFIX%%/lib/gio/modules/giomodule.cache")
EOS
  trigger: <<EOS
print("Generating GIO modules cache")
pkg.exec({"%%PREFIX%%/bin/gio-querymodules", "%%PREFIX%%/lib/gio/modules"})
EOS
}
schemas: {
  dir_path: ["%%PREFIX%%/share/glib-2.0/schemas"]
  cleanup: <<EOS
os.remove("%%PREFIX%%/share/glib-2.0/schemas/gschemas.compiled")
EOS
  trigger: <<EOS
print("Compiling glib schemas")
pkg.exec({"%%PREFIX%%/bin/glib-compile-schemas", "%%PREFIX%%/share/glib-2.0/schemas"})
EOS
}
```

The key name for the triggers are not internally used, so they can be anything.  In the example above, the key names are "giomodules" and "schemas".
When files/triggers-[subpackage].ucl.in file is present, SUB_FILES must contain "triggers-[subpackage].ucl"

### Messages

With the replacement of the ravenadm administration tool with rvn, the message format has changed.  The normal practice is to keep all the messages in a single file, but should some messages be operating system or architecture specific, they can be defined in separate files.

The messages are UCL objects contained within named array with the following components:

    type          There are 3 message types: "install", "remove" and "upgrade".
                  This required definition is a string that must be one of these 3 values.
                  The associated message is displayed during package installation,
                  package removal, or package upgrade depending on the type definiton.

    message       This required string is the message to display.

    min_version   This string definition is optional, and only applies to the "upgrade"
                  type.  It displays the message when the currently installed package
                  is the defined version or higher.

    max_version   This string definition is optional, and only applies to the "upgrade"
                  type.  It displays the message when the currently installed package
                  is at the defined version or lower.

There may be multiple messages, so they are contained in a named array.  The name does
not matter.  By convention, the key is "messages" but the only requirement is that it
be unique considering messages defined by Mk modules in the framework.

Example:
```
messages: [
  {message: "This package is being removed", type: "remove"}
  {message: "This package is being installed", type: "install"}
  {message: "This package is being upgraded", type: "upgrade"}
  {message: "Upgrading from lower than 1.0", type: "upgrade", max_version: "1.0"}
  {message: "Upgrading from higher than 1.0", type: "upgrade", min_version: "1.0"},
  {message: "Upgrading from >= 1.0 <= 3.0", type: "upgrade", max_version: "3.0", min_version: "1.0"}
]
```

#### pkg-message-[subpackage]

To display a message when the package is installed, place the message in files/pkg-message. This capability is often useful to display additional installation steps to be taken after a pkg install or to display licensing information.  If files/pkg-message-[subpackage].in is present, it must be listed in SUB_FILES.  It is an error if both are present.

#### pkg-message-[subpackage]-[opsys]

This is an operating system-specific message that is appended to any existing pkg-message.  The [opsys] must be one of the supported platforms written in lowercase, e.g. files/pkg-message-single-dragonfly or files/pkg-message-server-sunos.in.  

#### pkg-message-[subpackage]-[opsys]-[arch]

This is an operating and architecture specific message that is appended to any existing pkg-message definitions.  The [opsys] is subject to the same rules and above and the [arch] is one of the standard architecture definitions, e.g. files/pkg-message-complete-freebsd-i386 or files/pkg-message-client-netbsd-x86_64.in.

#### pkg-message-[subpackage]-[arch]

This is an architecture-specific message that applies to all supported platforms.  The rules for [arch] are the same as above, e.g. files/pkg-message-single-i386 or files/pkg-message-complete-aarch64.in.  The message is appended to any previously defined messages. 

#### pkg-install-[subpackage]

If the port needs to execute commands when the binary package is installed with **pkg add **or **pkg install**, use the pkg-install file to define them. This script will automatically be added to the package. It will be run twice by pkg, the first time as ${SH} pkg-install ${PKGNAME} PRE-INSTALL before the package is installed, and the second time as ${SH} pkg-install ${PKGNAME} POST-INSTALL after it has been installed. $2 can be tested to determine which mode the script is being run in. The PKG_PREFIX environmental variable will be set to the package installation directory.

#### pkg-upgrade-[subpackage]

This file defines the script to be executed when a package is upgraded.

It will be run twice by pkg, the first time as ${SH} pkg-upgrade ${PKGNAME} PRE-UPGRADE before the package is upgraded, and the second time as ${SH} pkg-upgrade ${PKGNAME} POST-UPGRADE after it has been upgraded. $2 can be tested to determine which mode the script is being run in. The PKG_PREFIX environmental variable will be set to the package installation directory.

#### pkg-deinstall-[subpackage]

This file defines the script to be executed when a package is removed.

This script will be run twice by pkg delete The first time as ${SH} pkg-deinstall ${PKGNAME} DEINSTALL before the port is de-installed and the second time as ${SH} pkg-deinstall ${PKGNAME} POST-DEINSTALL after the port has been de-installed. $2 can be tested to determine which mode the script is being run in. The PKG_PREFIX environmental variable will be set to the package installation directory.

#### Other package variations:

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