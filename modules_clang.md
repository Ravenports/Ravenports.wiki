# Module: clang

### Arguments

none or "keepcc"

### Description

This module sets a build dependency on the clang package.  
If the "keepcc" argument is absent, it will also override the CC and CXX settings as follows:

```
CC=	clang
CXX=	clang++
```

This effectively makes the port build with the clang compiler instead of the gcc-based ports compiler.
If the "keepcc" argument is present, gcc will still be used, but clang and clang++ will be available.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=	clang:complete:std
```

***
[Back to Modules List](../wiki/Chapter-10)