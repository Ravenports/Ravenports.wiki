Module: readline

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on the GNU readline library for editing command lines.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       readline:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    readline:primary:std
```
***
[Back to Modules List](../wiki/Chapter-10)