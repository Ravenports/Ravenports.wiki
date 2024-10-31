Module: gif

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the giflib GIF image format library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       giflib:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    giflib:primary:std
```
***
[Back to Modules List](../wiki/Chapter-10)