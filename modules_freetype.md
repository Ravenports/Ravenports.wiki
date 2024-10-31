Module: freetype

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the Freetype TrueType font rendering engine.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       freetype:dev:std
BUILD_DEPENDS+=	      freetype:primary:std

if argument contains "buildrun":
RUN_DEPENDS+=         freetype:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)