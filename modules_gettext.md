Module: gettext

### Arguments

* "build" or "buildrun" (implied)
* "asprintf"

### Description

The module facilitates dependencies on the intl library, normally used to support native language support.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=     gettext:dev:std
BUILD_DEPENDS+=     gettext:bldtools:std
BUILD_DEPENDS+=	    gettext:tools:std

if arguments include "buildrun":
  BUILD_DEPENDS+=     gettext:solinks:std
  BUILDRUN_DEPENDS+=  gettext:primary:std

if arguments include both "buildrun" and "asprintf":
  BUILDRUN_DEPENDS+=  gettext:asprintf:std
```

***
[Back to Modules List](../wiki/Chapter-10)