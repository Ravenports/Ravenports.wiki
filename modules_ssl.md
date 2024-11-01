Module: ssl

### Arguments

* none
* [ "openssl30" | "libressl" | "libressl-devel" ]
* [ "build" | "run" | "buildrun" ]

Passing no arguments implies "libressl" as buildrun dependency.

### Description

This module handles SSL dependencies of the port.
There are currently three supported options of SSL with this module: OpenSSL 3.x, LibreSSL (stable) and LibreSSL (development).
During the build, **SSL_VARIANT** is always defined in the environment.

#### Module variables recognized on the specification sheet
```
OPENSSL_RPATH       "yes" is only allowed value, which passings RFLAGS options to CFLAGS
```

#### Read-only Make variables set by this modules
```
OPENSSLBASE=	${LOCALBASE}/${SSL_VARIANT}
OPENSSLCERT=	${LOCALBASE}/etc/${SSL_VARIANT}
OPENSSLLIB=	${OPENSSLBASE}/lib
OPENSSLINC=	${OPENSSLBASE}/include
OPENSSLPC=	${OPENSSLLIB}/pkgconfig

CPPFLAGS+=	-I${OPENSSLINC}
CFLAGS+=	-I${OPENSSLINC}
```

#### RPath logic
```
OPENSSLRPATH=	${OPENSSLLIB}
.  if defined(OPENSSL_RPATH)
CFLAGS+=	-Wl,-rpath,${OPENSSLRPATH}
.  else
LDFLAGS+=	-L${OPENSSLRPATH}
LDFLAGS+=	-Wl,-rpath,${OPENSSLRPATH}
MAKE_ENV+=	OPENSSLRPATH=${OPENSSLRPATH}
.  endif
```

### Ravenadm Incorporation
```
if arguments contain "buildrun" -or- contain both "run" and "build:
   BUILD_DEPENDS+=    <ssl-variant>:dev:std
   BUILDRUN_DEPENDS+= <ssl-variant>:primary:std
else arguments contain "build":
   BUILD_DEPENDS+=    <ssl-variant>:dev:std
else:
   RUN_DEPENDS+=      <ssl-variant>:primary:std
```


***
[Back to Modules List](../wiki/Chapter-10)