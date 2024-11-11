Module: python

### Arguments

none, "build", ["wheel", "sutools", "pep517"], [ v12 | v13 ], sqlite

### Description

This module handles dependencies on a python interpreter.

#### Variables which can be set by the port
```
PEP517_CONFIG         Options for the build backend. Must include -C or --config-setting per option.
                      default: <empty>

Note that distutils is not longer provided by python and is systematically
being replaced.  Few ports still use it.

PYSETUP               Name of the setup script used by the distutils package
                      default: setup.py
PYD_CONFIGURE_TARGET  Pass this command to distutils on configure stage.
                      default: config
PYD_BUILD_TARGET      Pass this command to distutils on build stage.
                      default: build
PYD_INSTALL_TARGET    Pass this command to distutils on install stage.
                      default: install
PYD_CONFIGUREARGS     Arguments to config with distutils.
                      default: <empty>
PYD_BUILDARGS         Arguments to build with distutils.
                      default: <empty>
PYD_INSTALLARGS       Arguments to install with distutils.
                      default: refer below
```

#### Read-only Make variables defined by the module
```
PYTHON_CMD            Python's command line file name, including version
                      default: ${LOCALBASE}/bin/python${PYTHON_VER}
PYTHON_REL            The release number of the chosen Python interpreter
                      without dots, e.g. 2706, 3401, ...
PYTHON_SUFFIX         The major-minor release number of the chosen Python
                      interpreter without dots, e.g. 27, 34, ...
PYTHON_MAJOR_VER      The major release version of the chosen Python
                      interpreter, e.g. 2, 3, ...
PYTHON_VER            The major-minor release version of the chosen Python
                      interpreter, e.g. 2.7, 3.4, ...
PYTHON_ABIVER         Additional ABI flags set by the chosen Python
                      interpreter, e.g. md
PYTHON_INCLUDEDIR     Location of the Python include files.
                      default: ${PYTHONBASE}/include/python${PYTHON_VER}
PYTHON_LIBDIR         Base of the python library tree
                      default: ${PYTHONBASE}/lib/python${PYTHON_VER}
PYTHON_SITELIBDIR     Location of the site-packages tree
                      default: ${PYTHON_LIBDIR}/site-packages
PYTHON_PLATFORM       Python's idea of the OS release.
                      This is faked with ${OPSYS} and ${OSREL} until we
                      find out how to delay defining a variable until
                      after a certain target has been built.
```

#### PLIST substitutions
```
PYTHON_INCLUDEDIR   = ${PYTHON_INCLUDEDIR:S;${PREFIX}/;;}
PYTHON_LIBDIR       = ${PYTHON_LIBDIR:S;${PREFIX}/;;}
PYTHON_PLATFORM     = ${OPSYS:tl}${MAJOR:R}
PYTHON_PYOEXTENSION = opt-1.pyc
PYTHON_SITELIBDIR   = ${PYTHON_SITELIBDIR:S;${PREFIX}/;;}
PYTHON_SUFFIX       = ${PYTHON_SUFFIX}
PYTHON_VER          = ${PYTHON_VER}
PYTHON_VERSION      = python${PYTHON_VER}
PYTHON_MAJOR_VER    = ${PYTHON_MAJOR_VER}
PYTHON_ABIVER       = ${PYTHON_ABIVER}
```

### Ravenadm Incorporation
```
BUILD_DEPENDS+=       python3XX:dev:std

if arguments contain "build":
   BUILD_DEPENDS+=    python3XX:primary:std
else:
   BUILDRUN_DEPENDS+= python3XX:primary:std

if arguments contain "sqlite":
   BUILDRUN_DEPENDS+= python3XX:sqlite:std

if arguments contain "pep517":
   BUILD_DEPENDS+=    python-pip:single:vXX
   BUILD_DEPENDS+=    python-setuptools:single:vXX
   BUILD_DEPENDS+=    python-wheel:single:vXX
   BUILD_DEPENDS+=    python-build:single:vXX
   BUILD_DEPENDS+=    python-installer:single:vXX

or if arguments contain "wheel":
   BUILD_DEPENDS+=    python-pip:single:vXX

or if arguments contain "sutools":
   BUILD_DEPENDS+=    python-setuptools:single:vXX

```
***
[Back to Modules List](../wiki/Chapter-10)