# Module: pgsql

### Arguments

* none (implies buildrun client)
* "server"
* "client"
* "plperl"
* "plpython"
* "pltcl"
* "contrib"
* "all"
* "build"

### Description

This module handles the dependency on a PostGreSQL server.
The current versions of pgsql this modules handles are:

* Major release 13
* Major release 14
* Major release 15
* Major release 16
* Major release 17

The version is selected by setting a specific version of pgsql in ravenadm versions menu.  The default is to use release 16 (as of the time of writing).

Any combination of the subpackages can be selected for dependency assignment.
Selecting "all" is a shortcut to selecting the entire package set as a dependency.
Adding "build" to the argument list will prohibit setting pgsql as a runtime dependency.

#### Readonly variables exported by module:
```
PGSQL_VER : Version of database used (e.g. 16.4)
```

### Ravenadm Incorporation
```
BUILD_DEPENDS+=              postgresqlXX:dev:std

If no arguments are specified:
   BUILDRUN_DEPENDS+=        postgresqlXX:client:std

else if arguments contain "all":
   BUILD(RUN)_DEPENDS+=      postgresqlXX:set:std

else:
   if arguments contain "client":
      BUILD(RUN)_DEPENDS+=   postgresqlXX:client:std
   if arguments contain "server":
      BUILD(RUN)_DEPENDS+=   postgresqlXX:server:std
   if arguments contain "plperl":
      BUILD(RUN)_DEPENDS+=   postgresqlXX:plperl:std
   if arguments contain "plpython":
      BUILD(RUN)_DEPENDS+=   postgresqlXX:plpython:std
   if arguments contain "pltcl":
      BUILD(RUN)_DEPENDS+=   postgresqlXX:pltcl:std
   if arguments contain "contrib":
      BUILD(RUN)_DEPENDS+=   postgresqlXX:contrib:std

By default the dependencies are the BUILDRUN type, but if the arguments contain "build"
The dependencies are of type BUILD (excluding the case of no provided arguments).

If the only argument is "build", only the dev subpackage is pulled in.
```

***
[Back to Modules List](../wiki/Chapter-10)