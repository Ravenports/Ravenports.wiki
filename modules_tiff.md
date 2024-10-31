Module: tiff

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the TIFF image format library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       tiff:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    tiff:primary:std
```
***
[Back to Modules List](../wiki/Chapter-10)