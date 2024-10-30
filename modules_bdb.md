# Module: bdb

### Arguments

* none
* "5" (implied) or "18"
* "buildrun" (implied) or "build"

### Description

This module provides a quick method set a version of the Berkely DB as a dependency.  
This is currently limited to versions 5 and 18.

```
This module sets the following read-only variables:

BDB_LIB_NAME     - Set to the name of the Berkeley DB library
BDB_LIB_CXX_NAME - Set to the name of the Berkeley DB C++ library
BDB_INCLUDE_DIR  - Set to the location of the Berkeley DB include directory
BDB_LIB_DIR      - Set to the location of the BDB library directory
BDB_VER          - Berkeley DB version
```

### Ravenadm incorporation
```
if argument list contains "build":
BUILD_DEPENDS+=     db{X}:dev:std

otherwise:
BUILD_DEPENDS+=     db{X}:dev:std
BUILDRUN_DEPENDS+=  db{X}:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)