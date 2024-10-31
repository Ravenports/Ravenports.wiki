Module: ncurses

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the ncurses terminal support library.

Variables exported by the module:
```
NCURSESBASE=    ${LOCALBASE}
NCURSESINC=     ${NCURSESBASE}/include/ncurses
NCURSESLIB=     ${NCURSESBASE}/lib
```

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       ncurses:dev:std
BUILDRUN_DEPENDS+=    ncurses:terminfo:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    ncurses:primary:std
```
***
[Back to Modules List](../wiki/Chapter-10)