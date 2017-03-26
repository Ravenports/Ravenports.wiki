# Special considerations

This section explains special handling and common things to consider when creating a port.

## Github retrieval

The distribution for many ports comes from github.  Sometimes these are official releases (with named tags) and other times pulling the repository from a specific commit hash is necessary.  This section describes how to conveniently configure the port to use an unlimited number of distribution files from github.org.

### DISTFILE 

The distribution file is a function of the github account, project and tagname.  All distfile from github have the following format: "DISTFILE[X]= generated:_dl-group_"

for example, a simple port with a single distfile always has this entry:
```
DISTFILE[1]            generated:main
```
This entry will be expanded to the actual filename in the internal makefile.


| Previous Chapter: [USES modules](../wiki/Chapter-10) | [home](Ravenporters_Guide) | Next Chapter: [Testing](../wiki/Chapter-12)  |
| ----- |:-----:| -----:|