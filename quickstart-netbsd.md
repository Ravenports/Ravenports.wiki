# Quickstart guide for NetBSD testing

Ravenports requires bootstrapping on each supported platform.  For NetBSD, the only platform currently supported is AMD64 (aka x86_64).

## Quickstep 1.  Obtain bootstrap ravensw(8) for NetBSD

A bootstrap version of ravensw(8) has been built for NetBSD 9.2 and later. It has been prepackaged along with an initial configuration file to allow for quick installation. To obtain the tarball:
```
fetch http://www.ravenports.com/repository/ravensw-netbsd64-bootstrap.tar.gz
```
Note: ravensw(8) is functionally very similar to FreeBSD's pkg(8). The former has been modified with different configuration names and different defaults to avoid clashing with the standard pkg and programs with similar names (e.g. on OpenSolaris). Also, ravensw(8) compresses with Zstandard which the stock pkg(8) did not support at the time of the fork.

## Quickstep 2: Extract contents

To extract the contents to /raven:
```
tar -C / -xzf ravensw-netbsd64-bootstrap.tar.gz
```

## Quickstep 3. Fetch repository information
```
/raven/sbin/ravensw upgrade
```

## Quickstep 4. Install Ravenports metaport
```
 /raven/sbin/ravensw install -y ravenports-single-netbsd_amd64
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

## Quickstep 8.  Update search paths and rc.conf directories

Set ~/.profile, ~/.cshrc, etc files to add "/raven/sbin" and "/raven/bin" to the PATH environment variable.  You may also wish to remove "/usr/local/*" paths at the same time if FreeBSD ports will no longer be used.

add the following to /etc/rc.conf file (directories must be separated by a space):
```
rc_directories="/raven/etc/rc.d /etc/rc.d"
```

# Additional references:

1. [Current list of available ports](http://www.ravenports.com/catalog/)
2. [standard command descriptions](standard-commands)