# Quickstart guide for Linux testing

Ravenports requires bootstrapping on each supported platform.  For Linux, the only platform currently supported is x86_64. 

If you bootstraped Ravenports using the older ravenports-downloader.sh script, then remove the /var/db/ravensw directory before proceeding.

## Quickstep 1.  Obtain bootstrap rvn(8) for Linux

```
> curl http://www.ravenports.com/repository/ravenports-downloader.new.sh | sudo /bin/bash
```
This download script installs the latest rvn(8) and sets the rvn.conf to match the platform's release. If you receive an error saying that the repository is unsigned, run:

```
curl -O http://www.ravenports.com/repository/ravenports-downloader.new.sh
```

Then replace `signature_type : fingerprints` with `signature_type : none` and remove `fingerprints   : ${LOCAL_FPRINTDIR}`, then run:

```
sudo /bin/bash ravenports-downloader.new.sh
```

## Quickstep 2. Fetch repository information
```
sudo /raven/sbin/rvn upgrade
```

## Quickstep 3. Add /raven to sudo paths

Edit /etc/sudoers secure_path to add /raven directories, e.g.
```
Defaults   secure_path = /sbin:/bin:/usr/sbin:/usr/bin:/raven/sbin:/raven/bin
```

## Quickstep 4. Install Ravenports metaport
```
sudo /raven/sbin/rvn install -y ravenports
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

