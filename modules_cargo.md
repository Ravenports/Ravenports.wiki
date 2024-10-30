# Module: cargo

### Arguments

None

### Description

This module creates a BUILD dependency on the Rust programming language, which provides access to the Cargo package manager.

#### Variables that may be set via specification file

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

CARGO_CONFIG_ARGS     Custom additions to cargo configure arguments
                      Default: (blank string)

CARGO_BUILD_ARGS      Custom additions to cargo build arguments
                      Default: (blank string)
```

#### Variables that may be set via special.mk file
```
CARGO_TEST_ARGS       Custom additions to cargo test arguments
                      Default: (blank string)
```

#### Variables that may be reset via the environment
```
CARGO_HOME            local cache of the registry index
                      Default: ${WRKDIR}/cargo-home

CARGO_BUILD_JOBS      configure number of jobs to run
                      Default: ${MAKE_JOBS_NUMBER}

CARGO_TARGET_DIR      location of where to place all generated artifacts
                      Default: Value of CARGO_TARGET_DIR from specification

RUSTC                 path of rustc binary
                      Default: ${LOCALBASE}/bin/rustc

RUSTDOC               path of rustdoc binary
                      ${LOCALBASE}/bin/rustdoc

RUSTFLAGS             custom flags to pass to all compiler invocations that Cargo performs
                      Default: "${RUSTFLAGS} -C linker=${CC:Q} ${LDFLAGS:S/^/-C link-arg=/}"
```


### Ravenadm Incorporation
```
BUILD_DEPENDS+=    rust:single:std
```


***
[Back to Modules List](../wiki/Chapter-10)