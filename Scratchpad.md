# Internal Notes

This is a catch-all location to store notes.  It's not meant for source ports documentation, but rather internal maintenance of ravenports itself.

## Rough steps to upgrade ports compiler and binutils

```
update order:
1. update ravenports source
2. build binutils:ravensys
3. build gccX (disable-bootstrap?)
4. build ravensys-toolchain
5. build ravensys-root
6. build latest ravenadm
7. move /raven/share/raven => /raven/share/raven.gccX
8. pkg remove ravensys-root-* ravensys-toolchain-*
9. pkd add ravensys-root, ravensys-toolchain
10. replace ravenadm
11. rename package directory
12. "test" binutils:ravensys
13. "test" gccx
14. build ravensys-toolchain
15. build ravensys-root:variant
16. replace ravensys-root, ravensys-toolchain
17. clear package directory
18. clear ccache
19. build everything

```