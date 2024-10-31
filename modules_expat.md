Module: expat

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the libexpat XML parsing library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       expat:dev:std
BUILD_DEPENDS+=	      expat:primary:std

if argument contains "buildrun":
RUN_DEPENDS+=         expat:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)