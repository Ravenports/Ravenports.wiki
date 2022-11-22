# Quickstart guide for FreeBSD testing

Ravenports requires bootstrapping on each supported platform.  For FreeBSD, the only platform currently supported is AMD64 (aka x86_64).

## Quickstep 1.  Obtain bootstrap ravensw(8) for FreeBSD

A bootstrap version of ravensw(8) has been built for FreeBSD 11 and later. It has been prepackaged along with an initial configuration file to allow for quick installation. To obtain the tarball:
```
fetch http://www.ravenports.com/repository/ravensw-freebsd64-bootstrap.tar.gz
```
Note: ravensw(8) is functionally very similar to FreeBSD's pkg(8). The former has been modified with different configuration names and different defaults to avoid clashing with the standard pkg and programs with similar names (e.g. on OpenSolaris). Also, ravensw(8) compresses with Zstandard which the stock pkg(8) does not support.

Note2: FreeBSD has been moved to release 12.2 packages.  The Release 11.x package are still available.
The bootstrap needs to be rebuild for FreeBSD 12.  In the meantime, manually change raven/etc/ravensw.conf file to the following:

```
ABI = "FreeBSD:12:amd64";
ALTABI = "freebsd:12:x86:64";
```

## Quickstep 2: Extract contents

To extract the contents to /raven:
```
tar -C / -xzf ravensw-freebsd64-bootstrap.tar.gz
```

## Quickstep 3. Determine latest available repository

Point browser at http://www.ravenports.com/repository/

It might show something like this:
```
../
Darwin:17:i386/                                    15-Dec-2019 23:22                   -
FreeBSD:11:amd64/                                  21-Dec-2020 14:29                   -
FreeBSD:12:amd64/                                  28-Oct-2022 14:57                   -
Linux:2.6.32:amd64/                                12-Nov-2022 06:27                   -
NetBSD:9:amd64/                                    26-Oct-2021 12:01                   -
Solaris:10:amd64/                                  30-Aug-2021 00:09                   -
dragonfly:5.4:x86:64/                              20-Dec-2019 05:32                   -
dragonfly:5.6:x86:64/                              14-Mar-2020 18:10                   -
dragonfly:5.8:x86:64/                              11-Aug-2021 13:03                   -
dragonfly:6.0:x86:64/                              13-Jun-2022 03:02                   -
dragonfly:6.2:x86:64/                              26-Oct-2022 12:23                   -
linux:2.6.32:x86:64/                               12-Nov-2022 06:27                   -
raven-darwin-bootstrap.tar.gz                      15-Dec-2019 23:26             2214958
ravensw-dragonfly-56-bootstrap.tar.gz              21-Dec-2019 22:00             3096771
ravensw-dragonfly-58-bootstrap.tar.gz              15-Mar-2020 22:49             3146619
ravensw-freebsd64-bootstrap.tar.gz                 11-Jul-2020 16:22             3348469
ravensw-linux-bootstrap.tar.gz                     11-Jul-2020 17:36             3294374
ravensw-netbsd64-bootstrap.tar.gz                  19-Oct-2021 22:21             2312244
ravensw-sunos-bootstrap.tar.gz                     18-Jun-2020 18:57             3470613
```

Determine which set of packages is appropriate (normally the latest), and then edit the configuration file.

```
> cat /raven/etc/ravensw.conf
ABI = "FreeBSD:11:amd64"
```
Use your favorite editor, to change it, e.g. to
```
ABI = "FreeBSD:12:amd64"
```

## Quickstep 4. Fetch repository information
```
/raven/sbin/ravensw upgrade
```

## Quickstep 5. Install Ravenports metaport
```
 /raven/sbin/ravensw install -y ravenports-single-freebsd_amd64
```

## Quickstep 6. Configure Ravenadm
```
/raven/bin/ravenadm configure
```
The default configuration should be okay.  Just hit RETURN key.

## Quickstep 7. Get latest version of ravenports
```
/raven/bin/ravenadm update-ports
```

## Quickstep 8. Try building some port
```
/raven/bin/ravenadm build libxml2
```
```
/raven/bin/ravenadm build less:color
```

That should result in functional Ravenports build system.

## Quickstep 9.  Update search paths and rc.conf directories

Set ~/.profile, ~/.cshrc, etc files to add "/raven/sbin" and "/raven/bin" to the PATH environment variable.  You may also wish to remove "/usr/local/*" paths at the same time if FreeBSD ports will no longer be used.

add the following to /etc/rc.conf file:
```
local_startup="/raven/etc/rc.d"
```

# Additional references:

1. [Current list of available ports](http://www.ravenports.com/catalog/)
2. [standard command descriptions](standard-commands)