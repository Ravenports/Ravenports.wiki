Module: fontconfig

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the fontconfig package.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       fontconfig:dev:std
BUILD_DEPENDS+=	      fontconfig:primary:std

if argument contains "buildrun":
RUN_DEPENDS+=         fontconfig:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)