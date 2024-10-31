Module: lzo

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the lzo data compression library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       lzo:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    lzo:primary:std
```
***
[Back to Modules List](../wiki/Chapter-10)