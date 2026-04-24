Module: mold

### Arguments

none

### Description

This module sets LINKER=gold in the configure and build environments.
On non-SunOS platforms, this will force the toolchain's ld to execute /raven/bin/ld.mold.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=	mold:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)