# Specification

The specification provides the technical details about the port and resultant packages.  It also describes the effect any defined options has on the build.  The specification is used to dynamically generate a BSD-style Makefile at build time as a function of global and local option settings.

## Components of the Specification

Some components are mandatory, while others provide default values.  Some components must be null or single values while others may be lists.  The definition order and formatting is enforced by the ravenadm tool.

### Comments and blank lines

All lines starting with "#" followed by a space are ignored, as well as all blank lines.
An error will be raised if:
* The first character is "#" but is followed by anything other than a space.
* The comment line exceeds 79 characters.
* There is trailing whitespace on the comment line.
* A tab character is present anywhere in a comment.
* A "blank" line contains spaces or tabs.

As a general rule, trailing whitespace or spaces followed by tabs will always be flags as a fatal style error.

### Custom variable definition

It is possible to use variable substitution in the specification, similar to how Makefiles handle variables.  Since the ravenadm tool scans the specification in a single pass, these variables must be defined before any other components.  Custom variables are single values, not lists.  Once defined, a variable may be used in the definition of subsequent custom variables.

The format is "DEF[{name of variable}]={tab}({tab})<value>", e.g.
```
DEF[STYLE_MOVER]=       helper
DEF[MQVER]=             27.2
DEF[GEN2]=              ${MQVER:R}
```
The variable name is limited to 17 characters.  If the name is less than 10 characters long, two tabs must follow the equals sign so that alignment on the 24th column is maintained.

#### Variable manipulation

Similarly to Make, variables can be manipulated upon expansion although the options for ravenadm are much more limited as compared to Make.

* Convert to upper case, **:UC**
* Convert to lower case, **:LC**
* Simple substring substitution, **:S/old/new/** (or **:S|old|new|**)
* New delimiter, **:DL="string"** (by default, delimiter is "/")
* Head, **:H** (keep all but last delimiter + field)
* Tail, **:T** (keep only last field)
* Remove suffix, **:R** (equivalent to :DL=".":H)
* Keep suffix, **:E** (equivalent to :DL=".":T)

Variables are surrounded with "${" and "}" to expand them, and modifiers are applied sequentially from right to left.

### NAMEBASE

The NAMEBASE is a unique identifier for the base port.  Conventionally it matches the name of the software given by the vendor.  By convention, use lower case preferentially unless mixed case is significant (e.g. perl ports).  Uniqueness is determined by case-insensitivity (in other words "MySQL and "mysql" are identical in this sense).  There are two tabs preceding the definition.
```
NAMEBASE=               joe
```
Requirements: single, mandatory

### VERSION

The VERSION normally matches that which is assigned by the vendor to describe the release.  If the software was released without a version, it may be appropriate to assign a date in the format YYYYMMDD or YYYY-MM-DD.  In any case, the version is used by the pkg(8) tool to check dependency requirements, so it's a core part of the resulting packages identifiers.   There are two tabs preceding the definition.
```
VERSION=                4.2
```
Requirements: single, mandatory

### REVISION

The REVISION is a monotonically increasing value which is reset to 0 with every increase of VERSION.  The REVISION contributes to the resulting packages identifiers, so a change in REVISION will trigger a rebuild of the package.

The REVISION must be increased each time a change is made to the port that changes the generated packages in any way.  That includes changes that only affect packages built with non-default options.

Examples of when REVISION must be bumped:
* Addition of patches to correct security vulnerabilities, bugs, or to add new functionality to the port.
* Changes to the specification that enable or disable compile-time options in the package.
* Changes in the manifest or the install-time behavior of the package. For example, a change to a script which generates initial data for the package, like ssh(1) host keys.
* changes to the port distfile which have significant functional differences. For example, changes to the distfile requiring a correction to distinfo with no corresponding change to VERSION, where a diff -ru of the old and new versions shows non-trivial changes to the code.
* Version bump of a port's shared library dependency (in this case, someone trying to install the old package after installing a newer version of the dependency will fail since it will look for the old libfoo.x instead of libfoo.(x+1)).

Examples of changes which do not require a REVISION bump:
* Non-functional changes to the specification (e.g. the changing or addition of comments)
* Changes to DL_SITES or other functional changes to the port which do not affect the resulting package.
* Trivial patches to the distfile such as correction of typos, which are not important enough that users of the package have to go to the trouble of upgrading.
* Build fixes which cause a package to become compilable where it was previously failing. As long as the changes do not introduce any functional change on any other platforms on which the port did previously build. Since REVISION reflects the content of the package, if the package was not previously buildable then there is no need to increase REVISION to mark a change.

A rule of thumb is to decide whether a change committed to a port is something which some people would benefit from having. Either because of an enhancement, fix, or by virtue that the new package will actually work at all. Then weigh that against that fact that it will cause everyone who regularly updates their ports tree to be compelled to update. If yes, REVISION must be bumped.

```
REVISION=               1
```
Requirements: single, optional (defaults to "0")

| Previous Chapter: [Making a New Port](../wiki/Chapter-2) | [home](Ravenporters_Guide) | Next Chapter: [Descriptions](../wiki/Chapter-4)  |
| ----- |:-----:| -----:|