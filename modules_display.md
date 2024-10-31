Module: display

### Arguments

* "fetch"
* "extract"
* "patch" 
* "configure" 
* "build"
* "install" (default, implicit)
* "stage"
* "test"

### Description

This module will start the X server early in the directed build phase and shut it down before the end of the phase. This can occur in multiple phases, which are specified through the arguments. The module is necessary when a running X server is required to build a port.

This module is currently unused.

### Ravenadm Incorporation
none

***
[Back to Modules List](../wiki/Chapter-10)