# Quickstart guide for Linux testing

Ravenports requires bootstrapping on each supported platform.  For Linux, the only platform currently supported is x86_64. 

## Quickstep 1.  Obtain bootstrap ravensw(8) for Linux

```
> curl http://www.ravenports.com/repository/ravenports-downloader.sh | sudo /bin/bash
```
This download script installs the latest ravensw(8) and sets the ravensw.conf to match the platform's release.

## Quickstep 2. Fetch repository information
```
sudo /raven/sbin/ravensw upgrade
```

## Quickstep 3. Add /raven to sudo paths

Edit /etc/sudoers secure_path to add /raven directories, e.g.
```
Defaults   secure_path = /sbin:/bin:/usr/sbin:/usr/bin:/raven/sbin:/raven/bin
```

## Quickstep 4. Install Ravenports metaport
```
sudo /raven/sbin/ravensw install -y ravenports-single-linux
```

## Quickstep 5. Configure Ravenadm
```
sudo /raven/bin/ravenadm configure
```
The default configuration should be okay.  Just hit RETURN key.

## Quickstep 6. Get latest version of ravenports
```
sudo /raven/bin/ravenadm update-ports
```

## Quickstep 7. Try building some port
```
sudo /raven/bin/ravenadm build libxml2
```
```
sudo /raven/bin/ravenadm build less:color
```

That should result in functional Ravenports build system.

# Additional references:

1. [Current list of available ports](http://www.ravenports.com/catalog/)
2. [standard command descriptions](standard-commands)
3. https://wiki.freebsd.org/PkgPrimer
4. https://www.freebsd.org/doc/handbook/pkgng-intro.html

