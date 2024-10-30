# Module: cpe

### Arguments

none

### Description

This module causes CPE information about the port to be embedded into the package annotations as a CPE 2.3 formatted string.
It is instrumental in performing vulnerability audits.  See the 
[CPE specification](http://static.nvd.nist.gov/feeds/xml/cpe/dictionary/official-cpe-dictionary_v2.3.xml) for details. To add CPE information to a port, follow these steps:

1. Search for the official CPE para for the software product either by using the NVD's CPE search engine or in the [official CPE dictionary](http://static.nvd.nist.gov/feeds/xml/cpe/dictionary/official-cpe-dictionary_v2.3.xml) (warning, very large XML file). Do not ever make up CPE data.
1. Add cpe to USES.  The resultant value can be seen with **rvn info** and reviewing annotations/cpe field.  You would see something like 
```
cpe:2.3:a:gnu:gmake:4.2.1:::::dragonfly4.7:x64
```

#### Specification variables that define the CPE identifier
```
CPE_PART          Defaults to "a" for "application".
CPE_PRODUCT       Defaults to ${PORTNAME}.
CPE_VENDOR        Defaults to same as ${CPE_PRODUCT}.
CPE_VERSION       Defaults to ${PORTVERSION}.
CPE_UPDATE        Defaults to empty string.
CPE_EDITION       Defaults to empty string.
CPE_LANG          Defaults to empty string.
CPE_SW_EDITION    Defaults to empty.
CPE_TARGET_SW     Defaults to the operating system name and version
CPE_TARGET_HW     Defaults to x86 for i386, x64 for amd64, and otherwise ${ARCH}.
CPE_OTHER         Defaults to ${PORTREVISION} if non-zero.
```

### Ravenadm Incorporation

None

***
[Back to Modules List](../wiki/Chapter-10)