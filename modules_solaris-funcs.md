Module: solaris-funcs

### Arguments

none

### Description

This module inserts static functions in the given sources files on the solaris 10 platform.
These functions are missing from the Solaris C library.

The following functions/headers are supported:

* asprintf/vasprintf
* mkdtemp
* dirfd
* strnlen
* strndup
* strsep
* strcasestr
* getline
* timegm
* err.h

#### Specification sheet variables of this module
```
SOL_FUNCTIONS      list of function/path tuples
                   Format: function:path-to-file
                   The path starts at $WRKSRC
```

#### Example of use
```
USES=                   solaris-funcs
SOL_FUNCTIONS=          strnlen:src/mypixmap.c
                        strcasestr:src/compositor.c
```

### Ravenadm Incorporation

none

***
[Back to Modules List](../wiki/Chapter-10)