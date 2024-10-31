Module: xz

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the LZMA compression library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       xz:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    xz:primary:std
```
***
[Back to Modules List](../wiki/Chapter-10)