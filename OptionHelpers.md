The setting of every option can modify specification variables.  This is a complete list of knobs (aka Helpers) that perform these powerful modifications

| Name of variable  | Opt X | Result |
| :---              | :---: | :---   |
| [\[x]].1.ALL_TARGET       | **ON** | Add content to ALL_TARGET list
| [\[x]].1.BROKEN           | **ON** | Add content to BROKEN
| [\[x]].1.BUILD_DEPENDS    | **ON** | Add content to BUILD_DEPENDS list
| [\[x]].1.CFLAGS           | **ON** | Add content to CFLAGS list
| [\[x]].0.CMAKE_ARGS       | OFF    | Add content to CMAKE_ARGS list
| [\[x]].1.CMAKE_ARGS       | **ON** | Add content to CMAKE_ARGS list
| [\[x]].2.CMAKE_BOOL_T     | OFF    | Add "-D{content}:BOOL=false" to CMAKE_ARGS
|                           | **ON** | Add "-D{content}:BOOL=true" to CMAKE_ARGS
| [\[x]].2.CMAKE_BOOL_F     | OFF    | Add "-D{content}:BOOL=true" to CMAKE_ARGS
|                           | **ON** | Add "-D{content}:BOOL=false" to CMAKE_ARGS
| [\[x]].0.CONFIGURE_ARGS   | OFF    | Add content to CONFIGURE_ARGS list
| [\[x]].1.CONFIGURE_ARGS   | **ON** | Add content to CONFIGURE_ARGS list
| [\[x]].2.CONFIGURE_ENABLE | OFF    | Add "--disable-{content}" to CONFIGURE_ARGS list
|                           | **ON** | Add "--enable-{content}" to CONFIGURE_ARGS list
| [\[x]].1.CONFIGURE_ENV    | **ON** | Add content to CONFIGURE_ENV list
| [\[x]].2.CONFIGURE_WITH   | OFF    | Add "--without-{content}" to CONFIGURE_ARGS list
|                           | **ON** | Add "--with-{content}" to CONFIGURE_ARGS list
| [\[x]].1.CPPFLAGS         | **ON** | Add content to CPPFLAGS list
| [\[x]].1.DF_INDEX         | **ON** | Add content to DF_INDEX list
| [\[x]].1.EXTRA_PATCHES    | **ON** | Add content to EXTRA_PATCHES list
| [\[x]].1.EXTRACT_DEPENDS  | **ON** | Add content to EXTRACT_DEPENDS list
| [\[x]].1.EXTRACT_ONLY     | **ON** | Add content to EXTRA_ONLY list
| [\[x]].1.GH_ACCOUNT       | **ON** | Add content to GH_ACCOUNT list
| [\[x]].1.GH_PROJECT       | **ON** | Add content to GH_PROJECT list
| [\[x]].1.GH_SUBDIR        | **ON** | Add content to GH_SUBDIR list
| [\[x]].1.GH_TAGNAME       | **ON** | Add content to GH_TAGNAME list
| [\[x]].1.GH_TUPLE         | **ON** | Add content to GH_TUPLE list
| [\[x]].1.IGNORE           | **ON** | Add content to IGNORE
| [\[x]].1.IMPLIES          | **ON** | Causes content to be set ON also
| [\[x]].1.INFO             | **ON** | Add content to INFO list
| [\[x]].1.INSTALL_TARGET   | **ON** | Add content to INSTALL_TARGET list
| [\[x]].1.KEYWORDS         | **ON** | Add content to KEYWORDS list
| [\[x]].1.LDFLAGS          | **ON** | Add content to LDFLAGS list
| [\[x]].1.LIB_DEPENDS      | **ON** | Add content to LIB_DEPENDS list
| [\[x]].1.MAKE_ARGS        | **ON** | Add content to MAKE_ARGS list
| [\[x]].1.MAKE_ENV         | **ON** | Add content to MAKE_ENV list
| [\[x]].1.PATCHFILES       | **ON** | Add content to PATCHFILES list
| [\[x]].1.PLIST_SUB        | **ON** | Add content to PLIST_SUB list
| [\[x]].1.PREVENTS         | **ON** | Causes content to set content OFF
| [\[x]].0.QMAKE            | OFF    | Add content to QMAKE_ARGS
| [\[x]].1.QMAKE            | **ON** | Add content to QMAKE_ARGS
| [\[x]].1.RUN_DEPENDS      | **ON** | Add content to RUN_DEPENDS list
| [\[x]].1.SUB_FILES        | **ON** | Add content to SUB_FILES list
| [\[x]].1.SUB_LIST         | **ON** | Add content to SUB_LIST list
| [\[x]].1.TEST_TARGET      | **ON** | Add content to TEST_TARGET list
| [\[x]].1.USES             | **ON** | Add content to USES list
| [\[x]].0.VARS_= FOO=bar_  | OFF    | Set or append FOO with "bar" 
| [\[x]].1.VARS_= FOO=bar_  | **ON** | Set or append FOO with "bar"
