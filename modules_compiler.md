# Module: compiler

### Arguments

list of subpackages (at least one is required)

### Description

The **ravensys-gcc:set:std** package is assigned as a run dependency to every subpackage listed in as a module argument.  This package pulls in the entire ports compiler package set.  This module is rarely needed; normally specific compiler subpackages will suffice.

### Ravenadm Incorporation
```
EXRUN[subpackage]=    ravensys-gcc:set:std
```

***
[Back to Modules List](../wiki/Chapter-10)