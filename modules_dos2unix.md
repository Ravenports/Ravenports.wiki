Module: dos2unix

### Arguments

none

### Description

This module is used to convert files from DOS-style line feeds to UNIX-style line feeds.
If none of the following variables (DOS2UNIX_REGEX, DOS2UNIX_FILES, DOS2UNIX_GLOB) are defined on the
specification file, all files in present in ${WRKSRC} will be converted.

#### Variables that can be defined in specification file
```
DOS2UNIX_REGEX     Regular expression to match files relative to ${DOS2UNIX}
DOS2UNIX_FILES     List of files of glob pattern relative to ${DOS2UNIX_WRKSRC}
DOS2UNIX_GLOB      List of glob patterns find(1) will use to match files relative to ${DOS2UNIX_WRKSRC}
DOS2UNIX_WRKSRC    Top-level path for directory traversal
                   Default: ${WRKSRC}
```
All matched files will have their DOS endings converted to line feeds.

### Ravenadm Incorporation
None

***
[Back to Modules List](../wiki/Chapter-10)
