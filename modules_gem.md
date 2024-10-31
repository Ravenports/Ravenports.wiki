Module: gem

### Arguments

* "skiplist"
* "v31" or "v32" or "v33"

### Description

This module has the logic to build ruby gem ports.
Every gem port is generated and the generator automatically adds USES+= gem to the specification file.
The logic changes based on which variant is being built.

If the argument list contains "skiplist", the packing list auto-generation is suppressed
(which requires the manifest to be manually provided).

### Ravenadm Incorporation
```
BUILDRUN_DEPENDS+=	ruby-rubygems:single:v(31,32,33)
```

***
[Back to Modules List](../wiki/Chapter-10)