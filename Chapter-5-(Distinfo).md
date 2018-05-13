# Distinfo

If one or more DISTFILES are defined in the specification, a distinfo file must be created.  The distinfo file has one line per defined DISTFILE, and that line contains: 
 1. the name of the file (including the distribution subdirectory if one is defined)
 1. the size of the file in bytes
 1. the SHA-256 digest of the file.

Example:
```
72b24ded17d687193c3366d0ebe7cde1e6b18f0df8c55438ac95be39e8a30613      4984397 libiconv-1.14.tar.gz
1fb7afc12b1f76c86340b29df65891b82c6dc4d579167125bf9be39854aef53e          970 libiconv-1.14-ja-1.patch.gz
```

To generate the file, change to the port's ravensource directory and execute the following command:
```
ravenadm dev distinfo
```

That command will spawn a slave jail, generate the port makefile, run the **make makesum** command inside the jail, and copy the produced file back to the current directory.


| Previous Chapter: [Descriptions](../wiki/Chapter-4) | [home](Ravenporters_Guide) | Next Chapter: [Manifests](../wiki/Chapter-6)  |
| ----- |:-----:| -----:|