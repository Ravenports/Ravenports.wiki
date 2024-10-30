# Module: cargo

### Arguments

None

### Description

This module creates a BUILD dependency on the Rust programming language, which provides access to the Cargo package manager.

#### Variables set via specification

```
CARGO_FEATURES        List of features to build (space separated list)
                      Default: (blank string)

CARGO_VENDOR_DIR      Name of the local directory for vendor crates
                      Default: ${WRKSRC}/cargo-crates

CARGO_CARGOTOML       Path for cargo TOML file
                      Default: ${WRKSRC}/Cargo.toml

CARGO_CARGOLOCK       Path for cargo LOCK file
                      Default: ${WRKSRC}/Cargo.lock

CARGO_CARGO_BIN       Location of cargo binary
                      Default: ${LOCALBASE}/bin/cargo

CARGO_TARGET_DIR      Location of the cargo output directory
                      ${WRKDIR}/target

CARGO_BUILD_TARGET    Either "release" or "debug"
                      Default WITH_DEBUG=yes: "debug"
                      Default WITH_DEBUG unset: "release"

CARGO_SKIP_CONFIGURE  Boolean that skips configuration when cargo module present
                      Default: False  
                      Allowed value: "yes"

CARGO_SKIP_BUILD      Boolean that skips build phase when cargo module present
                      Default: False  
                      Allowed value: "yes"

CARGO_SKIP_INSTALL    Boolean that skips install phase when cargo module present
                      Default: False  
                      Allowed value: "yes"
```


### Ravenadm Incorporation

x


***
[Back to Modules List](../wiki/Chapter-10)