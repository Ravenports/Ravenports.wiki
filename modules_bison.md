# Module: bison

### Arguments

* none
* "build" (implied), "run", "buildrun"

### Description

This module defines a dependency on the bison parser generator.

### Ravenadm incorporation

```
If arguments contain "buildrun" or both "build" and "run":
BUILDRUN_DEPENDS+=    bison:primary:std

if arguments contain only "run":
RUN_DEPENDS+=         bison:primary:std

if arguments are empty or contain "build":
BUILD_DEPENDS+=       bison:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)
