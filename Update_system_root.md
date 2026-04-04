1. Create new profile for the new release (probably a modified copy of the current profile)
1. Update **Scripts/Ravenports_Mk/raven.versions.mk** file, system root version
1. Bump **bucket_10/bmake** revision, rebuild (or update version)
1. Bump **bucket_54/ravensys-utils** revision, rebuild
1. Find the appropriate "ravensys-root-" port for the system, bump the revision and rebuild
1. Generate a new repository
1. Verify rvn is pointing to the locally built repository
1. Use rvn to uninstall "ravensys-root-", then install install rebuilt version
1. Rename profile's packages directory (archive) with gen1 suffix
1. Rebuild ravensys-root-* package
1. Generate repository again
1. Use rvn to uninstall ravensys-root-single-*, install rebuilt version
1. ravenadm force ravensys-binutils
1. create genesis file:  **touch /raven/share/raven/sysroot/*/usr/share/GENESIS**
1. ravenadm force ravensys-gcc
1. ravenadm build ravensys-toolchain
1. generate repository
1. rvn remove ravensys-toolchain
1. rvn install ravensys-toolchain
1. delete /raven/share/raven/sysroot/*/usr/share/GENESIS
1. Rename packages subdirectory (archive) with gen2 suffix
1. Delete ccache directory
1. Build ravensys-root-* package
1. generate repository
1. remove, install ravensys-root
1. ravenadm force ravensys-binutils
1. Rename profile directory, recreate directory and packages subdirectory
1. ravenadm force ravensys-gcc
1. ravenadm build ravensys-toolchain
1. ravensw remove ravensys-toolchain-single-standard
1. ravensw add /build/ravenports/releaseXX/packages/All/ravensys-toolchain-single-standard...
