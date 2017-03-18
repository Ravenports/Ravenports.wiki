# Files and Patches

This chapter describes significant files and how patches work.

## Special files

All files listed below are to be located in the **files** subdirectory.

### pkg-message

To display a message when the package is installed, place the message in files/pkg-message. This capability is often useful to display additional installation steps to be taken after a pkg install or to display licensing information.  If files/pkg-message.in is present, it must be listed in SUB_FILES.  It is an error if both are present.

### pkg-message-[opsys]

This is an operating system-specific message that is appended to any existing pkg-message.  The [opsys] must be one of the supported platforms written in lowercase, e.g. files/pkg-message-dragonfly or files/pkg-message-sunos.in.  

### pkg-message-[opsys]-[arch]

This is an operating and architecture specific message that is appended to any existing pkg-message definitions.  The [opsys] is subject to the same rules and above and the [arch] is one of the standard architecture definitions, e.g. files/pkg-message-freebsd-i386 or files/pkg-message-netbsd-x86_64.in.

### pkg-message-[arch]

This is an architecture-specific message that applies to all supported platforms.  The rules for [arch] are the same as above, e.g. files/pkg-message-i386 or files/pkg-message-aarch64.in.  The message is appended to any previously defined messages. 

### pkg-install

If the port needs to execute commands when the binary package is installed with **pkg add **or **pkg install**, use the pkg-install file to define them. This script will automatically be added to the package. It will be run twice by pkg, the first time as ${SH} pkg-install ${PKGNAME} PRE-INSTALL before the package is installed, and the second time as ${SH} pkg-install ${PKGNAME} POST-INSTALL after it has been installed. $2 can be tested to determine which mode the script is being run in. The PKG_PREFIX environmental variable will be set to the package installation directory.

### pkg-deinstall

This file defines the script to be executed when a package is removed.

This script will be run twice by pkg delete The first time as ${SH} pkg-deinstall ${PKGNAME} DEINSTALL before the port is de-installed and the second time as ${SH} pkg-deinstall ${PKGNAME} POST-DEINSTALL after the port has been de-installed. $2 can be tested to determine which mode the script is being run in. The PKG_PREFIX environmental variable will be set to the package installation directory.

## Making use of SUB_FILES and SUB_LIST

SUB_FILES and SUB_LIST are useful for dynamic values in port files, such as the installation PREFIX in pkg-message.

SUB_FILES specifies a list of files to be automatically modified. Each file in the SUB_FILES list must have a corresponding _file.in_ present in FILESDIR. A modified version will be created as ${WRKDIR}/_file_. Files defined as a value of USE_RC_SUBR are automatically added to SUB_FILES.

SUB_LIST is a list of VAR=VALUE pairs. For each pair, %%VAR%% will be replaced with VALUE in each file listed in SUB_FILES. Two common pairs are automatically defined: PREFIX and LOCALBASE. Any line beginning with @comment followed by a space, will be deleted from resulting files after a variable substitution.

This example replaces %%ARCH%% with the system architecture in a pkg-message:
```
SUB_FILES=	pkg-message
SUB_LIST=	ARCH=${ARCH}
```
Note that for this example, pkg-message.in must exist in FILESDIR.

Example of a good pkg-message.in:
```
Now it is time to configure this package.
Copy %%PREFIX%%/share/examples/putsy/%%ARCH%%.conf into your home directory
as .putsy.conf and edit it.
```

| Previous Chapter: [Manifests](../wiki/Chapter-6) | [home](Ravenporters_Guide) | Next Chapter: [Manifests](../wiki/Chapter-8)  |
| ----- |:-----:| -----:|