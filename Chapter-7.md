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


| Previous Chapter: [Manifests](../wiki/Chapter-6) | [home](Ravenporters_Guide) | Next Chapter: [Manifests](../wiki/Chapter-8)  |
| ----- |:-----:| -----:|