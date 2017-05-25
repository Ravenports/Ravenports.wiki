# Manual ravenadm installation process

This method can be used if pkg-static segfaults.  It has not been confirmed that ravenadm will not also have issues in this case (the wiki will be updated when it is confirmed this method can work)

## first, fetch the already-built packages
```
wget http://muscles.dragonflybsd.org/misc/Ravenports/GNU%3A0%3Aamd64/All/ravensys-toolchain-single-standard-1.0.txz
wget http://muscles.dragonflybsd.org/misc/Ravenports/GNU%3A0%3Aamd64/All/ravensys-root-single-linux-1.0_4.txz
wget http://muscles.dragonflybsd.org/misc/Ravenports/GNU%3A0%3Aamd64/All/ravenadm-single-standard-0.55.txz
wget http://muscles.dragonflybsd.org/misc/Ravenports/GNU%3A0%3Aamd64/All/ncurses-primary-standard-6.0_2.txz   
wget http://muscles.dragonflybsd.org/misc/Ravenports/GNU%3A0%3Aamd64/All/nss-caroot-standard-3.30.2.txz
```
Note that the versions *will* change over time.  Take the newest in the directory.  The non-version part of the filename will be identical.

## secondly, extract
Extract the files into /raven directory however it works (e.g. unxz, then tar -C / -xzf ...)

## continue with Quickstart-Linux guide
Specifically, [Step 5 of Linux Quickstart guide](quickstart-linux#quickstep-5-configure-ravenadm)

You may want to build (and install) pkg-bsd which should then function normally.
