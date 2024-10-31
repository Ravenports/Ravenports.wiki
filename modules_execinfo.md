Module: execinfo

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the libexecinfo backtrace library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       libexecinfo:dev:std
BUILD_DEPENDS+=	      libexecinfo:primary:std

if argument contains "buildrun":
RUN_DEPENDS+=         libexecinfo:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)