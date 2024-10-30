Module: bz2

### Arguments

* none
* "build" (implied) or "buildrun"

### Description

This module handles dependencies on the bzip2 program or library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=      bzip2:dev:std

if argument list does not contain "build":
BUILDRUN_DEPENDS+=  bzip2:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)