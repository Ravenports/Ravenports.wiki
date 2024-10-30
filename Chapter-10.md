# USES modules

USES macros make it easy to declare requirements and settings for a port. They can add dependencies, change building behavior, add metadata to packages, and so on, all by selecting simple, preset values..

Each section in this chapter describes a possible value for USES, along with its possible arguments. Arguments are appended to the value after a colon (:). Multiple arguments are separated by commas (,).

Example using multiple values
```
USES=                  bison perl
```
Example adding an argument
```
USES=                  libtool:keepla
```
Example adding multiple arguments
```
USES=                  drupal:7,theme
```
Example mixing it all together
```
USES=                  pgsql:9.3+ cpe python:2.7,build
```

## Supported Modules

* [ada](modules_ada)
* [autoreconf](modules_autoreconf)
* [bdb](modules_bdb)
* [bison](modules_bison)
* [bz2](modules_bz2)
* [c++](modules_cxx)
* [cargo](modules_cargo)
* [cclibs](modules_cclibs)
* [charsetfix](modules_charsetfix)
* [clang](modules_clang)
* [cmake](modules_cmake)
* [compiler](modules_compiler)
* [cpe](modules_cpe)
* [cran](modules_cran)
* [curl](modules_curl)
* [desktop-utils](modules_desktop_utils)
* [destdirfix](modules_destdirfix)
* [display](modules_display)
* [dos2unix](modules_dos2unix)
* [execinfo](modules_execinfo)
* [expat](modules_expat)
* [fbsd10fix](modules_fbsd10fix)
* [fontconfig](modules_fontconfig)
* [fonts](modules_fonts)
* [fortran](modules_fortan)
* [freetype](modules_freetype)
* [gem](modules_gem)
* [gettext](modules_gettext)
* [gif](modules_gif)
* [gmake](modules_gmake)
* [gnome-icons](modules_gnome_icons)
* [gold](modules_gold)
* [gprbuild](modules_gprbuild)
* [gtk-doc](modules_gtk_doc)
* [iconv](modules_iconv)
* [intltoolfix](modules_intltoolfix)
* [jpeg](modules_jpeg)
* [libtool](modules_libtool)
* [lua](modules_lua)
* [lz4](modules_lz4)
* [lzo](modules_lzo)
* [macfix](modules_macfix)
* [makeinfo](modules_makeinfo)
* [mbsdfix](modules_mbsdfix)
* [mesa](modules_mesa)
* [meson](modules_meson)
* [mime-info](modules_mimeinfo)
* [mold](modules_mold)
* [mysql](modules_mysql)
* [ncurses](modules_ncurses)
* [ninja](modules_ninja)
* [pcre](modules_pcre)
* [pcre2](modules_pcre2)
* [perl](modules_perl)
* [perl-interp](modules_perl_interp)
* [pgsql](modules_pgsql)
* [php](modules_php)
* [pkgconfig](modules_pkgconfig)
* [png](modules_png)
* [python](modules_python)
* [qt5](modules_qt5)
* [qt6](modules_qt6)
* [readline](modules_readline)
* [ruby](modules_ruby)
* [schemas](modules_schemas)
* [scons](modules_scons)
* [shebangfix](modules_shebangfix)
* [solaris-funcs](modules_solaris-funcs)
* [solfix](modules_solfix)
* [sqlite](modules_sqlite)
* [ssl](modules_ssl)
* [tcl](modules_tcl)
* [tiff](modules_tiff)
* [xz](modules_xz)
* [zlib](modules_zlib)
* [zstd](modules_zstd)

## ada

Arguments: subpackage list (at least one required)

This module will add a runtime dependency on the GCC subpackage containing the Ada runtime libraries (libgnarl and libgnat) on the subpackage indicated by the arguments list.

## autoreconf

Arguments: [none], build

This module pulls in the complete set of GNU autotools.  By default it will automatically run the aclocal, autoconf, autoheader, automake, autopoint and libtoolize tools as necessary.  If the "build" argument is given, the tools are only pulled in but not automatically executed.

## bdb

Arguments: [none], (5 or 6), static  
No given argument implies: 5

This module adds a dependency on either Berkeley Database version 5 or version 6.  If the "static" argument is given, that will be a build dependency on the static BDB package, otherwise the the port will have a BUILD/RUN depends on the shared version of the BDB package.

**READONLY VARIABLES GENERATED**

    BDB_LIB_NAME     : Name of BDB library
    BDB_LIB_CXX_NAME : Name of BDB C++ library
    BDB_INCLUDE_DIR  : Location of BDB include directory
    BDB_LIB_DIR      : Location of the BDB library directory
    BDB_VER          : BDB DB version 

## bison

Arguments: [none], (build or buildrun or run)  
No given argument implies: build

This module defines a dependency on the bison parser generator.  By befault, it's a build only dependency, but a runtime dependency can be defined in addition using the "buildrun" argument or instead by using the "run" argument.  The "build" argument is redundant to no arguments.

## bz2

Arguments: [none], build

This module creates a BUILDRUN dependency on the bzip2 package. Specifying the "build" argument will make bzip2 a build-only dependency.

## c++

Arguments: subpackage list (at least one required)

This module will add a runtime dependency on the GCC subpackage containing the C++ runtime libraries on the subpackage indicated by the arguments list.  This subpackage automatically pulls in the GCC libs subpackage, so explicitly adding the "cclibs" module is redundant (and discouraged).

## cargo

Arguments: [none]

This module creates a BUILD dependency on the Rust programming language, which provides access to the Cargo package manager.

## cclibs

Arguments: subpackage list (at least one required)

This module will add a runtime dependency on the GCC subpackage containing miscellaneous runtime libraries (e.g. libatomic, libcc1, libcilkrts, libitm, libssp, and libgcc_s) on the subpackage indicated by the arguments list.  

## charsetfix

Arguments: [none]

Prevents the port from installing charset.alias. This must be installed only by **libiconv:single:standard** package. CHARSETFIX_MAKEFILEIN can be set to a path relative to WRKSRC if charset.alias is not installed by ${WRKSRC}/Makefile.in.

## clang

Arguments: [none]

This module adds a BUILD dependency on the clang package.

## cmake

Arguments: [none], outsource, run

This module pulls in the cmake make utility as a build dependency.  This can be configure to be a BUILD/RUN dependency if the "run" argument is present.  If the "outsource" argument is present, the build products are created in a directory external to the port's sources.

**INFLUENTIAL PORT VARIABLES**

    CMAKE_ARGS        : Additional arguments passed to make
    CMAKE_BUILD_TYPE  : Defaults to "Release" or "Debug", but can be customized to fit the port
    CMAKE_SOURCE_PATH : Defaults to ${WRKSRC}.  Provides location of source directory

## compiler

Arguments: [none]

This adds a runtime dependency on the ports compiler metapackage.  That is, setting this will cause the port's package to pull in the entire compiler when installed.  It is rarely needed.

## cpe

Arguments: [none]

Include Common Platform Enumeration (CPE) information in package manifest as a CPE 2.3 formatted string. See the 
[CPE specification](http://static.nvd.nist.gov/feeds/xml/cpe/dictionary/official-cpe-dictionary_v2.3.xml) for details. To add CPE information to a port, follow these steps:

> 1. Search for the official CPE para for the software product either by using the NVD's CPE search engine or in the [official CPE dictionary](http://static.nvd.nist.gov/feeds/xml/cpe/dictionary/official-cpe-dictionary_v2.3.xml) (warning, very large XML file). Do not ever make up CPE data.
>
> 1. Add cpe to USES.  The resultant value can be seen with **pkg info** and reviewing annotations/cpe field.  You would see something like 
> ```
> cpe:2.3:a:gnu:gmake:4.2.1:::::dragonfly4.7:x64
> ```
> * The product name defaults to NAMEBASE, but can be reset with CPE_PRODUCT in the specification.
> * The vendor name defaults to the product name, but can be reset with CPE_VENDOR.> 
> * The version defaults to the specification's VERSION, but can be reset with CPE_VERSION.
> * The update field is empty by default, but can be set with CPE_UPDATE
> * The edition field is empty by default, but can be set with CPE_EDITION
> * The language field is empty by default, but can be set with CPE_LANG
> * The software edition field is empty by default, but can be set with CPE_SW_EDITION
> * The software target defaults to the lower case operating system name and major release, but can be reset with CPE_TARGET_SW.
> * The hardware target defaults to the "x86" for 32-bit Intel machines, "x64" for amd64/x86_64 machines and the standard architecture names otherwise.  It can be reset with CPE_TARGET_HW.
> * The "other" field is set to the REVISION number if it's greater than zero.  It can be overridden with CPE_OTHER
> 
> 3. The entire CPE string can be defined with CPE_STR which overrides all other settings.

## cran

Arguments: [none]

This module adds a BUILD/RUN dependency on the cran package, a BUILD dependency on the icu package, and a RUN dependency on the R programming language.

## curl

Arguments: [none], build

This module creates a BUILDRUN dependency on the curl package. Specifying the "build" argument will make curl a build-only dependency.

## desktop-utils

Arguments: [none]

This module creates a BUILDRUN dependency on the desktop-file-utils package.

## destdirfix

Arguments: [none]

This module will correct GNU configure scripts that do not properly support DESTDIR.

## display

Arguments: [none], fetch, extract, patch, configure, build, install, stage, test  
No given argument implies: install 

This module will start the X server early in the directed build phase and shut it down before the end of the phase.  This can occur in multiple phases, which are specified through the arguments.  The module is necessary when a running X server is required to build a port.

## dos2unix

Arguments: [none]

This module is used to convert files from DOS-style line feeds to UNIX-style line feeds.  If none of DOS2UNIX_REGEX, DOS2UNIX_FILES and DOS2UNIX_GLOB variables are defined, all files in ${WRKSRC} will be converted.

**INFLUENTIAL PORT VARIABLES**

    DOS2UNIX_WRKSRC : Top-level path for directory traversal (instead of ${WRKSRC})
    DOS2UNIX_FILES  : List of files of glob pattern relative to ${DOS2UNIX_WRKSRC}
    DOS2UNIX_GLOB   : List of glob patterns find(1) will use to match target files
    DOS2UNIX_REGEX  : A single regular expression used by find(1) to match target files

## execinfo

Arguments: [none], build

This module defines a dependency on the backtrace library, libexecinfo.  By befault, it's a BUILD/RUN dependency but the runtime dependency can be excluded by setting the "build" argument.

## expat

Arguments: [none], build

This module creates a BUILDRUN dependency on the expat package. Specifying the "build" argument will make expat a build-only dependency.

## fbsd10fix

Arguments: [none]

Some ports featuring GNU autotools that haven't seen a release in several years will not configure on FreeBSD Release 10 and later.  The case statements interpret these releases as the ancient FreeBSD release 1.x.  This module will search for the old freebsd patterns and correct them to the port to configure on newer FreeBSD.  The corrections are only applied when Ravenports are built on a FreeBSD host.

## firebird

Arguments: [none], client, server  
No given argument implies: client

This module automatically loads the default version of the Firebird SQL server and/or client and sets them as BUILDRUN dependencies.

**READONLY VARIABLES DEFINED**

    FIREBIRD_VER : Returns the release version of the selected FireBSD server/client

## fontconfig

Arguments: [none], build

This module creates a BUILDRUN dependency on the fontconfig package. Specifying the "build" argument will make fontconfig a build-only dependency.

## fonts

Arguments: [none], fc, fontsdir, fcfontsdir  
No given argument implies: fcfontsdir

**Argument impact**

    fc         : Add @fc ${FONTSDIR} to the "single" subpackage manifest
    fontsdir   : Add @fontsdir ${FONTSDIR} to the "single" subpackage manifest
    fcfontsdir : Add @fcfontsdir ${FONTSDIR} to the "single" subpackage manifest
    none       : No special handling of ${FONTSDIR} in the "single" subpackage manifest

Ports should use USES=fonts with an argument only when necessary.
By default, @fcfontsdir ${FONTSDIR} is added and it updates font
information cache file of fontconfig library, and XLFD entries
in fonts.dir and fonts.scale file, which are directly used by
X server and xfs font server.

Xorg supports TrueType and OpenType via either of the two font
subsystems.  @fcfontsdir is designed to update configuration files for
both of them to register a font file.  Specifically, fc-cache and
mkfontdir utilities are used, respectively.

Ports to install fonts with which mkfontdir or fc-cache do not work well
should use :fc and/or :fontsdir argument.  fc-cache and mkfontdir
get information such as fontname, encoding, etc. from a font file.
However, mkfontdir does not understand information in some scalable
fonts.  Typical examples are TrueType Collection format and
CJK (Chinese, Japanese, and Korean) TrueType font.  The former is
a format which contains multiple fonts in a single file.
While Xorg supports it, mkfontdir does not generate correct
fonts.dir entries from a TTC font.  CJK fonts often require
modifiers in a XFLD entry to enable special feature which mkfontdir
does not support, either.

Note that ports which do not want mkfontdir need to use
a separate FONTSDIR, not shared ones such as misc or TTF.
This is because other ports using @fcfontsdir or @fontsdir
update fonts.dir in these font directories upon installation
and deinstallation.  mkfontdir will overwrite manually-added entries.

**INFLUENTIAL PORT VARIABLES**

    FONTNAME    : Port is required to provide the name of the font
    FONTROOTDIR : defaults to ${PREFIX}/share/fonts; very rarely overridden
    FONTSDIR    : defaults to ${FONTROOTDIR}/${FONTNAME}; probably never overridden

The module may set BUILDRUN dependencies on fontconfig, xorg-mkfontdir, and/or xorg-mkfontscale.

## fortran

Arguments: subpackage list (at least one required)

This module will add a runtime dependency on the GCC subpackage containing the Fortran runtime libraries (libgfortran, libgomp, libquadmath) on the subpackage indicated by the arguments list.  This subpackage automatically pulls in the GCC libs subpackage, so explicitly adding the "cclibs" module is redundant (and discouraged).

## freetype

Arguments: [none], build

This module creates a BUILDRUN dependency on the freetype package. Specifying the "build" argument will make freetype a build-only dependency.

## gem

Arguments: [none], (v31|v32|v33)

This module creates a dependency on RubyGems.

The "v31", "v32", and "v33" arguments specify what version of Ruby to use, whether Ruby 3.1, 3.2, or 3.3 should be used, respectively, with "v32" being the default if not specified.

## gettext

Arguments: [none], (buildrun or build or run), asprintf
No given argument implies: buildrun

The module sets a dependency on the **gettext:runtime:standard** package, primarily so the intl library can be used.  The build, buildrun, and run arguments set BUILD_DEPENDS, BUILDRUN_DEPENDS, and RUN_DEPENDS respectively.  The asprintf argument adds the gettext:asprintf:standard package the same way.  The asprintf library implies a dependency on the gcc c++ libraries. This also sets a dependency on the **gettext:tools:standard** package, primarily to provide access to gettext tools such as msgfmt.

## gif

Arguments: [none], build

This module creates a BUILDRUN dependency on the giflib package. Specifying the "build" argument will make giflib a build-only dependency.

## gmake  

Arguments: [none]

Adds gmake make tool (lite variant) as a build dependency and sets up the environment to use gmake as the default make for the build.

## gnome-icons

Arguments: subpackage (exactly one required)

If a GTK+ port installs Freedesktop-style icons to
Freedesktop-style icons to  ${LOCALBASE}/share/icons, then you should use
this module which ensures that icons are cached and will display properly.
The module is not for QT-based applications.

The module will add a RUN dependency on the gtk-update-icon-cache tool.

## gold

Arguments: [none]

This module adds a linker flag to switch to the Gold linker.

## gprbuild

Arguments: [none], (build or run or buildrun)  
No argument implies: build

This module defines a dependency on the gprbuild software build tool.  The type of dependency can be defined by arguments, although it is a build dependency by default to match the overwhelming use case.

## gtk-doc

Arguments: [none]

This module creates a BUILD dependency on the gtkdoc package.

## iconv

Arguments: [none], (build or buildrun)  
No argument implies: buildrun

This module defines a dependency on iconv library and tool.

**READONLY VARIABLES GENERATED**

    ICONV_CMD            : location of iconv program
    ICONV_LIB            : cflag (-liconv)
    ICONV_PREFIX         : set to ${LOCALBASE}
    ICONV_CONFIGURE_ARG  : typical GNU configure argument for iconv (--with-libiconv-prefix)
    ICONV_CONFIGURE_BASE : typical GNU configure argument for iconv (--with-libiconv)
    ICONV_INCLUDE_PATH   : set to ${LOCALBASE}/include
    ICONV_LIBRARY_PATH   : set to ${LOCALBASE}/lib
    ICONV_LIBRARY        : set to ${LOCALBASE}/lib/libiconv.so

These variables were designed as if there were an alternative iconv location (e.g on the base system) but on Ravenports, this module is the only source for libiconv.

## intltoolfix

Arguments: [none]

This module will automatically adjust _intltool-merge.in_ and _configure_ files to allow libtool to properly work within the Ravenports framework.

## jpeg

Arguments: [none], build, run, buildrun
No argument implies: buildrun

This module adds a dependency on the jpeg-turbo package.  The given argument determines the dependency type.

## libtool

Arguments: [none], keepla, build

Patches libtool scripts. This must be added to all ports that use libtool. The _:keepla_ argument can be used to keep .la files. Some ports do not ship with their own copy of libtool and need a build time dependency on **libtool:single:standard**, use the _:build_ argument to add such dependency.

## lua

Arguments: [none], (5.2 or 5.3), (build or buildrun or run)  
No arguments given implies: "buildrun" and "5.3" (default Lua version)

This module defines a dependency on some version of the Lua language.  The arguments dictate the dependency type and version.  If not arguments are given, the default version of Lua as defined by ravenadm will be selected and both build and runtime dependencies will be assumed.

**READONLY VARIABLES GENERATED**

    LUA_VER_STR     : The Lua version without dots (e.g. "52")
    LUA_VER_FULL    : The full Lua version, (e.g. "5.2.4")
    LUA_CMD         : path to Lua interpreter
    LUAC_CMD        : path to Luac compiler
    LUA_INCDIR      : path to Lua headers
    LUA_MODLIBDIR   : path to Lua module libraries
    LUA_MODSHAREDIR : path to Lua module share directory
    LUA_LIBDIR      : path to Lua libraries (standard LOCALBASE location)

## lz4

Arguments: [none], build

This module creates a BUILDRUN dependency on the lz4 package. Specifying the "build" argument will make lz4 a build-only dependency.

## lzo

Arguments: [none], build

This module creates a BUILDRUN dependency on the lzo package. Specifying the "build" argument will make lzo a build-only dependency.

## macfix

Arguments: [none]

This module utomatically updates scripts to make MacOS have the same library symlinks as their POSIX contemporaries.

## makeinfo

Arguments: [none]

This module creates a build dependency on the makeinfo tool.

## mbsdfix

Arguments: [none]

This module automatically adds MidnightBSD support to GNU autotools scripts.

## mesa

Arguments: [none]

This module creates a BUILDRUN dependency on the _libs_ subpackage of the mesa port.

## meson

Arguments: [none]

This module creates a build dependency on the meson build system, which in turn creates a build dependency on the ninja build system.

**INFLUENTIAL PORT VARIABLES**

    MESON_ARGS      : Arguments list passed to meson (format: -Denable_foo=true)
    MESON_BUILD_DIR : Path to the build directory (default: ${WRKSRC}/_build)

## mime-info

Arguments: [none]

This module adds a RUN dependency on the shared-mime-info package.

## mold

Arguments: [none]

This module adds a BUILD dependency on the mold package.

## mysql

Arguments: [none], (server or client)  
No arguments given implies: client

This module creates a build and runtime dependency of the default version of MySQL or its derivatives as configured the by ravenadm tool.  By default this dependency is only on the client subpackage, but if a dependency on the server is _also_ required, use the "server" argument to indicate this.

This module handles MySQL from oracle, MariaDB and the Percona and Galera derivatives.

**READONLY VARIABLES GENERATED**

    MYSQL_VER : Version of database used (e.g. 5.7.18)

## ncurses

Arguments: [none], static

This module sets BUILDRUN_DEPENDS by adding either **ncurses:primary:standard** or **ncurses:static:standard**; the latter occurs in the presence of the "static" argument.  The following variables are then defined:
```
NCURSESBASE=           ${LOCALBASE}
NCURSESINC=            ${NCURSESBASE}/include/ncurses
NCURSESLIB=            ${NCURSESBASE}/lib
```
If the buildsheet contains
```
NCURSES_PATH=          yes
```
then CFLAGS is augmented:
```
CFLAGS+=               -Wl,-rpath,${NCURSESRPATH}
```
otherwise LDFLAGS is augmented:
```
LDFLAGS+=               -Wl,-rpath,${NCURSESRPATH}
```

## ninja

Arguments: [none]

This module creates a build dependency on the ninja build system.
The cmake module must be specified whenever the ninja module is specified.

## pcre

Arguments: [none], build

This module creates a BUILDRUN dependency on the pcre package. Specifying the "build" argument will make pcre a build-only dependency.

## pcre2

Arguments: [none], build

This module creates a BUILDRUN dependency on the pcre2 package. Specifying the "build" argument will make pcre2 a build-only dependency.

## perl

Arguments: [none], configure, buildmod, buildmodtiny, run

This module handles perl dependencies.  Given the argument:
* (none), BUILDRUN_DEPENDS is set to the default perl interpreter
* configure, BUILDRUN_DEPENDS is set to the default perl interpreter plus perl is used to configure the port
* buildmod (cannot be used with buildmodtiny), BUILD_DEPENDS or BUILDRUN_DEPENDS is set to the default perl interpreter (depending if the "run" argument is set), plus p5-Module-Build is added to BUILD_DEPENDS and used to build the module.
* buildmodtiny (cannot be used with buildmod), BUILD_DEPENDS or BUILDRUN_DEPENDS is set to the default perl interpreter (depending if the "run" argument is set), plus p5-Module-Build-Tiny is added to BUILD_DEPENDS and used to build the module
* build, add perl interpreter to BUILD_DEPENDS unless it's "configure" is present (then ignored), "buildmod" or "buildmodtiny" is present (then BUILDRUN_DEPENDS is used instead of RUN_DEPENDS)
* run, adds perl interpreter to RUN_DEPENDS unless it's "configure" is present (then ignored), "buildmod" or "buildmodtiny" is present (then BUILDRUN_DEPENDS is used instead of RUN_DEPENDS)

There are also a number of read-only variables possibly used by perl ports, but normally not.

## perl-interp

Arguments: [none]

This module is strictly used by the perl interpreter ports and carries most of the common make code.

## pgsql

Arguments: [none], (all or ((client or server), plperl, plpython, pltcl, contrib)), build  
No arguments given implies: client

This module defines a dependency on the default version of PostgreSQL as configured by the ravenadm tool.  Without arguments, this dependency will be limited to the client subpackage but set for both build and runtime cases.  The various subpackages can be set individually ("plperl", "plpython", "pltcl", "contrib") as well as the "server" subpackage which requires the "client" subpackage.  If a dependency on the entire set of PostgreSQL subpackage is needed, just use the "all" argument.

**READONLY VARIABLES GENERATED**

    PGSQL_VER : Version of database used (e.g. 9.4.11)

## php

Arguments: [none], phpize, ext, zend, build, cli, (cgi|mod), web, embed, (56|71|72)
No given argument implies: RUN dependency on default version of PHP

**Argument impact**

    phpize   : Use to build a PHP extension.
    ext      : Use to build, install and register a PHP extension.
    zend     : Use to build, install and register a Zend extension.
    build    : Set PHP also as a build dependency.
    cli      : Require the CLI version of PHP.
    cgi      : Require the CGI version of PHP.
    mod      : Require the Apache Module for PHP.
    web      : Require the Apache Module or the CGI version of PHP.
    embed    : Require the embedded library version of PHP.
    56       : Specify latest PHP 5.6.x (otherwise use default PHP)
    71       : Specify latest PHP 7.1.x (otherwise use default PHP)
    72       : Specify latest PHP 7.2.x (otherwise use default PHP)

If the port requires a predefined set of PHP extensions, they can be
listed in this way:

    PHP_EXTENSIONS=             ext1 ext2 ext3

The extensions are considered RUN dependencies unless the ":build" argument
is present, in which case they are considered BUILDRUN dependencies.

PHP and Zend extensions built with ":ext" or ":zend" arguments are automatically enabled
when the port is installed.  Each port creates a PHP_EXT_INI_FILE file and
registers the extension in it.

The PHP_EXT_INI_FILE file has a priority number embedded into its name so that
extensions are loaded in the right order.  The priority is defined by
PHP_MOD_PRIORITY and is a number between 00 and 99.

For extensions that do not depend on any extension, the priority is
automatically set to 20.  Conversely, dependent extensions have their
priority set to 30.  Some extensions may need to be loaded before
everything else (e.g. opcache), or after priority 30 extensions.  In those
cases, add PHP_MOD_PRIORITY=XX in the port's Makefile.

For example:
```
USES=                   php:ext
PHP_EXTENSIONS=	        xml wddx
PHP_MOD_PRIORITY=       40
```

The port may define PHP_HEADER_DIRS to copy additional headers to package

**INFLUENTIAL PORT VARIABLES**

    PHP_EXTENSIONS   : list of extensions to add as dependencies
    PHP_MOD_PRIORITY : dictate order module is loaded by overriding its priority
    PHP_HEADER_DIRS  : specify additional headers to install for the module

## pkgconfig

Arguments: [none], (build or buildrun or run)  
No arguments given implies: build

The module sets an appropriate dependency on the **pkgconfig:single:standard** to provide access to the pkg-config program.

## png

Arguments: [none], build, run, buildrun
No argument implies: buildrun

This module adds a dependency on the png package.  The given argument determines the dependency type.

## python

Arguments: [none], (v11|v12), wheel, sutools, build

This module creates a dependency on the Python programming language.

The "v11" and "v12" arguments specify whether Python 3.11 or 3.12 should be used, respectively, with "v12" being the default if not specified.

The "wheel" argument adds a build dependency on **python-pip:single:v11** or **python-pip:single:v12**, depending on the specified Python version. Same goes with "sutools" argument, for **python-setuptools:single**.

Specifying the "build" argument will make Python a build-only dependency.

## qt5

Arguments: [none]

This module is only used to build the Qt5 framework, and should not be used by other ports.

## qt6

Arguments: [none]

This module is only used to build the Qt6 framework, and should not be used by other ports.

## readline

Arguments: [none]

This module creates a BUILD/RUN dependency on the readline library.

## ruby

Arguments: [none], (v31|v32|v33), build

This module creates a dependency on the Ruby programming language.

The "v31", "v32", and "v33" arguments specify whether Ruby 3.1, 3.2, or 3.3 should be used, respectively, with "v32" being the default if not specified.

Specifying the "build" argument will make Ruby a build-only dependency.


## schemas

Arguments: [none]

This module creates a RUN dependency on the glib package, used when the package installs GSettings schemas.

## scons

Arguments: [none]

This module configures the port to use the python-based SCONS build utility.  It is a build-only dependency.

## shebangfix

Arguments: [none]

A lot of software uses incorrect locations for script interpreters, most notably /usr/bin/perl and /bin/bash. The shebangfix macro fixes shebang lines in scripts listed in SHEBANG_REGEX, SHEBANG_GLOB, or SHEBANG_FILES. The shebangfix macro is run from ${WRKSRC}, so it can contain paths that are relative to ${WRKSRC}. It can also deal with absolute paths if files outside of ${WRKSRC} require patching. For example:
```
USES=                   shebangfix
SHEBANG_FILES=          scripts/foobar.pl scripts/*.sh
```

If SHEBANG_REGEX is defined, any definition for SHEBANG_GLOB or SHEBANG_FILES is ignored.  The variable causes the selection of target files using a regular expression pattern:
```
SHEBANG_REGEX=          ./scripts/.*\.(sh|pl|perl|cgi)
```
Likewise, if any definition of SHEBANG_FILES is ignored if SHEBANG_GLOB is defined.  The glob pattern is feed into the find program to find all matching files regardless of path.  It is typically used with many files spread across many subdirectories:
```
SHEBANG_GLOB=           *.py hpps pstotiff
```
Currently Bash, Java, Ksh, Lua, Perl, PHP, Python, Ruby, Tcl, and Tk are supported by default.  There are three configuration variables:

**SHEBANG_LANG**

- The list of supported interpreters.

**_interp_\_CMD**

- The path to the command interpreter. The default value is ${LOCALBASE}/bin/_interp_.

**_interp_\_OLD_CMD**

- The list of wrong invocations of interpreters. These are typically obsolete paths, or paths used on other operating systems that are incorrect with Ravenports. They will be replaced by the correct path in _interp__CMD. This list will always be part of interp_OLD_CMD: "/usr/bin/env _interp_" /bin/_interp_ /usr/bin/_interp_.

To add another interpreter, set SHEBANG_LANG. For example:

    SHEBANG_LANG=          lua
    
_interp_\_OLD_CMD will contain multiple values. Any entry with spaces must be quoted. For example, if it was not already   defined, the Ksh entry could be defined as:

    SHEBANG_LANG=          ksh
    SHEBANG_OLD_KSH=       "/usr/bin/env ksh" /bin/ksh /usr/bin/ksh
    SHEBANG_NEW_KSH=       ${LOCALBASE}/bin/ksh

Some software uses strange locations for an interpreter. For example, an application might expect Python to be located in /opt/bin/python2.7. The strange path to be replaced can be declared in the port Makefile:

    SHEBANG_OLD_PYTHON=    /opt/bin/python2.7

> NOTE:  
> The fixing of shebangs is done during the patch phase. If scripts are created with incorrect shebangs during the build phase, the build process (for examples, the configure script, or the Makefiles) must be patched to generate the right shebangs. Correct paths for supported interpreters are available in _interp_\_CMD.

## solaris-funcs

Arguments: [none]

This module inserts static functions into source code on a per-file basis to allow building on the old Solaris 10.

The following functions/headers are supported:

* asprintf/vasprintf
* mkdtemp
* dirfd
* strnlen
* strndup
* strsep
* strcasestr
* getline
* timegm
* err.h

Use the SOL_FUNCTIONS variable to specify which files to be patched. The format is `function:path-to-file`, where `function` is one of the functions/headers listed above and `path-to-file` is a filename relative to WRKSRC.

## solfix

Arguments: [none]

This module automatically corrects ancient configure and libtool scripts so that i?86 triplets are converted to x86_64 triplets.

## sqlite

Arguments: [none]

This module sets a BUILD/RUN dependency SQLite version 3.

## ssl

Arguments: [none], build, run, buildrun

This module creates a dependency on the SSL library specified by an argument, with the user-preferred SSL library or else "libressl" being the default if not specified.

The "build", "run", and "buildrun" arguments determine the dependency type.


## tcl

Arguments: [none], (8.5|8.6), tk, build, run

This module creates a dependency on the Tcl programming language.

The "8.5" and "8.6" arguments specify whether Tcl 8.5 or 8.6 should be used, respectively, with "8.6" being the default if not specified.

The "tk" argument adds a dependency on the Tk toolkit.

The "build" and "run" arguments determine the dependency type.

## terminfo

Arguments: subpackage (exactly one required)

This module causes the "@terminfo" keyword to be added the packing manifest of the subpackage indicated in the argument.  This is required for ports that install files to ${PREFIX}/share/misc that end in the ".terminfo" extension.
```
USES=                   gmake terminfo:single
```

## tiff

Arguments: [none], build

This module creates a BUILDRUN dependency on the tiff package. Specifying the "build" argument will make tiff a build-only dependency.

## xz

Arguments: [none], build

This module creates a BUILDRUN dependency on the xz package. Specifying the "build" argument will make xz a build-only dependency.

## zlib

Arguments: [none]

This module creates a BUILDRUN dependency on the zlib package.

## zstd

Arguments: [none], build

This module creates a BUILDRUN dependency on the zstd package. Specifying the "build" argument will make zstd a build-only dependency.

| Previous Chapter: [Port Options](../wiki/Chapter-9) | [home](Ravenporters_Guide) | Next Chapter: [Special considerations](../wiki/Chapter-11)  |
| ----- |:-----:| -----:|