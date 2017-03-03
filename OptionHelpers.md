The setting of every option can modify specification variables.  This is a complete list of knobs (aka Helpers) that perform these powerful modifications

| Name of variable  | Opt X | Result |
| :---              | :---: | :---   |
| [\[x]].1.ALL_TARGET       | **ON** | Add content to ALL_TARGET list
| [\[x]].1.CFLAGS           | **ON** | Add content to CFLAGS list
| [\[x]].0.CMAKE_ARGS       | OFF    | Add content to CMAKE_ARGS list
| [\[x]].1.CMAKE_ARGS       | **ON** | Add content to CMAKE_ARGS list
| [\[x]].2.CMAKE_BOOL_T     | OFF    | Add "-D{content}:BOOL=false" to CMAKE_ARGS
| " "                       | **ON** | Add "-D{content}:BOOL=true" to CMAKE_ARGS
| [\[x]].2.CMAKE_BOOL_F     | OFF    | Add "-D{content}:BOOL=true" to CMAKE_ARGS
| " "                       | **ON** | Add "-D{content}:BOOL=false" to CMAKE_ARGS
| OPT0_CONFIGURE_ARGS[X]   | OFF    | Add content to CONFIGURE_ARGS list
| OPT1_CONFIGURE_ARGS[X]   | **ON** | Add content to CONFIGURE_ARGS list
| OPT2_CONFIGURE_ENABLE[X] | OFF    | Add "--disable-{content}" to CONFIGURE_ARGS list
| " "                      | **ON** | Add "--enable-{content}" to CONFIGURE_ARGS list
| OPT1_CONFIGURE_ENV[x]    | **ON** | Add content to CONFIGURE_ENV list
| OPT2_CONFIGURE_WITH[X]   | OFF    | Add "--without-{content}" to CONFIGURE_ARGS list
| " "                      | **ON** | Add "--with-{content}" to CONFIGURE_ARGS list
| OPT1_CPPFLAGS[x]         | **ON** | Add content to CPPFLAGS list
| OPT1_DF_INDEX[x]         | **ON** | Add content to DF_INDEX list
| OPT1_EXTRA_PATCHES[x]    | **ON** | Add content to EXTRA_PATCHES list
| OPT1_EXTRACT_ONLY[x]     | **ON** | Add content to EXTRA_PATCHES list
| OPT1_GH_ACCOUNT[x]       | **ON** | Add content to GH_ACCOUNT list
| OPT1_GH_PROJECT[x]       | **ON** | Add content to GH_PROJECT list
| OPT1_GH_SUBDIR[x]        | **ON** | Add content to GH_SUBDIR list
| OPT1_GH_TAGNAME[x]       | **ON** | Add content to GH_TAGNAME list
| OPT1_GH_TUPLE[x]         | **ON** | Add content to GH_TUPLE list
| OPT1_IMPLIES[x]          | **ON** | Causes content to be set ON also
| OPT1_INFO[x]             | **ON** | Add content to INFO list
| OPT1_INSTALL_TARGET[x]   | **ON** | Add content to INSTALL_TARGET list
| OPT1_KEYWORDS[x]         | **ON** | Add content to KEYWORDS list
| OPT1_LDFLAGS[x]          | **ON** | Add content to LDFLAGS list
| OPT1_MAKE_ARGS[x]        | **ON** | Add content to MAKE_ARGS list
| OPT1_MAKE_ENV[x]         | **ON** | Add content to MAKE_ENV list
| OPT1_PATCHFILES[x]       | **ON** | Add content to PATCHFILES list
| OPT1_PLIST_SUB[x]        | **ON** | Add content to PLIST_SUB list
| OPT1_PREVENTS            | **ON** | Causes content to set content OFF
| OPT0_QMAKE[X]            | OFF    | Add content to QMAKE_ARGS
| OPT1_QMAKE[X]            | **ON** | Add content to QMAKE_ARGS
| OPT1_SUB_FILES[x]        | **ON** | Add content to SUB_FILES list
| OPT1_SUB_LIST[x]         | **ON** | Add content to SUB_LIST list
| OPT1_TEST_TARGET[x]      | **ON** | Add content to TEST_TARGET list
| OPT1_USES[x]             | **ON** | Add content to USES list
| OPT0_VARS[x]_= FOO=bar_  | OFF    | Set or append FOO with "bar" 
| OPT1_VARS[x]_= FOO=bar_  | **ON** | Set or append FOO with "bar"


