Module: zlib

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the zlib ubiquitous compression library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       zlib:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    zlib:primary:std
```
***
[Back to Modules List](../wiki/Chapter-10)