# Special considerations

This section explains special handling and common things to consider when creating a port.

## Github retrieval

The distribution for many ports comes from github.  Sometimes these are official releases (with named tags) and other times pulling the repository from a specific commit hash is necessary.  This section describes how to conveniently configure the port to use an unlimited number of distribution files from github.org.

### DOWNLOAD_GROUPS

There must be one download group defined for each distribution file pulled from github.  If the port only has one distfile, the download group must still be called "main" as with any port.

### SITES

The format for a github site is one of the two following patterns:
```
SITES[<download group]= GITHUB/<account>:<project>:<tag>
```
```
SITES[<download group]= GITHUB/<account>:<project>:<tag>:<extract directory>
```
Note that GH can be used as an abbreviation of GITHUB.  The first three components of the tuplet are required:

* account: Account name of the GitHub user hosting the project
* project: Name of the project on GitHub
* tag: A named tag (which Github automatically converts to a release) or a commit hash.  If the latter, the hash is typically the first 7 hexidecimal characters of the hash.

An optional fourth component indicates the directory relative to ${WRKDIR} where the distribution file should be extracted.  If it's not defined, ${WRKSRC} will be set to [project]-[tag] and the file will be extracted there.  An exception is when a named tag is used that starts with a lowercase 'v'; in that case the 'v' is omitted from the default ${WRKSRC} definition.  Similarly, all plus ('+') characters are replaced with hyphens ('-').

examples:
```
SITES[main]=            GITHUB/bapt:indexinfo:306dbc7
```
```
SITES[main]=            GITHUB/jrmarino:synth:v1.68:new_wrkdir
```

### DISTFILE 

The distribution file is a function of the github account, project and tagname.  All distfile from github have the following format: 
```
DISTFILE[<#>]=         generated:<download group>
```
for example, a simple port with a single distfile always has this entry:
```
DISTFILE[1]            generated:main
```
This entry will be expanded to the actual filename in the internal makefile.


| Previous Chapter: [USES modules](../wiki/Chapter-10) | [home](Ravenporters_Guide) | Next Chapter: [Testing](../wiki/Chapter-12)  |
| ----- |:-----:| -----:|