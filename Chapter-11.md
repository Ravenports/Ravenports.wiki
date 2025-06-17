# Special considerations

This section explains special handling and common things to consider when creating a port.

## Setting port-specific users and groups

Ravenports provides the ability to automatically create groups and users during the installation of packages.
This is done by script execution during package extraction, so the script has to be attached to a specific subpackage.

#### GROUPS

This parameter is a list of groups to be created (if necessary) during package installation.  
Typically it only lists one group, but there is no limit. Example:
```
GROUPS=                 postfix maildrop mail
```
The group must exist in the Mk/Templates/GID.ravenports file before it can used in the specification file.
The group name itself must be no longer than 8 characters in length.

#### USERS

This parameter is a list of users to be created (if necessary) during package installation.  
Typically it only lists one user, but there is no limit. Example:
```
USERS=                  dovecot dovenull
```
The user must exist in the Mk/Templates/UID.ravenports file before it can used in the specification file.
The user name itself must be no longer than 8 characters in length.

#### USERGROUP_SPKG

This parameter designates one subpackage that is responsible for creating the users and groups.
Ideally it should be the package containing files owned by those users and groups.  Example:
```
USERGROUP_SPKG=         primary
```

#### New groups and users
The groups are defined within Mk/Templates/GID.ravenports file.  There is one group definition
per line, and the format is "<group>:*:<gid>".  The gid number starts with 60000 but there is a
per-platform offset.  For example, there's a -10,000 offset on Solaris, so each 10,000 is subtracted
from each GID on that platform.  The GID needs to be correspond to UID, so in rare cases it may be
necessary to skip GIDs to make that happen.  The convention is to increment the last defined GID
for new entries.

The users are defined within Mk/Templates/UID.ravenports file.  There is one user definition
per line, and the format is "<user>:*:<uid>::0:0:<full name>:<home directory>:<shell>".
The uid number starts with 60000 and there is a corresponding gid with the same number usually.
The convention is to increment the last defined UID for new entries.

New users and groups need to be approved by Ravenports architects.

## Github retrieval

The distribution for many ports comes from github.  Sometimes these are official releases (with named tags) and other times pulling the repository from a specific commit hash is necessary.  This section describes how to conveniently configure the port to use an unlimited number of distribution files from github.org.

### DOWNLOAD_GROUPS

There must be one download group defined for each distribution file pulled from github.  If the port only has one distfile, the download group must still be called "main" as with any port.

#### SITES

The format for a github site is one of the two following patterns:
```
SITES[<download group]= GITHUB/<account>:<project>:<tag>
```
```
SITES[<download group]= GITHUB/<account>:<project>:<tag>:<extract directory>
```
The first three components of the tuplet are required:

* account: Account name of the GitHub user hosting the project
* project: Name of the project on GitHub
* tag: A named tag (which Github automatically converts to a release) or a commit hash.  If the latter, the hash is typically the first 7 hexidecimal characters of the hash.

An optional fourth component indicates the directory relative to ${WRKSRC} where the distribution file should be extracted.  If it's not defined, the archive will be extracted to ${WRKDIR}/[project]-[tag].  An exception is when a named tag is used that starts with a lowercase 'v'; in that case the 'v' is omitted from the default ${WRKSRC} definition.  Similarly, all plus ('+') characters are replaced with hyphens ('-').

examples:
```
SITES[main]=            GITHUB/bapt:indexinfo:306dbc7
```
```
SITES[main]=            GITHUB/jrmarino:synth:v1.68:new_wrkdir
```
#### DISTFILE 

The distribution file is a function of the github account, project and tagname.  All distfile from github have the following format: 
```
DISTFILE[<#>]=         generated:<download group>
```
for example, a simple port with a single distfile always has this entry:
```
DISTFILE[1]            generated:main
```
This entry will be expanded to the actual filename in the internal makefile.

### Private GITHUB repository support

It is now possible to fetch tarballs from private repositories.
The format is similar to public github repositories, but GITHUB_PRIVATE (or alternately GHPRIV), e.g.
```
SITES[main]=            GITHUB_PRIVATE/mycorp:secret-sauce:0115353c49b977e75d4890af4b241c73cfc361ff
DISTFILE[1]            generated:main
```
Note that private tarballs have different top level folder formats that public ones.
The public tarball will be a folder with the name ${PROJECT}-${GIVEN_HASH} but the private tarball will extract to ${ACCOUNT}-${PROJECT}-${32-CHARACTER-HASH}.  To iterate, even if a 7-character hash is passed through SITES, the hash will be converted to its full 32-character length.  Therefore it is practical to just pass the 32-character hash so the same variable can be used to define the DISTNAME variable.

In order to work, security tokens have to be present for every ACCOUNT/PROJECT combination.  The tokens are generated in the user settings: https://github.com/settings/tokens .  Make sure at least "Full control of private repositories" is checked (which checks 4 subcategories).

The token security file contains 1 line of a 32-character hash, and they (or symlinks) are placed at /raven/etc/ravenadm/tokens  e.g.
```
ls -al /raven/etc/ravenadm/tokens
total 4
drwxr-xr-x  2 root  wheel  512 Jun 14 17:02 .
drwxr-xr-x  3 root  wheel  512 Jun 14 16:57 ..
lrwxr-xr-x  1 root  wheel   44 Jun 14 17:02 mycorp-secret-sauce -> /home/marino/.github-security/token.jrmarino
lrwxr-xr-x  1 root  wheel   44 Jun 14 17:01 mycorp-sessions -> /home/marino/.github-security/token.jrmarino

```

Remember, every $ACCOUNT-$PROJECT combination requires a security token.  It's common that one token will be able to access many repositories so symlinks are practical here.

## Gitlab retrieval

Downloading tarballs from Gitlab.com works very similarly to github.  Rather than prefix the site with "GITHUB/", use "GITLAB/" instead.  As with github, either a commit hash or a tag may be used.

The tags with leading 'v' characters and plus signs will not be transformed by githab.  If the account or project has a weird character in it, it may have to be converted to URL encoding in order to get retrieval to work.

| Previous Chapter: [USES modules](../wiki/Chapter-10) | [home](Ravenporters_Guide) | Next Chapter: [Testing](../wiki/Chapter-12)  |
| ----- |:-----:| -----:|