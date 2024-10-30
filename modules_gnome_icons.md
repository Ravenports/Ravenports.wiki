Module: gnome-icons

### Arguments

subpackage (exactly 1)

### Description

This module assigns the gnome icon cache utility as run dependency to a specific subpackage.
This utility gnome icon installation by defining package post-install operation scripts.
This ensures the Freedesktop-style icons are cached and will display properly.  The
icons are located at ${LOCALBASE}/share/icons.  This module is not for QT-base applications.

### Ravenadm Incorporation
```
EXRUN[subpackage]+= gtk3:icon-cache:std
```

***
[Back to Modules List](../wiki/Chapter-10)