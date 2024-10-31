Module: gprbuild

### Arguments

"build" (implied), "run", or "buildrun"

### Description

This module sets dependencies on gprbuild, the Ada project building tool.

### Ravenadm Incorporation
```
if no arguments, or arguments contains "build":
    BUILD_DEPENDS+=     gprbuild:primary:std
else if arguments contains "buildrun":
    BUILDRUN_DEPENDS+=  gprbuild:primary:std
else if arguments contains "run":
    RUN_DEPENDS+=       gprbuild:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)