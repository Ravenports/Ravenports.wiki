Module: lz4

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the lz4 compression library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       lz4:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    lz4:primary:std
```
***
[Back to Modules List](../wiki/Chapter-10)