Module: destdirfix

### Arguments

none

### Description

This module will correct GNU configure scripts that do not properly support DESTDIR.
It overrides the default values of GNU_CONFIGURE_PREFIX and GNU_CONFIGURE_MANPREFIX.

```
default values:
GNU_CONFIGURE_PREFIX=      ${PREFIX}
GNU_CONFIGURE_MANPREFIX=   ${MANPREFIX}

overridden values:
GNU_CONFIGURE_PREFIX=      \$${${DESTDIRNAME}}${PREFIX}
GNU_CONFIGURE_MANPREFIX=   \$${${DESTDIRNAME}}${MANPREFIX}
```

### Ravenadm Incorporation
none

***
[Back to Modules List](../wiki/Chapter-10)