# Port Options

Many applications can be built with optional or differing configurations. Examples include choice of natural (human) language, GUI versus command-line, or type of database to support. Users may need a different configuration than the default, so the ports system provides hooks the port author can use to control which variant will be built.

In general, if the port can be effectively limited to one _standard_ option, it may be worth converting the port into 2 variants.  For example, rather than have a small utility with NLS (Native Language support) optional, consider having two variants, "standard" and "nls".  That approach means one less port that an end-user may be forced to customize.  Using variants is not practical if the port cannot be limited to a few options.

## Background 

The ability of Ravenport to provide _variants_ of ports (essentially eliminating the needs for master/slave and duplicate ports) is built upon the Options frame.  Thus a port receives a total set of options, but only some of those may be reserved for the "standard" variant.  However, non-standard variants by definition have access to ALL options.

If the standard variant has no defined options, there's no ability to configure it to build differently.

## Syntax

This section describes the main options and the option helpers usage.  It largely mirrors the information in [Specifications](../Chapter-3).

### OPTIONS_AVAILABLE

The OPTIONS_AVAILABLE variable is a complete list of options that affects the standard variant and every other variant the port supports.  The options must be defined in upper case and limited to 14 characters in length.  Whenever possible, use standard option definition ([Appendix C. Standard Options](Options)).

```
OPTIONS_AVAILABLE=      IPV6 DEBUG LDAP SHARED SSL GNUTLS
```

### OPTIONS_STANDARD

The OPTIONS_STANDARD list defines the subset of total options. It must be defined. The value has to be either "none" or a perfect subset of the available options. Options excluded from the subset are still evaluated and they are considered "OFF". The user will only be allowed to modify the listed options, and in fact will not see any other options other than what is listed.

```
OPTIONS_STANDARD=       SHARED SSL
```

### VOPTS

Variants are distinguished by options. Thus if there is more than one variant, the OPTIONS_AVAILABLE setting must not be "none". All non-main variants must have VOPTS defined. For every option listed in OPTIONS_AVAILABLE, there must be the same option set in VOPTS to either "ON" or "OFF".

```
VOPTS[experimental]=    IPV6=ON DEBUG=OFF LDAP=OFF SHARED=ON SSL=OFF GNUTLS=ON
VOPTS[static]=          IPV6=ON DEBUG=OFF LDAP=OFF SHARED=OFF SSL=ON GNUTLS=OFF
```

### OPT_ON

This array establishes the default options for the main variant. The user can modify the settings. The indices must conform to the following:

```
all        These options are unconditionally set "ON" by default
freebsd    These options are set "ON" if OPSYS is "FreeBSD".
dragonfly  These options are set "ON" if OPSYS is "DragonFly".
netbsd     These options are set "ON" if OPSYS is "NetBSD"
openbsd    These options are set "ON" if OPSYS is "OpenBSD"
linux      These options are set "ON" if OPSYS is "Linux"
sunos      These options are set "ON" if OPSYS is "SunOS"
macos      These options are set "ON" if OPSYS is "Darwin"
x86_64     These options are set "ON" if ARCH is "amd64" or "x86_64"
i386       These options are set "ON" if ARCH is "i[3456]86"
aarch64    These options are set "ON" if ARCH is "aarch64"
```

None of the options listed in non-"all" lists can be present in "all" list.
For the opsys types, options "on" can also be conditional on release. The format is "/{release}" which means that starting with the indicated release, the option is "ON" be default. The format of release can be with or without decimal points (e.g. SSL/10 and SSL/10.2 are both valid on FreeBSD. SSL/10 would include release 10.0, 10.1, .. 10.n)
A second condition can be added to limit it further by arch. The format is "/${release}/{arch1}|${arch2}". There's no limit to listed arches (other than ravenports support) and the release is set to zero-length string if there's no release condition.
This table will expand as additional operating systems and architectures are supported.
```
OPT_ON[all]=            SHARED
OPT_ON[freebsd]=        SSL/10 SHARED DTRACE//i386|x86_64
OPT_ON[dragonfly]=      SSL/4.6 LDAP
OPT_ON[i386]=           DEBUG
OPT_ON[aarch]=          INTEGRATED_AS
```

### Option helpers

There are more than 40 modifiers available to each option.  Some modify when the option is set OFF, others when the option is set ON, and the rest modify on both settings.  The complete listing is found at [Appendix D. Option Helpers](../wiki/OptionHelpers).  The format for the helpers is 
```
[<option identifier>].<helper>_(ON|OFF|BOTH)= <tab to 41>content
```
Notice that all options are tabbed to start at the 41th column.  If the helper contains more than one item, add the subsequent items on separate lines.  Those must be preceded by 5 tabs to line up with the first item.

#### Description

Every option must have a description.  An example:
```
[PERFSCHEME].DESCRIPTION=               Build temporary tables in RAM for faster performance
```
Limit the description to 50 characters.  There are large number of predefined descriptions for standardized option identifers.  If the option identifier has a standard description defined, it's not required to provide the description.  Ravenadm will alert to missing descriptions.  It's acceptable to define the description even when [standard descriptions](../wiki/Options) are available; they will just override the standard description.

> **TIP:**  
> When describing options, view it from the perspective of the user: “What functionality does it change?” and “Why would I want to enable this?” Do not just repeat the name. For example, describing the NLS option as “include NLS support” does not help the user, who can already see the option name but may not know what it means. Describing it as “Native Language Support via gettext utilities” is much more helpful.

#### Example of "ON" helper

The helpers ending with "ON" only modify associated variable when the OPTION is set ON.
```
[DEBUG].CFLAGS_ON=                      -DDEBUG=1
```
So in the example above, CFLAGS is augmented with "-DDEBUG=1" when the DEBUG option is selected.

#### Example of "OFF" helper

The helpers ending with "OFF" only modify associated variable when the OPTION is set OFF
```
[SSL3].CONFIGURE_ARGS_OFF=              no-ssl3
```
So in the example above, CONFIGURE_ARGS is augmented with "no-ssl3" when the SSL3 option is deselected

### Example of "BOTH" helper

The helpers ending in "BOTH" modify the associated variable in some way regardless of the option setting.
```
[NLS].CONFIGURE_ENABLE_BOTH=            nls
```
So in the example above, CONFIGURE_ARGS is augmented with "--enable-nls" when the NLS option is selected, otherwise CONFIGURE_ARGS is augmented with "--disable-nls".

## Grouping

Unless specified otherwise, every option is considered to be a group-of-one.  That means there's no implied relationship between options, nor any kind of rules about which options can be set while others are set.  There are three ways to group options, though, to define these relationships.

### RADIO groups

By definition, a group is a set of two or more options.  For RADIO groups, exactly one option must be selected.  For example, if there is a RADIO group of 3 options (A, B and C) with the "A" option selected, selecting Option "C" causes option "A" to deselect automatically as a result.  It is not possible to have no options selected in a radio group.

> **NOTE:**  
> Those familiar with the FreeBSD ports system may notice this is a different definition than used there.  In FreeBSD ports, it is possible to have nothing selected.  This was immediately raised as a mistake by early users as it goes against the conventional graphic definition of a radio button, but by then it was deemed too late to change.  Moveover, there is no equivalent of FreeBSD Port's OPTIONS_RADIO; it's not possible to have a "0" or "1" group in Ravenports.  So a FreeBSD RADIO_GROUP with three options (A, B, and C) would be represented as a 4 option RADIO group in Ravenports where "D" is described as an "unset" option in the group.

```
OPTGROUP_RADIO=		DATABASES SCHEME
OPTDESCR[DATABASES]=	Supported Databases
OPTGROUP[DATABASES]=	MYSQL PGSQL SQLITE FIREBIRD
OPTDESCR[SCHEME]=	Performance setting
OPTGROUP[SCHEME]=	LOW MEDIUM HIGH
```
The OPTGROUP_RADIO variable is a list of RADIO group names which are limited to 12 characters in length.
For each member of that group, there must be a OPTDESCR and OPTGROUP definition.
The OPTDESCR is just a title/description of the options grouping for use in a user interface while OPTGROUP is a subset of options already defined in OPTIONS_STANDARD.  By definition, options are only available for standard variants.

> **NOTE:**  
> It is an error to define an option as a member of more than 1 group (of any type).  It is also an error to define the default value of an option in such a way to violate the group's rules.  The ravenadm tool will enforce these restrictions.

### UNLIMITED groups

An unlimited group is essentially just a logical grouping for the purposes of organization of a user interface.  There are no restrictions on the members of the group.  They can be all selected, all deselected, and any combination in between.  Functionally, the options function as if they were not part of a group, but aesthetically they are grouped under a common heading.

```
OPTGROUP_UNLIMITED=	DRIVERS
OPTDESCR[DRIVERS]=	Available graphics drivers
OPTGROUP[DRIVERS]=	RADEON INTEL NVIDIA
```

### RESTRICTED groups

A RESTRICTED group is similar to an UNLIMITED group except for one aspect: For a RESTRICTED group, at least one option must be selected.  It's not possible to have all options deselected, but every other permutation is allowed.

```
OPTGROUP_RESTRICTED=	DATABASES
OPTDESCR[DATABASES]=	Available database drivers
OPTGROUP[DATABASES]=	MYSQL PGSQL SQLITE ODBC
```

| Previous Chapter: [Scripts](../wiki/Chapter-8) | [home](Ravenporters_Guide) | Next Chapter: [USES modules](../wiki/Chapter-10)