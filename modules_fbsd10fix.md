Module: fbsd10fix

### Arguments

none

### Description

Some ports featuring GNU autotools that haven't seen a release in several years will not configure on FreeBSD Release 10 and later. 
The case statements interpret these releases as the ancient FreeBSD release 1.x. 
This module will search for the old freebsd patterns and correct them to the port to configure on newer FreeBSD. 
The corrections are only applied when Ravenports are built on a FreeBSD host.

### Ravenadm Incorporation
none

***
[Back to Modules List](../wiki/Chapter-10)