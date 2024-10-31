Module: libtool

### Arguments

* "keepla"
* "build"

### Description

This module modifies libtool scripts dynamically to fix support for several platforms, and as required for all ports that use libtool

If the "keepla" argument is present, the libtool libraries (*.la) are not removed.
Some ports require the *.la libraries at runtime because they are dlopen'ed from libltdl.

Some ports do not ship with their own copy of libtool so use the "build" argument to use the Ravenports version.

### Ravenadm Incorporation
```
if arguments contain "build": 
   BUILD_DEPENDS+= libtool:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)