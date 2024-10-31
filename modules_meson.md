Module: meson

### Arguments

None

### Description

The module sets the port to use the meson high-performance cross-platform build system rather
than the default BSD make program.

Meson variables settable on the specification sheet:
```
MESON_ARGS          Arguments passed to meson
                    format: -Denable_foo=true

MESON_BUILD_DIR     Path to the build directory
                    Default: ${WRKSRC}/_build
```
Note that MESON_ARGS are converted to CONFIGURE_ARGS later.
There are no option helpers for MESON_ARGS -- the workaround is to set CONFIGURE_ARGS (which is why the option helpers were never implemented).

### Ravenadm Incorporation
```
BUILD_DEPENDS+=     meson:single:std
BUILD_DEPENDS+=     ninja:single:std
```

***
[Back to Modules List](../wiki/Chapter-10)