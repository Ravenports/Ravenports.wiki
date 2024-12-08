Module: rootca

### Arguments

subpackage (exactly 1)

### Description
```
This module sets up a post-install Lua script.
The purpose of the script is to check if the NSS root certificate is
installed in the raven tree.  If it is, nothing is done.

However, if the certificate is absent, the script will print a
message recommending that the user install the nss~caroot~std package
which contains the certificate.

This supports removing nss~caroot~std as a dependency for everything
which allows for frequent updates without requiring rebuilds on
heavy ports such as rust.
```

### Ravenadm Incorporation
none

***
[Back to Modules List](../wiki/Chapter-10)