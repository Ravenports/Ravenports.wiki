Module: jpeg

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on jpeg-turbo which is a high-speed jpeg library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       jpeg-turbo:dev:std
BUILD_DEPENDS+=	      jpeg-turbo:primary:std

if argument does not contain "build":
RUN_DEPENDS+=         jpeg-turbo:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)