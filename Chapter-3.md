# Specification

The specification provides the technical details about the port and resultant packages.  It also describes the effect any defined options has on the build.  The specification is used to dynamically generate a BSD-style Makefile at build time as a function of global and local option settings.

## Components of the Specification

Some components are mandatory, while others provide default values.  Some components must be null or single values while others may be lists.  The definition order and formatting is enforced by the ravenadm tool.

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
* New delimiter, **:DL=char** (by default, delimiter is "/")
* Head, **:H** (keep all but last delimiter + field)
* Tail, **:T** (keep only last field)
* Remove suffix, **:R** (equivalent to :DL=.:H)
* Keep suffix, **:E** (equivalent to :DL=.:T)

Variables are surrounded with "${" and "}" to expand them, and modifiers are applied sequentially from right to left.

| Previous Chapter: [Making a New Port](../wiki/Chapter-2) | [home](Ravenporters_Guide) | Next Chapter: [Descriptions](../wiki/Chapter-4)  |
| ----- |:-----:| -----:|