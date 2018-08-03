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
12. clear ccache
13. "test" binutils:ravensys
14. "test" gccx (check bootstrap re-enabled)
15. build ravensys-toolchain
16. build ravensys-root:variant
17. replace ravensys-root, ravensys-toolchain
18. clear package directory
19. build everything

```