# Module: cclibs

### Arguments

list of subpackages (at least one is required)

### Description

The ravensys-gcc:libs:std package is assigned as a run dependency to every subpackage listed in as a module argument. This package provides miscellaneous libraries such as libatomic, libcc1, libcilkrts, libitm, libssp, and libgcc_s.

### Ravenadm Incorporation
```
EXRUN[subpackage]=    ravensys-gcc:libs:std
```

***
[Back to Modules List](../wiki/Chapter-10)