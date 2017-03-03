The setting of every option can modify specification variables.  This is a complete list of knobs (aka Helpers) that perform these powerful modifications

| Name of variable  | Result |
| :---   | :---                  |
| OPT0_CMAKE[X] | Add content to CMAKE_ARGS when option X is OFF
| OPT1_CMAKE[X] | Add content to CMAKE_ARGS when option X is ON
| OPT0_CMAKE_BOOL_T[X] | Add "-D{content}:BOOL=false" to CMAKE_ARGS when option X is OFF
| OPT1_CMAKE_BOOL_T[X] | Add "-D{content}:BOOL=true" to CMAKE_ARGS when option X is ON
| OPT0_CMAKE_BOOL_F[X] | Add "-D{content}:BOOL=true" to CMAKE_ARGS when option X is OFF
| OPT1_CMAKE_BOOL_F[X] | Add "-D{content}:BOOL=false" to CMAKE_ARGS when option X is ON
| OPT0_QMAKE[X] | Add content to QMAKE_ARGS when option X is OFF
| OPT1_QMAKE[X] | Add content to QMAKE_ARGS when option X is ON


