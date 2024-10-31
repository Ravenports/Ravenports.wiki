Module: mysql

### Arguments

* client
* server
* build

### Description

This module handles the dependency on a MySQL server, which includes the MariaDB family as well.
The current versions of MySQL this modules handles are:

* mysql80 (version 8.0.x, default)
* mysql84 (version 8.4.x)
* mysql (innovation / bleeding edge)
* mariadb105 (version 10.5.x)
* mariadb106 (version 10.6.x)
* mariadb1011 (version 10.11.x)
* mariadb11 (version 11.x / bleeding edge)

The version is selected by setting a specific version of mysql in ravenadm versions menu.  The default is to use MySQL 8.0 (as of the time of writing).

### Ravenadm Incorporation
```
BUILD_DEPENDS+= <version>:dev:std
if arguments contain "build":
   BUILDRUN_DEPENDS+= <version>:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)