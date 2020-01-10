The setting of every option can modify specification variables.  This is a complete list of knobs (aka Helpers) that perform these powerful modifications

| Name of variable  | Opt X | Result |
| :---              | :---: | :---   |
| [x].BROKEN_ON             | **ON** | Add content to BROKEN[all]
| [x].BUILDRUN_DEPENDS_OFF  | OFF    | Add content to BUILDRUN_DEPENDS list
| [x].BUILDRUN_DEPENDS_ON   | **ON** | Add content to BUILDRUN_DEPENDS list
| [x].BUILD_DEPENDS_OFF     | OFF    | Add content to BUILD_DEPENDS list
| [x].BUILD_DEPENDS_ON      | **ON** | Add content to BUILD_DEPENDS list
| [x].BUILD_TARGET_OFF      | OFF    | Add content to BUILD_TARGET list
| [x].BUILD_TARGET_ON       | **ON** | Add content to BUILD_TARGET list
| [x].CFLAGS_OFF            | OFF    | Add content to CFLAGS list
| [x].CFLAGS_ON             | **ON** | Add content to CFLAGS list
| [x].CMAKE_ARGS_OFF        | OFF    | Add content to CMAKE_ARGS list
| [x].CMAKE_ARGS_ON         | **ON** | Add content to CMAKE_ARGS list
| [x].CMAKE_BOOL_F_BOTH     | OFF    | Add "-D{content}:BOOL=true" to CMAKE_ARGS
|                           | **ON** | Add "-D{content}:BOOL=false" to CMAKE_ARGS
| [x].CMAKE_BOOL_T_BOTH     | OFF    | Add "-D{content}:BOOL=false" to CMAKE_ARGS
|                           | **ON** | Add "-D{content}:BOOL=true" to CMAKE_ARGS
| [x].CONFIGURE_ARGS_OFF    | OFF    | Add content to CONFIGURE_ARGS list
| [x].CONFIGURE_ARGS_ON     | **ON** | Add content to CONFIGURE_ARGS list
| [x].CONFIGURE_ENABLE_BOTH | OFF    | Add "--disable-{content}" to CONFIGURE_ARGS list
|                           | **ON** | Add "--enable-{content}" to CONFIGURE_ARGS list
| [x].CONFIGURE_ENV_OFF     | OFF    | Add content to CONFIGURE_ENV list
| [x].CONFIGURE_ENV_ON      | **ON** | Add content to CONFIGURE_ENV list
| [x].CONFIGURE_WITH_BOTH   | OFF    | Add "--without-{content}" to CONFIGURE_ARGS list
|                           | **ON** | Add "--with-{content}" to CONFIGURE_ARGS list
| [x].CPPFLAGS_OFF          | OFF    | Add content to CPPFLAGS list
| [x].CPPFLAGS_ON           | **ON** | Add content to CPPFLAGS list
| [x].CXXFLAGS_OFF          | OFF    | Add content to CXXFLAGS list
| [x].CXXFLAGS_ON           | **ON** | Add content to CXXFLAGS list
| [x].DF_INDEX_OFF          | OFF    | Add content to DF_INDEX list
| [x].DF_INDEX_ON           | **ON** | Add content to DF_INDEX list
| [x].EXTRACT_ONLY_OFF      | OFF    | Add content to EXTRA_ONLY list
| [x].EXTRACT_ONLY_ON       | **ON** | Add content to EXTRA_ONLY list
| [x].EXTRA_PATCHES_OFF     | OFF    | Add content to EXTRA_PATCHES list
| [x].EXTRA_PATCHES_ON      | **ON** | Add content to EXTRA_PATCHES list
| [x].GNOME_COMPONENTS_OFF  | OFF    | Add content to GNOME_COMPONENTS list
| [x].GNOME_COMPONENTS_ON   | **ON** | Add content to GNOME_COMPONENTS list
| [x].IMPLIES_ON            | **ON** | Causes content to be set ON also
| [x].INFO_OFF              | OFF    | Add content to INFO list
| [x].INFO_ON               | **ON** | Add content to INFO list
| [x].INSTALL_TARGET_OFF    | OFF    | Add content to INSTALL_TARGET list
| [x].INSTALL_TARGET_ON     | **ON** | Add content to INSTALL_TARGET list
| [x].KEYWORDS_OFF          | OFF    | Add content to KEYWORDS list
| [x].KEYWORDS_ON           | **ON** | Add content to KEYWORDS list
| [x].LDFLAGS_OFF           | OFF    | Add content to LDFLAGS list
| [x].LDFLAGS_ON            | **ON** | Add content to LDFLAGS list
| [x].MAKE_ARGS_OFF         | OFF    | Add content to MAKE_ARGS list
| [x].MAKE_ARGS_ON          | **ON** | Add content to MAKE_ARGS list
| [x].MAKE_ENV_OFF          | OFF    | Add content to MAKE_ENV list
| [x].MAKE_ENV_ON           | **ON** | Add content to MAKE_ENV list
| [x].ONLY_FOR_OPSYS_ON     | **ON** | Add content to ONLY_FOR_OPSYS list
| [x].PATCHFILES_OFF        | OFF    | Add content to PATCHFILES list
| [x].PATCHFILES_ON         | **ON** | Add content to PATCHFILES list
| [x].PLIST_SUB_OFF         | OFF    | Add content to PLIST_SUB list
| [x].PLIST_SUB_ON          | **ON** | Add content to PLIST_SUB list
| [x].PHP_EXTENSIONS_OFF    | OFF    | Add content to PHP_EXTENSIONS list
| [x].PHP_EXTENSION_ON      | **ON** | Add content to PHP_EXTENSIONS list
| [x].PREVENTS_ON           | **ON** | Causes content to set content OFF
| [x].QMAKE_ARGS_OFF        | OFF    | Add content to QMAKE_ARGS
| [x].QMAKE_ARGS_ON         | **ON** | Add content to QMAKE_ARGS
| [x].RUN_DEPENDS_OFF       | OFF    | Add content to RUN_DEPENDS list
| [x].RUN_DEPENDS_ON        | **ON** | Add content to RUN_DEPENDS list
| [x].SUB_FILES_OFF         | OFF    | Add content to SUB_FILES list
| [x].SUB_FILES_ON          | **ON** | Add content to SUB_FILES list
| [x].SUB_LIST_OFF          | OFF    | Add content to SUB_LIST list
| [x].SUB_LIST_ON           | **ON** | Add content to SUB_LIST list
| [x].TEST_TARGET_OFF       | OFF    | Add content to TEST_TARGET list
| [x].TEST_TARGET_ON        | **ON** | Add content to TEST_TARGET list
| [x].USES_OFF              | OFF    | Add content to USES list
| [x].USES_ON               | **ON** | Add content to USES list
| [x].XORG_COMPONENTS_OFF   | OFF    | Add content to XORG_COMPONENTS list
| [x].XORG_COMPONENTS_ON    | **ON** | Add content to XORG_COMPONENTS list
| [x].MAKEFILE_OFF= sometext | OFF    | _sometext_ is added verbatim to end of generated makefile
| [x].MAKEFILE_ON= sometext  | **ON** | _sometext_ is added verbatim to end of generated makefile
