# Module: fortran

### Arguments

list of subpackages (at least one is required)

### Description

The **ravensys-gcc:fortran_run:std** package is assigned as a run dependency to every subpackage listed in as a module argument.  This package provides Fortran runtime libraries (libgfortran, libgomp, libquadmath). This subpackage automatically pulls in the GCC libs subpackage, so explicitly adding the "cclibs" module is redundant (and discouraged).

### Ravenadm Incorporation
```
EXRUN[subpackage]=    ravensys-gcc:fortran_run:std
```

***
[Back to Modules List](../wiki/Chapter-10)

