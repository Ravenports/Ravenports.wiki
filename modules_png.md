Module: png

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the png image format library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       png:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    png:primary:std
```
***
[Back to Modules List](../wiki/Chapter-10)