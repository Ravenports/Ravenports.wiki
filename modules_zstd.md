Module: zstd

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the zstandard real-time compression library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       zstd:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    zstd:primary:std
```
***
[Back to Modules List](../wiki/Chapter-10)