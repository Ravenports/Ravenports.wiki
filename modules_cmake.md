# Module: cmake

### Arguments

* none
* "insource"
* "run"

### Description

The module sets cmake as the build tool for the port instead of the default bmake program.
By default, cmake is a build dependency that creates files outside of the source tree, specially inside the ${WRKDIR}/.build directory.

If the "run" argument is present, cmake will also be set as a runtime dependency. 
If the "insource" argument is present, cmake will build the project within the source tree.  This is not recommended, but occasionally a cmake project is badly written and building it inside the tree is the only possible option.

#### Settings that can be overridden from the specification file
```
CMAKE_ARGS	        Additional arguments passed to cmake
			Default: none
                        See cmake.mk module for list sent to all cmake projects
 
CMAKE_BUILD_TYPE        Type of build (cmake predefined build types).
                        Projects may have their own build profiles.
                        CMake supports the following types: Debug, Release, RelWithDebInfo and MinSizeRel.
                        Debug and Release profiles respect system CFLAGS
                        RelWithDebInfo and MinSizeRel will set CFLAGS to "-O2 -g" and "-Os -DNDEBUG"
                        Default if WITH_DEBUG is set: "Debug"
                        Default if WITH_DEBUG not set: "Release"

CMAKE_SOURCE_PATH       Path to the source directory
                        Default: ${WRKSRC}

CMAKE_INSTALL_PREFIX    Root where files should be installed
                        Default: "/raven"
```

### Ravenadm Incorporation
```
If "run" argument present:
BUILDRUN_DEPENDS+=      cmake:primary:std

otherwise:
BUILD_DEPENDS+=         cmake:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)