Module: desktop-utils

### Arguments

subpackage (exactly 1)

### Description

This module assigns the desktop utility dependency to a specific subpackage.
This dependency is needed for packages that are meant to be run on desktops that have icons to launch, etc.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=     desktop-file-utils:primary:std
EXRUN[subpackage]+= desktop-file-utils:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)