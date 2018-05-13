# Making a New Port

Interested in making a new port, or upgrading existing ports? Great!

This document will describe the source components of the port and how to "compile" them into single buildsheet.  The buildsheets are what are published and/or distributed on a regular basis, and what the ravenadm tool uses to build the resultant packages.  Errors with the port specification are detected at "compile-time"; the ravenadm tool can fully build test the new buildsheet and this test can be used as Quality Assurance for port update submissions.

This documentation is expected to be comprehensive and current.  It should not be necessary to review other sources of documentation in order to create the port source components.

## Build cycle of a package

There are seven major phases during the building of a port to create a package.  These are executed as Makefile targets.

1. Phase: **fetch**  
The fetch target is responsible for making sure that the distribution tarballs and patch files exists locally in DISTDIR. If the target cannot find the required files in DISTDIR, it will attempt to retrieve the file from the URL at the DL_SITE specified for that tarball. This requires direct access to the Internet, of course.  Upon success, the file is moved to DISTDIR where it remains available for future use.

2. Phase: **extract**  
The port's distribution file or files are unpacked to the WRKDIR temporary directory by this target.

3. Phase: **patch**  
First, any patches defined in the PATCHFILES array are applied. Then, if any patch files named patch-* are found in PATCHDIR (patches subdirectory), they are applied in alphabetical order.

4. Phase: **configure**  
This target configures the build if necessary.  It can do any one of several different things.
    * If it exists, scripts/configure is run.
    * If HAS_CONFIGURE or GNU_CONFIGURE is set, WRKSRC/configure is run.

5. Phase: **build**  
This target is responsible for descending into the port's private working directory (WRKSRC) and building it.

6. Phase: **stage**  
This target installs the built files into a temporary staging directory in preparation for packaging.

7. Phase: **package**
This target will create one or more packages (aka subpackages) using the provided manifests and the contents of the staging directory.  These packages are the basis of assembling repositories, and the pkg(8) tool can install packages directly to the host system.  Note that there is no "install" phase in the port build cycle.

| Previous Chapter: [Introduction](../wiki/Chapter-1) | [home](Ravenporters_Guide) | Next Chapter: [Specification](../wiki/Chapter-3)  |
| ----- |:-----:| -----:|