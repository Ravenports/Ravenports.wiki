# Quickstart guide for Solaris/Illumos users

Ravenports requires bootstrapping on each supported platform.  Currently it has been bootstrapped for DragonFly, FreeBSD64 Linux x86_64, and Solaris/Illumos.

## Quickstep 1.  Obtain bootstrap pkg(8) for SunOS

A static version of pkg(8) has been built for Solaris 10u8 and later (including Illumos derivatives). It has been prepackaged along with an initial configuration file to allow for quick installation. To obtain the tarball:
```
fetch http://www.ravenports.com/repository/raven-sunos-bootstrap.tar.gz
```
## Quickstep 2: Extract contents

To extract the contents to /raven:
```
sudo tar -C / -xzf raven-sunos-bootstrap.tar.gz
```

## Quickstep 3. Fetch repository information
```
sudo /raven/sbin/pkg upgrade
```

## Quickstep 4. Install Ravenports metaport
```
sudo /raven/sbin/pkg install -y ravenports-single-sunos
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