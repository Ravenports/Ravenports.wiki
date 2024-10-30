Module: curl

### Arguments

* none
* "build" or "buildrun" (implied)

### Description

This module defines the dependencies on the curl subpackages.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=    curl:dev:std

if no arguments or "buildrun" argument is present:
BUILDRUN_DEPENDS+= curl:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)