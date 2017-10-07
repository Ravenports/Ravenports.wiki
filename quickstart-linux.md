# Quickstart guide for Linux testing

Ravenports requires bootstrapping on each supported platform.  Currently it has been bootstrapped for DragonFly, FreeBSD64 and Linux x86_64.

    Note: The original test repository (xz-compressed) at http://muscles.dragonflybsd.org/misc/Ravenports/
          is no longer updated and will be removed in the future.

## Quickstep 1.  Obtain bootstrap pkg(8) for Linux

A static version of pkg(8) has been built for glibc 2.6.32-based Linuxen.  It has been prepackaged along with an initial configuration file to allow for quick installation.  To obtain the tarball:
```
wget http://ravenports.ironwolf.systems/repository/raven-linux-bootstrap.tar.gz
```

## Quickstep 2: Extract contents

To extract the contents to /raven:
```
sudo tar -C / -xzf raven-linux-bootstrap.tar.gz
```

## Quickstep 3. Fetch repository information
```
sudo /raven/sbin/pkg-static upgrade
```

## Quickstep 4. Install Ravenports metaport
```
sudo /raven/sbin/pkg-static install -y ravenports-single-linux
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

1. [Current list of available ports](http://ravenports.ironwolf.systems/catalog/)
2. [standard command descriptions](standard-commands)
3. https://wiki.freebsd.org/PkgPrimer
4. https://www.freebsd.org/doc/handbook/pkgng-intro.html

