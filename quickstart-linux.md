# Quickstart guide for Linux users

Ravenports requires bootstrapping on each supported platform.  For Linux, the only platform currently supported is x86_64. 


## Binary packages. 

 Obtain bootstrap rvn(8) for the platform

```
> user> curl http://www.ravenports.com/repository/ravenports-downloader.sh --silent | sudo /bin/bash
      - or -
> user> wget http://www.ravenports.com/repository/ravenports-downloader.sh --quiet -O - | sudo /bin/bash
```

This download script installs the latest rvn(8) and sets the rvn.conf to match the platform's release.

The script also fetches the latest catalog and imports it.
If the administration is happy with the provided binary packages, rvn is ready to install them

## Convenience: Add /raven to sudo paths

Edit /etc/sudoers secure_path to add /raven directories, e.g.
```
Defaults   secure_path = /sbin:/bin:/usr/sbin:/usr/bin:/raven/sbin:/raven/bin
```

## Update search path for ravenports packages

Create /etc/profile.d/searchraven.sh
```
PATH=$PATH:/raven/sbin:/raven/bin
```

# Build packages from source

### Obtain the Ravenports package set

```
> /raven/sbin/rvn install ravenports
```

### Configure Ravenadm

```
/raven/bin/ravenadm configure
```
The default configuration should be okay.  Just hit RETURN key.


### Get latest version of ravenports
```
/raven/bin/ravenadm update-ports
```

### Try building some port
```
/raven/bin/ravenadm build libxml2
```
```
/raven/bin/ravenadm build diffutils:noprefix
```

# Additional references:

1. [Current list of available ports](http://www.ravenports.com/catalog/)
2. [standard command descriptions](standard-commands)


