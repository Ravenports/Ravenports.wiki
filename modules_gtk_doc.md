Module: gtk-doc

### Arguments

none

### Description

This module supports the gtk-doc tool which builds gnome project documentation.

#### Specification sheet variables
```
GTKDOC_INTERMED_DIR       This is part of the documentation path
                          Default: ${NAMEBASE}
GTKDOC_OUTPUT_BASEDIR     This is the directory the generated pages are installed into.
                          Default: html/
```
The generated html pages are located at share/gtk-doc/${GTKDOC_INTERMED_DIR}${GTKDOC_OUTPUT_BASEDIR}

### Ravenadm Incorporation
```
BUILD_DEPENDS+= gtk-doc:single:std
```

***
[Back to Modules List](../wiki/Chapter-10)