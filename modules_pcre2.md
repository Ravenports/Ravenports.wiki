Module: pcre2

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on version 2 of the Perl Compatible Regular Expressions library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       pcre2:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    pcre2:primary:std
```
***
[Back to Modules List](../wiki/Chapter-10)