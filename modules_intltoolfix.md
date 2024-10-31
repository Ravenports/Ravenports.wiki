Module: intltoolfix

### Arguments

* "keepla"
* "build"

### Description

This module modifies libtool scripts dynamically to fix support for several platforms.
It will automatically adjust intltool-merge.in and configure files to allow libtool to properly work within the Ravenports framework.

If the "keepla" argument is present, the libtool libraries (*.la) are not removed.
Some ports require the *.la libraries at runtime because they are dlopen'ed from libltdl.

### Ravenadm Incorporation
```
if arguments contain "build":
   BUILD_DEPENDS+= libtool:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)