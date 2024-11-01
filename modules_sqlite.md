Module: sqlite

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the SQLite version 3 package.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       sqlite:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    sqlite:primary:std
```
***
[Back to Modules List](../wiki/Chapter-10)