Module: fontconfig

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the fontconfig package.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       fontconfig:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    fontconfig:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)