# Quickstart guide for Linux testing

Ravenports is not ready for prime-time just yet, but it's getting close.  It has matured to the point that Linux users can install and user it for evaluation and test purposes.  Ravenports requires bootstrapping on each supported platform.  Currently it has been bootstrapped for DragonFly and Linux.

## Quickstep 1.  Obtain bootstrap pkg(8) for Linux

A static version of pkg(8) has been built for glibc 2.6.32-based Linuxen.  It has been prepackaged along with an initial configuration file to allow for quick installation.  To obtain the tarball:
```
wget http://muscles.dragonflybsd.org/misc/Ravenports/raven-linux-bootstrap.tar.gz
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
Note: We've seen pkg segfault on a couple of systems.  If that happens, try [installing ravenadm manually](Linux-Manual-Bootstrap)

## Quickstep 4. Install Ravenports metaport
```
sudo /raven/sbin/pkg-static install -y ravenports-single-linux
sudo /raven/sbin/pkg-static install -y nss-caroot-standard
```
The nss package is requires to ensure the fetch program can verify the SSL certificate of HTTPS sites like github.  It should have been part of ravenports-single-linux and will be in the future.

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

1. [Current list of available ports](https://raw.githubusercontent.com/jrmarino/Ravenports/master/Mk/Misc/conspiracy_variants)
2. [standard command descriptions](standard-commands)
3. https://wiki.freebsd.org/PkgPrimer
4. https://www.freebsd.org/doc/handbook/pkgng-intro.html

# Known issues

   1. swap indicator always says "n/a" even with installed swap.
      The issue is surely simple and it's known
   2. The ABI is "GNU:0:amd64".  Pkg(8) has to be fixed.  It should be GNU:2.6.32:amd64.
      Again, the solution is relatively simple; it just has to be done.
