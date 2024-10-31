Module: mesa

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the Mesa 3D Graphics Library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       mesa:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    mesa:primary:std
```
***
[Back to Modules List](../wiki/Chapter-10)