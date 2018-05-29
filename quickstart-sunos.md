# Quickstart guide for Solaris/Illumos users

Ravenports requires bootstrapping on each supported platform.  Currently it has been bootstrapped for DragonFly, FreeBSD64 Linux x86_64, and Solaris/Illumos.

## Quickstep 1.  Obtain bootstrap pkg(8) for SunOS

A static version of pkg(8) has been built for Solaris 10u8 and later (including Illumos derivatives). It has been prepackaged along with an initial configuration file to allow for quick installation. To obtain the tarball:
```
wget http://www.ravenports.com/repository/raven-sunos-bootstrap.tar.gz
```
## Quickstep 2: Extract contents

To extract the contents to /raven, e.g:
```
tar -xzf raven-sunos-bootstrap.tar.gz -C /
```

The following files should be installed now:
```
/raven/etc/pkg.conf
/raven/etc/pkg/repos/01_raven.conf
/raven/sbin/pkg
/raven/sbin/pkg-static
```

## Quickstep 3: Update search paths

As root, edit the profile to alter path
```
vi ~/.profile
```

e.g. change PATH from
```
export PATH=/usr/gnu/bin:/usr/bin:/usr/sbin:/sbin
```
to
```
export PATH=/raven/bin:/raven/sbin:/usr/gnu/bin:/usr/bin:/usr/sbin:/sbin
```
(or perhaps add that line to ~/.bashrc)

Then log out and log back in again.  Check.
```
printenv PATH
```

It's important to set the path now because some installation scripts may assume raven-specific
executables are available during install time.

    ===============================================
                        NOTE
    ===============================================
    Solaris/Illumos may contain the IPS package manager pkg in the search path,
    e.g. /usr/bin/pkg.  This name conflicts with the ravenports manager.  It
    may be a good idea to rename the existing pkg to "pkg-ips".  Likewise,
    one may use "pkg-static" instead of /raven/sbin/pkg to avoid name pollution.
    The examples below continue with the full path for clarity's sake.

## Quickstep 4. Fetch repository information

    ===============================================
                        NOTE
    ===============================================
    Currently pkg's fetch mechanism is broken on SunOS (due to missing funopen
    functionality).  Until this is fixed, the standard method
    ```
    /raven/sbin/pkg upgrade
    ```
    does not work.  

### Testing workaround, downloads entire repository
***


The current workaround is to use rsync and duplicate the
remote repository locally as follows (assumes rsync already installed).  Create
a script similar to this:
```
#!/bin/sh

/opt/csw/bin/rsync \
  -av --delete \
  rsync://muscles.dragonflybsd.org/ravenports/Solaris:10:amd64/ \
  /export/ravenpkgs
```

Execute the script, then modify pkg's configuration similar to this:
```
--- /raven/etc/pkg/repos/01_raven.conf.orig     2018-05-25 20:27:34
+++ /raven/etc/pkg/repos/01_raven.conf
@@ -1,5 +1,5 @@
 Raven: {
-    url      : http://www.ravenports.com/repository/${ABI},
+    url      : file:///export/ravenpkgs,
     priority : 0,
     enabled  : yes
 }
```

## Quickstep 5. Install Ravenports metaport
```
/raven/sbin/pkg install -y ravenports-single-sunos
```

    ===============================================
                        NOTE
    ===============================================
    Unlike BSD and Linux, Solaris cannot execute older system libraries in
    chroot.  Trying to build packages with ravenadm on any platform other
    that Solaris 10u8 will result in bad syscall errors.  However, all the
    packages downloaded from the ravenports repositories will work fine
    with the newer platform's system libraries, including Solaris 11 and
    Illumos variants.  Building packages will require a dedicated sysroot
    for the _exact_ platform being built.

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

# Additional references:

1. [Current list of available ports](http://www.ravenports.com/catalog/)
2. [standard command descriptions](standard-commands)