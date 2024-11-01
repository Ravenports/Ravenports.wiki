Module: pkgconfig

### Arguments

build | run | buildrun

### Description

This module handles the dependency on the pkgconf compiler and linker flag configuration tool. 

### Ravenadm Incorporation
```
if no arguments provided, or arguments contain "build":
   BUILD_DEPENDS+=    pkgconf:primary:std
else if arguments contain "buildrun":
   BUILDRUN_DEPENDS+= pkgconf:primary:std
else:
   RUN_DEPENDS+=      pkgconf:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)