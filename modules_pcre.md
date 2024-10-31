Module: pcre

### Arguments

"build" or "buildrun" (implied)

### Description

This module defines a dependency on version 1 of the Perl Compatible Regular Expressions library.

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       pcre:dev:std

if argument does not contain "build":
BUILDRUN_DEPENDS+=    pcre:primary:std
```
***
[Back to Modules List](../wiki/Chapter-10)