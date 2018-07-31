# Internal Notes

This is a catch-all location to store notes.  It's not meant for source ports documentation, but rather internal maintenance of ravenports itself.

## Rough steps to upgrade ports compiler and binutils

```
update order:
1. update ravenports source
2. build gccX (disable-bootstrap?)
3. build binutils:ravensys
4. build ravensys-toolchain
5. build ravensys-root
6. build latest ravenadm
7. move /raven/share/raven => /raven/share/raven.gccX
7. pkd add ravensys-root, ravensys-toolchain
8. replace ravenadm
9. rename package directory
10. "test" binutils:ravensys
11. "test" gccx
12. build ravensys-toolchain
13. build ravensys-root:variant
14. replace ravensys-root, ravensys-toolchain
15. clear package directory
16. clear ccache
17. build everything

```