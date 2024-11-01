Module: mysql

### Arguments

* none
* "server"
* "build"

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

The client subpackage is always installed.
The server subpackage is installed when "server" is in the argument list.

#### Readonly variables exported by module:
```
MYSQL_VER : Version of database used (e.g. 5.7.18)
```

### Ravenadm Incorporation
```
BUILD_DEPENDS+= <version>:dev:std

if arguments contain "build":
    BUILD_DEPENDS+= <version>:client:std
else:
    BUILDRUN_DEPENDS+= <version>:client:std

if arguments contain "server":
   if arguments contain "build":
      BUILD_DEPENDS+= <version>:server:std
   else:
      BUILDRUN_DEPENDS+= <version>:client:std
```

***
[Back to Modules List](../wiki/Chapter-10)