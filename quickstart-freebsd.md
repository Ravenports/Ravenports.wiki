# Quickstart guide for FreeBSD testing

Ravenports is nearly ready for prime-time.  FreeBSD-11 users can now install and use it for evaluation and test purposes.  Ravenports requires bootstrapping on each supported platform.  Currently it has been bootstrapped for FreeBSD64, DragonFly x86_64 and Linux x86_64.

## Quickstep 1.  Obtain bootstrap pkg(8) for FreeBSD

A static version of pkg(8) has been built for FreeBSD 11 and later. It has been prepackaged along with an initial configuration file to allow for quick installation. To obtain the tarball:
```
fetch http://muscles.dragonflybsd.org/misc/Ravenports/raven-freebsd64-bootstrap.tar.gz
```
Note: There are two reasons the existing pkg(8) isn't used even though it is physically compatible:

  1. The ravenports repository is wildly distinct from the Standard FreeBSD repositories, so having one pkg(8) handling both can easily lead to stock FreeBSD packages getting removed.
  2. In the near future, the Ravenports pkg(8) will handle Zstd-compressed packages which the stock pkg(8) does not understand.

## Quickstep 2: Extract contents

To extract the contents to /raven:
```
tar -C / -xzf raven-freebsd64-bootstrap.tar.gz
```

## Quickstep 3. Fetch repository information
```
/raven/sbin/pkg-static upgrade
```

## Quickstep 4. Install Ravenports metaport
```
 /raven/sbin/pkg-static install -y ravenports-single-freebsd64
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

# Additional references:

1. [Current list of available ports](http://ravenports.ironwolf.systems/catalog/)
2. [standard command descriptions](standard-commands)