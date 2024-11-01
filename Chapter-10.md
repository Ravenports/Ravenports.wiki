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
* [fortran](modules_fortran)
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


| Previous Chapter: [Port Options](../wiki/Chapter-9) | [home](Ravenporters_Guide) | Next Chapter: [Special considerations](../wiki/Chapter-11)  |
| ----- |:-----:| -----:|