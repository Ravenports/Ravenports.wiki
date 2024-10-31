Module: freetype

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the Freetype TrueType font rendering engine.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       freetype:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    freetype:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)