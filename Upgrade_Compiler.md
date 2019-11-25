## Steps to upgrade ports compiler and binutils

1. Update ravenadm
   1. go to definitions and update
      1. compiler_version  
      2. previous_compiler
      3. binutils_version
      4. previous_binutils
   2. Also bump version
   3. Release
   4. Update ravenadm port to build new release
   5. set-options to build without ncurses
   6. build ravenadm (no ncurses)
2. Replace ravenadm with new version
3. Update Scripts/Ravenports_Mk/raven.information.mk
   1. GCC[X]_POINT
   2. GCC[X]_SNAPSHOT
   3. CURRENT_GCC
   4. CURRENT_GCC_VERSION
   5. BINUTILS_VERSION
4. Copy raven.information.mk to [conspiracy]/Mk/
5. Run Scripts/miscellaneous/full_regen_by_list.sh with gcc.list
   1. remove bucket_3E/ravensys-toolchain/distfile (should be empty)
6. build binutils (if necessary)
7. build gcc (if necessary)
   1. regen patches
8. build ravensys-toolchain with SKIPCCRUN=1 in the environment
   1. update COMPILER_VER DEF
   2. update GCC_VERSION DEF
   3. update GCC_BRANCH
   4. bump version (regen buildsheet)
9. replace ravensys-toolchain with newly built version
10. rename profile's package directory and create an empty directory in its place
11. build ravensys-root:[opsys]
    1. bump version first
12. use ravensw(8) to replace ravensys-root-[opsys] with newly built version
13. rename profile's package directory again, and create empty directory in its place
13. clear ccache
    1. relocate directory
    2. create new directory in it's place
    3. copy ccache.conf back to new directory
    4. delete old cache later
14. unset SKIPCCRUN if it's in environment
14. from original packages/All directory, copy gcc[x]-libs-standard-[old compiler version].tzst and gcc[x]-cxx_run-standard-[old compiler version].tzst to profile's package/All directory  (hmm?  might be due to bug in gcc9 port causing this)
14. rebuild binutils
15. rebuild gccX
16. rebuild ravensys-toolchain
17. replace ravensys-toolchain
18. rebuild ravensys-root-[opsys]
19. replace ravensys-root-[opsys]
20. set-options on ravenadm to build with ncurses again (this doesn't work.  Remove options file, e.g. rm /var/ravenports/primary/options/ravenadm)
20. build everything