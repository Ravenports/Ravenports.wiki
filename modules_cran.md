# Module: cran

### Arguments

None

### Description

This module is used to build and set dependencies for CRAN (R language) packages.
There is nothing to define.  The module contains the logic use during the building of the package.
As R ports are generated, the CRAN port generator is the main user of this module.

### Ravenadm Incorporation
```
BUILDRUN_DEPENDS+=     R:primary:std
BUILD_DEPENDS+=        icu:dev:std
RUN_DEPENDS+=          R:nls:std
```

***
[Back to Modules List](../wiki/Chapter-10)