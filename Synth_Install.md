# Instructions to install Synth for FreeBSD AMD64

## Step 1.  Obtain bootstrap ravensw(8) for FreeBSD

A bootstrap version of ravensw(8) has been built for FreeBSD 12 and later. It has been prepackaged along with an initial configuration file to allow for quick installation. To obtain the tarball:
```
fetch http://www.ravenports.com/repository/ravensw-freebsd64-bootstrap.tar.gz
```
Note: ravensw(8) is functionally very similar to FreeBSD's pkg(8). The former has been modified with different configuration names and different defaults to avoid clashing with the standard pkg and programs with similar names (e.g. on OpenSolaris). Also, ravensw(8) compresses with Zstandard which the stock pkg(8) does not support.

Note2: FreeBSD has been moved to release 12.2 packages.  The Release 11.x package are still available.
The bootstrap needs to be rebuilt for FreeBSD 12.  In the meantime, manually change /raven/etc/ravensw.conf file to the following:

```
ABI = "FreeBSD:12:amd64";
ALTABI = "freebsd:12:x86:64";
```

## Step 2: Extract contents

To extract the contents to /raven:
```
tar -C / -xzf ravensw-freebsd64-bootstrap.tar.gz
```

## Step 3. Fetch repository information
```
/raven/sbin/ravensw upgrade
```

## Step 4. Install Synth
```
 /raven/sbin/ravensw install -y synth-single-standard
```

## Step 5.  Update search paths 

Set ~/.profile, ~/.cshrc, etc files to add "/raven/bin" to the PATH environment variable.  


# Final Notes

You should be able to use Synth to build FreeBSD ports as before.
The configuration files will be at /raven/etc/synth directory now.
