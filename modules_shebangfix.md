Module: shebangfix

### Arguments

none

### Description

A lot of software uses incorrect locations for script interpreters, most notably /usr/bin/perl and /bin/bash. The shebangfix macro fixes shebang lines in scripts listed by the following definitions:
```
SHEBANG_REGEX   a regular expression to match files that needs to be converted
SHEBANG_FILES   list of files or glob pattern relative to ${WRKSRC} (or ${WRKDIR})
SHEBANG_GLOB    list of glob pattern find(1) will match with
SHEBANG_ADD_SH  list of files or glob pattern to prefix found files with "#!/bin/sh"\n\n"
```
Any combination of the four lists is allowed.

#### Example of SHEBANG_FILES usage:
```
USES=                   shebangfix
SHEBANG_FILES=          scripts/foobar.pl scripts/*.sh
```

#### Example of SHEBANG_REGEX usage:
The variable causes the selection of target files using a regular expression pattern:
```
USES=                   shebangfix
SHEBANG_REGEX=          ./scripts/.*\.(sh|pl|perl|cgi)
```

#### Example of SHEBANG_GLOB usage:
The glob pattern is feed into the find program to find all matching files regardless of path.  It is typically used with many files spread across many subdirectories:
```
USES=                   shebangfix
SHEBANG_GLOB=           *.py hpps pstotiff
```

#### Example of SHEBANG_ADD_SH usage:
This will fix Bourne shell scripts that a lacking the shebang.
```
USES=                   shebangfix
SHEBANG_ADD_SH=         bc/fix-libmath_h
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

### Ravenadm Incorporation

none

***
[Back to Modules List](../wiki/Chapter-10)