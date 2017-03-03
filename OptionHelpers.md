The setting of every option can modify specification variables.  This is a complete list of knobs (aka Helpers) that perform these powerful modifications

| Name of variable  | Opt X | Result |
| :---              | :---: | :---   |
| OPT1_ALL_TARGET[x]   | **ON** | Add content to ALL_TARGET list
| OPT1_CFLAGS[x]       | **ON** | Add content to CFLAGS list
| OPT0_CMAKE[X]        | OFF    | Add content to CMAKE_ARGS 
| OPT1_CMAKE[X]        | **ON** | Add content to CMAKE_ARGS
| OPT0_CMAKE_BOOL_T[X] | OFF    | Add "-D{content}:BOOL=false" to CMAKE_ARGS
| OPT1_CMAKE_BOOL_T[X] | **ON** | Add "-D{content}:BOOL=true" to CMAKE_ARGS
| OPT0_CMAKE_BOOL_F[X] | OFF    | Add "-D{content}:BOOL=true" to CMAKE_ARGS
| OPT1_CMAKE_BOOL_F[X] | **ON** | Add "-D{content}:BOOL=false" to CMAKE_ARGS
| OPT1_CONFIGURE_ENV[x]       | **ON** | Add content to CONFIGURE_ENV list
| OPT1_CPPFLAGS[x]     | **ON** | Add content to CPPFLAGS list
| OPT1_DF_INDEX[x]     | **ON** | Add content to DF_INDEX list
| OPT1_KEYWORDS[x]     | **ON** | Add content to KEYWORDS list
| OPT0_QMAKE[X] | OFF | Add content to QMAKE_ARGS
| OPT1_QMAKE[X] | **ON** | Add content to QMAKE_ARGS



