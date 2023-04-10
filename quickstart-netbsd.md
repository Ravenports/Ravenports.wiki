# Quickstart guide for NetBSD testing

Ravenports requires bootstrapping on each supported platform.  For NetBSD, the only platform currently supported is AMD64 (aka x86_64).

## Quickstep 1.  Obtain bootstrap ravensw(8) for NetBSD

```
> su
> ftp http://www.ravenports.com/repository/ravenports-downloader.sh -o - | /bin/sh
```

This download script installs the latest ravensw(8) and sets the ravensw.conf to match the platform's release.

## Quickstep 2. Fetch repository information
```
/raven/sbin/ravensw upgrade
```

## Quickstep 3. Install Ravenports metaport
```
 /raven/sbin/ravensw install -y ravenports-single-netbsd_amd64
```

## Quickstep 4. Configure Ravenadm
```
/raven/bin/ravenadm configure
```
The default configuration should be okay.  Just hit RETURN key.

## Quickstep 5. Get latest version of ravenports
```
/raven/bin/ravenadm update-ports
```

## Quickstep 6. Try building some port
```
/raven/bin/ravenadm build libxml2
```
```
/raven/bin/ravenadm build less:color
```

That should result in functional Ravenports build system.

## Quickstep 7.  Update search paths and rc.conf directories

Set ~/.profile, ~/.cshrc, etc files to add "/raven/sbin" and "/raven/bin" to the PATH environment variable. You may also wish to remove "/usr/pkg/*" paths at the same time if Pkgsrc will no longer be used.

add the following to /etc/rc.conf file (directories must be separated by a space):
```
rc_directories="/raven/etc/rc.d /etc/rc.d"
```

# Additional references:

1. [Current list of available ports](http://www.ravenports.com/catalog/)
2. [standard command descriptions](standard-commands)