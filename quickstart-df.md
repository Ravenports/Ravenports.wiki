# Quickstart guide for DragonFly testing

Ravenports requires bootstrapping on each supported platform.  DragonFly only supports the x86_64 platform. 

## Quickstep 1.  Obtain bootstrap ravensw(8) for DragonFly

A bootstrap version of ravensw(8) has been built for DragonFly 5.8 and later. It has been prepackaged along with an initial configuration file to allow for quick installation. To obtain the tarball:

fetch http://www.ravenports.com/repository/ravensw-dragonfly-58-bootstrap.tar.gz

Note: ravensw-dragonfly-56-bootstrap.tar.gz is currently still available for older DF 5.6 installations

Note 2: ravensw(8) is functionally very similar to FreeBSD's and DPort's pkg(8).  The former has been modified with different configuration names and different defaults to avoid clashing with the standard pkg and programs with similar names (e.g. on OpenSolaris).  Also, ravensw(8) compresses with Zstandard which the stock pkg(8) does not support.

## Quickstep 2. Extract contents

To extract the contents to /raven:

tar -xzf ravensw-dragonfly-58-bootstrap.tar.gz -C /

## Quickstep 3. Fetch repository information
```
/raven/sbin/ravensw upgrade
```

## Quickstep 4. Install Ravenports metaport
```
/raven/sbin/ravensw install -y ravenports-single-dragonfly
```

## Quickstep 5. Configure Ravenadm
```
/raven/bin/ravenadm configure
```
The default configuration should be okay.  Just hit RETURN key.

## Quickstep 6. Get latest version of ravenports
```
/raven/bin/ravenadm update-ports
```

## Quickstep 7. Try building some port
```
/raven/bin/ravenadm build libxml2
```
```
/raven/bin/ravenadm build less:color
```

That should result in functional Ravenports build system.

## Quickset 8.  Update search paths and rc.conf directories

Set ~/.profile, ~/.cshrc, etc files to add "/raven/sbin" and "/raven/bin" to the PATH environment variable.  You may also wish to remove "/usr/pkg/*" and even "/usr/local/*" paths at the same time.

add the following to /etc/rc.conf file:
```
local_startup="/raven/etc/rc.d"
```

# Additional references:

1. [Current list of available ports](http://www.ravenports.com/catalog/)
2. [standard command descriptions](standard-commands)