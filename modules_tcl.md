Module: tcl

### Arguments

* none
* [ "8.6" | "9.0" ]
* [ "build" | "run" ]
* "tea"
* "tk"

If no arguments are provided, "8.6" and "build" and "run" are implied.

### Description

This module creates a dependency on the Tcl interpreter and the Tk graphic toolkit.
The "tk" argument adds a dependency on the Tk toolkit.

The "tea" argument is used for Tcl/Tk extensions that use the [Tcl Extension Architecture](http://www.tcl.tk/doc/tea) and allows to set common autoconf parameters.

### Ravenadm Incorporation
```
"XX" is either 86 or 90, depending on the selected version.

if arguments contain "build", but don't contain "run":
   if arguments contain "tk"
      BUILD_DEPENDS+=    tkXX:dev:std
      BUILD_DEPENDS+=    tkXX:tools:std
   else:
      BUILD_DEPENDS+=    tclXX:dev:std
      BUILD_DEPENDS+=    tclXX:tools:std

if arguments contain "run", but don't contain "build":
   if arguments contain "tk"
      RUN_DEPENDS+=      tkXX:tools:std
   else:
      RUN_DEPENDS+=      tclXX:tools:std

if arguments do not contain "build" nor "run":
   if arguments contain "tk"
      BUILD_DEPENDS+=    tkXX:dev:std
      BUILDRUN_DEPENDS+= tkXX:tools:std
   else:
      BUILD_DEPENDS+=    tclXX:dev:std
      BUILDRUN_DEPENDS+= tclXX:tools:std
```

***
[Back to Modules List](../wiki/Chapter-10)