Module: smf

### Arguments

subpackage (exactly 1)

### Description

The module handles the support for the Solaris/OmniOS Service Manifest Facility.
It handles the installation of the manifest itself along with any method files
that have been created.  There is a "smf" keyword that supports this.

This module has no effect on non-sunos platforms.

#### Specification sheet variables
```
SMF_NAME           This sets the service name part of the FMRI, and defaults to the
                   lower-case string of NAMEBASE.
SMF_METHODS        This is a list of defined methods to install.
                   They will be located at $WRKDIR, which means they are generated
                   by SUB_FILES regardless if there are substitutions or not.
```

So at a minimum, smf module will place this in the subpackage's file list:
```
@smf lib/svc/manifests/{SMF_NAME}.xml
```

For each defined method, it will also place this in the same file list:
```
lib/svc/methods/{method}
```


### Ravenadm Incorporation
none

***
[Back to Modules List](../wiki/Chapter-10)