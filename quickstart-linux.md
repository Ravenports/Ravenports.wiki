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
/raven/sbin/pkg-static upgrade
```

## Quickstep 4. Install Ravenports metaport
```
/raven/sbin/pkg-static install -y ravenports-single-linux
```