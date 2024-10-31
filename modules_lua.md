Module: lua

### Arguments

* "build" (implied)
* "run"
* "buildrun"
* "tools"
* "5.2" or "5.3" or "5.4" (implied)

### Description

This module defines a dependency on the specified version of the Lua language, or version 5.4 if no version is specified.

The following variables are exported by this module:
```
LUA_VER_STR     : The Lua version without dots  (e.g. "52")
LUA_VER_FULL    : The full Lua version,         (e.g. "5.2.4")
LUA_CMD         : path to Lua interpreter       (lua${LUA_VER_STR})
LUAC_CMD        : path to Luac compiler         (luac${LUA_VER_STR})
LUA_INCDIR      : path to Lua headers           (${LOCALBASE}/include/lua${LUA_VER_STR})
LUA_MODLIBDIR   : path to Lua module libraries  (${LOCALBASE}/lib/lua/${LUA_VER})
LUA_MODSHAREDIR : path to Lua share directory   (${LOCALBASE}/share/lua/${LUA_VER})
LUA_LIBDIR      : path to Lua libraries         (${LOCALBASE}/lib)
```

### Ravenadm Incorporation
```
if arguments contain "buildrun" -or- contains both "run" and "build":
   BUILD_DEPENDS+=     luaXX:dev:std
   BUILDRUN_DEPENDS+=  luaXX:primary:std
else if arguments contain "build":
   BUILD_DEPENDS+=     luaXX:dev:std
   BUILD_DEPENDS+=     luaXX:primary:std
else:
   RUN_DEPENDS+=       luaXX:primary:std

if arguments contain "tools":
    BUILD_DEPENDS+=     luaXX:tools:std

XX = "52", "53", or "54" depending on version arguments.  
If multiple versions present "52" > "53" > "54"
```

***
[Back to Modules List](../wiki/Chapter-10)