# Specification

The specification provides the technical details about the port and resultant packages.  It also describes the effect any defined options has on the build.  The specification is used to dynamically generate a BSD-style Makefile at build time as a function of global and local option settings.

## Formatting notes

Some components are mandatory, while others provide default values.  Some components must be null or single values while others may be lists.  The definition order and formatting is enforced by the ravenadm tool.

Lists can cover multiple lines by proceeding the next item with three hard tabs.  The following are equivalent:
```
VARIANTS=               standard lite super
```
```
VARIANTS=               standard lite
                        super
```
```
VARIANTS=               standard
                        lite
                        super
```

If it is desired to refer to an internal Makefile variable, it's possible to do that by wrapping it with a double-set of curly braces.
```
PATCH_WRKSRC=           {{WRKDIR}}
```
This example would be translated to
```
PATCH_WRKSRC=           ${WRKDIR}
```
in the generated Makefile.

## Structural Components

### Comments and blank lines

All lines starting with "#" followed by a space are ignored, as well as all blank lines.
An error will be raised if:
* The first character is "#" but is followed by anything other than a space.
* The comment line exceeds 79 characters.
* There is trailing whitespace on the comment line.
* A tab character is present anywhere in a comment.
* A "blank" line contains spaces or tabs.

As a general rule, trailing whitespace or spaces followed by tabs will always be flagged as fatal style errors.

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
* Simple substring substitution, **:S/old/new/[g]** (or **:S|old|new|[g]**)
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
Requirements: single, mandatory.  Characters are limited to a-z, A-Z, 0-9, "-", "_", and "." but the "." cannot be in the first position of the string.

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

### EPOCH

From time to time, the RELEASE is changed to something that is numerically less than the previous iteration.  This can happen with a change in release version formatting, an intentional port regression, or a simple mistake by someone maintaining the port.  Example: RELEASE changes from "20000801" to "1.0"  where the former will be incorrectly treated as a newer version since 20000801 is a numerically greater value than 1.

> **Tip**  
> The results of version number comparisons are not always obvious.  pkg version (see pkg-version(8)) can be used to test the comparison of two version number strings. For example:
> ```
> % pkg version -t 0.031 0.29
> >
> ```
> The > output indicates that version 0.031 is considered greater than version 0.29, which may not have been obvious to the porter.

In situations such as this, EPOCH must be increased. If EPOCH is nonzero it is appended to the package name. The EPOCH must never be decreased or reset to zero, because that would cause comparison to a package from an earlier epoch to fail. 

The EPOCH will not be used for the majority of ports, and that sensible use of VERSION can often preempt it becoming necessary if a future release of the software changes the version structure. However, care is needed by porters when a vendor release is made without an official version number — such as a code “snapshot” release. The temptation is to label the release with the release date, which will cause problems as in the example above when a new “official” release is made.

For example, if a snapshot release is made on the date 20000917, and the previous version of the software was version 1.2, do not use 20000917 for VERSION. The correct way is setting to VERSION of 1.2.20000917, or similar, so that the succeeding release, say 1.3, is still a numerically greater value.

```
EPOCH=                  1
```
Requirements: single, optional (defaults to "0")

### KEYWORDS

The keywords are used for search and classification purposes.  They play no role in the actual building of the package, although they will appear in the package manifest as "categories".  The full list is found in [Appendix A. Keywords](Keywords).  Many are identical to categories found in the FreeBSD Ports Collection and pkgsrc.

At least one keyword must be defined, but multiple may be used in order to improve user searches.  There is no priority in order, so alphabetize the list.  Two tabs must precede the definition.
```
KEYWORDS=               editors java
```
Requirements: list, mandatory, requires at least one item

### VARIANTS

One buildsheet can contain instructions to build multiple variations of the port.  A variant is characterized by an immutable set of configured options.  Every port has at least one variant, and the vast majority of them contain a variant named "standard", which is used when the port has no options or has no option sets defined.  It is only necessary to define VARIANTS when there is more than one.  The variant name is limited to 15 characters.
```
VARIANTS=               standard lite
```
Requirements: list, optional, requires at least one item, 15-character limit.

The first variant must be named "standard" unless good design dictates that the standard variant should be set to ignore in order to force the user to explicitly specify another variant.  This could be seen, for example, on operating-system variants (e.g. ravensys-root) or python ports where the variants dictate the python version and "standard" would be ambiguous or change over time.

### SDESC

In additional to the full length package description provided by separate [Descriptions](../wiki/Chapter-4) files, a short description must also be provided for each variant.  For each subpackage, the subpackage identifier is appended to the short description to provide uniqueness to each.  Guidelines and requirements:
* The defined string is limited to 50 characters
* The defined string must be a minimum of 12 characters long
* Does not contain package name or version (redundant)
* Must start with a capital letter
* Must not start with an indefinite article (e.g. A, An)
* Must not end in a period
```
SDESC[standard]=        Joe's Own Editor
SDESC[lite]=            Joe's Own Editor without spellcheck
```
Requirements: String, Mandatory, one per variant, meets enforceable guidelines listed above

### HOMEPAGE

The HOMEPAGE is the URL to the official WWW homepage, or at least the most common one. If the URI is the root of the website or directory, it must be terminated with a slash.  If no web page can be considered as the port's homepage, set the value to "none".  The URL must start with "http://" or "https://".

```
HOMEPAGE=               http://www.icecast.org/ezstream.php
```
```
HOMEPAGE=               https://www.gnu.org/software/make/
```
```
HOMEPAGE=               none
```
Requirements: String, mandatory, must be "none" or valid URL.

### CONTACT

The contact field is used to provide the name and email address of all persons charged with the primary maintenance of the port.  If the port is generated, the CONTACT is defined as "automaton".  If the port has no current maintainers, but is available to be assigned, the CONTACT is defined as "nobody".  Up to three points of contact can be assigned, and all are to be considered equivalent (that is, any of them can alter the port and it's assumed they communique between them).

Requirements:
* **nobody**, **automaton**, and contact definitions are mutually exclusive
* Limited to 3 points of contact
* Format for contact definition is "{first_name}_{last_name}[{valid email address}]"
The full (real) name is required of maintainers.  Maintenance under just an email address is not allowed.
```
CONTACT=                Jimmy_Kimmel[jimmy@kimmel.live]
                        Jay_Leno[jay@aarp.org]
``` 
```
CONTACT=                nobody
```
Requirements: list, mandatory, requires at least one item, see above list for additional requirements

### DOWNLOAD_GROUPS

The majority of ports have a single distribution file or nothing to download at all.  Ports that have no distribution files must define DOWNLOAD_GROUPS as "none" and those with a single file must define it as "main".

Many ports have multiple distribution files.  When all the files can be download from the same site, the definition will still be "main".  If multiple sites are required to retrieve the distribution files, two or more site groups must be defined.  The site group names have a 15-character limit.  An example could be a compiler port that requires a bootstrap compiler to build and that's not distributed with the source, e.g.
```
DOWNLOAD_GROUPS=        main bootstrap
```
Requirements: list, mandatory, requires at least one item ("none" or "main" which are mutually exclusive)

### SITES

External sites must be defined for all DOWNLOAD_GROUPS which are not defined as "none".  These are groups, so each SITES variable must have at least one item, but there are no limits to how many may be defined.  Codes may be used to reflect standard sites or clusters of URLS; see [Appendix B. Sites](Sites). 
```
SITES[main]=            GCC/releases-6.3.0/
SITES[bootstrap]=       http://downloads.dragonlace.net/src/
                        http://mirror.ada.org/compilers/                       
```
Requirements: mandatory if DOWNLOAD_SITES is not defined to "none", one definition per group.

### DISTFILE

The DISTFILE array defines every distribution file that is potentially used.  In other words, any distribution file used on any option on any variant on any platform *must* be listed.  Morever, the suffix ":{group}" is mandatory.  One and only one download group must be defined per distfile.  Unlike other systems (e.g. FreeBSD and pkgsrc), these distfile definitions are not calculated, suffices are not assumed, and so they must be explicitly defined.  Note that downloaded patches are considered distfiles.
```
DISTFILE[1]=            gcc-${VERSION}.tar.bz2:main
DISTFILE[2]=            ada-bootstrap.i386.freebsd.100B.tar.bz2:bootstrap
DISTFILE[3]=            ada-bootstrap.x86_64.dragonfly.41.tar.bz2:bootstrap
DISTFILE[4]=            ada-bootstrap.x86_64.freebsd.100B.tar.bz2:bootstrap
DISTFILE[5]=            ada-bootstrap.aarch64.freebsd.120.tar.bz2:bootstrap
DISTFILE[6]=            security-fix.patch:cve
```
Requirements: mandatory if DOWNLOAD_SITES is not defined to "none", first entry must have index of "1" and each subsequent must increment previous index by 1.

see [chapter 11](https://github.com/jrmarino/Ravenports/wiki/Chapter-11#github-retrieval) for specially handling for distribution files from Github.  It affects DOWNLOAD_GROUPS, SITES, and DISTFILES.

### DIST_SUBDIR

IF a port requires many files to be fetched, or needs to fetch a file that might have a name conflict with distribution files from other ports, or has one or more distribution files that are subject to rerolls (the amateur move of repacking but keeping the same name to destroy the digest), then the use of distfiles subdirectory is in order.  When the optional DIST_SUBDIR variable is set, the port's distribution files will be downloaded to ${DISTDIR}/${DIST_SUBDIR} rather than ${DISTDIR}.  It may be useful to use a version or date as part of the subdirectory name.
```
DIST_SUBDIR=            squeak-20140614
```
Requirements: optional, single value

### DF_INDEX

The DF_INDEX is a list of DISTFILE array indices to be fetched.  This is the base value which defaults to "1".  It can be modified by option helpers.
```
DF_INDEX=               1 3
```
Requirements: optional list, integers only (matches DISTFILE indices exactly)

### SPKGS

Every variant can create 1 or more mutually exclusive packages.  These are familiarly known as "subpackages" although it is probably more accurate to call them co-packages tied together with meta-packages.  There are several standard subpackages names:

| subpackage | Purpose |
| :---:      | :---    |
| single     | Variant creates a single package that contains everything 
| primary    | This is the primary subpackage, the one that is never expendable.
| dev        | This subpackage contains headers, pc files, cmake files and similar build-time files.
| man        | This subpackage contains any installed man pages.
| nls        | This subpackage contains native language support files.
| docs       | This subpackage contains the port's documentation excluding the man pages.  It always installs it at ${RAVENBASE}/share/docs/${NAMEBASE}
| info       | This subpackage contains any installed info pages (and pulls in dependencies to support info pages)
| examples   | This subpackage contains examples of the port.  It is always installs them at ${RAVENBASE}/share/examples/${NAMEBASE}
| set        | This indicates a meta-package.  It typically has a run-dependency on the primary, dev, man, docs, and/or examples subpackages.  Set packages are automatically generated by setting the remaining packages as run dependencies.

SPKGS must be defined for every variant.  The "set" subpackage always comes first.  Individual subpackages can be installed, so there is no purpose to define a variant just to change the "set" package composition.   There is a 15-character limit on the name of the subpackage.
```
SPKGS[std]=             set primary dev man docs examples
```
```
SPKGS[set]=             set server client docs
SPKGS[all_engines]=     single
SPKGS[experimental]=    set server client examples
```
requirements: mandatory list, one per variant, use predefined names appropriately.

### OPTIONS_AVAILABLE

> For a detailed explanation of options, see [Port Options](../wiki/Chapter-9) section.

This defines the total set of options known to the port.  All non-main variants have immutable option definitions.  The main variant will use a subset of the total options, and will assign default ON/OFF values to that subset which the user can alter.  The options names are fully capitalized.  Do not worry about option grouping; this is a superset.  If the port has no options, define to "none" (note lowercase).  Whenever possible, use standard option definition ([Appendix C. Standard Options](Options)).

```
OPTIONS_AVAILABLE=      IPV6 DEBUG LDAP SHARED SSL GNUTLS
```
Requirements: mandatory list, all-caps items, define as "none" if no options, 14-character length limit per option name

### OPTIONS_STANDARD

The OPTIONS_STANDARD list defines the subset of total options.  It must be defined.  The value has to be either "none" or a perfect subset of the available options.  Options excluded from the subset are still evaluated and they are considered "OFF".  The user will only be allowed to toggle the listed options, and in fact will not see any other options other than what is listed.
```
OPTIONS_STANDARD=       SHARED SSL
```
Requirements: mandatory list, all-caps items that match OPTIONS_AVAILABLE items, define as "none" if standard variant is to have no options.

### VOPTS

Variants are distinguished by options.  Thus if there is more than one variant, the OPTIONS_AVAILABLE setting must not be "none".  All non-main variants must have VOPTS defined.  For every option listed in OPTIONS_AVAILABLE, there must be the same option set in VOPTS to either "ON" or "OFF".
```
VOPTS[experimental]=    IPV6=ON DEBUG=OFF LDAP=OFF SHARED=ON SSL=OFF GNUTLS=ON
VOPTS[static]=          IPV6=ON DEBUG=OFF LDAP=OFF SHARED=OFF SSL=ON GNUTLS=OFF
```
Requirements: lists, mandatory for each non-main variant.  Must cover every available option.

### OPT_ON

This array establishes the default options for the main variant.  The user can modify the settings.  The indices must conform to the following:

| Index | Purpose |
| :---:      | :---    |
| all | These options are unconditionally set "ON" by default
| freebsd   | These options are set "ON" if OPSYS is "FreeBSD".
| dragonfly | These options are set "ON" if OPSYS is "DragonFly".
| netbsd    | These options are set "ON" if OPSYS is "NetBSD"
| openbsd   | These options are set "ON" if OPSYS is "OpenBSD"
| midnightbsd | These options are set "ON" if OPSYS is "MidnightBSD"
| linux     | These options are set "ON" if OPSYS is "Linux"
| sunos     | These options are set "ON" if OPSYS is "SunOS"
| darwin    | These options are set "ON" if OPSYS is "Darwin"
| x86_64    | These options are set "ON" if ARCH is "amd64" or "x86_64"
| i386      | These options are set "ON" if ARCH is "i[3456]86"
| aarch64   | These options are set "ON" if ARCH is "aarch64"

* None of the options listed in non-"all" lists can be present in "all" list.
* For the opsys types, options "on" can also be conditional on major release.  The format is "/{MAJOR}" which means that starting with the indicated release, the option is "ON" be default.  The format of the major release can include decimal points (e.g. 6.4 is a valid major release for DragonFly).  SSL/10 designated SSL is on, but only for major release 10. 
* A second condition can be added to limit it further by arch.  The format is "/${release}/{arch1}|${arch2}".  There's no limit to listed arches (other than ravenports support) and the release is set to zero-length string if there's no release condition.

This table will expand as additional operating systems and architectures are supported.

```
OPT_ON[all]=            SHARED
OPT_ON[freebsd]=        SSL/13 SHARED DTRACE//i386|x86_64
OPT_ON[dragonfly]=      SSL/6.2 LDAP
OPT_ON[i386]=           DEBUG
OPT_ON[aarch]=          INTEGRATED_AS
```
Requirements: optional

## Relevance-Related Components

### Licensing

For a detailed description of the optional (but desired) licensing information, please review [Appendix E](../wiki/Licensing).

### BROKEN variations

The BROKEN designation is reserved for ports that currently do not compile, install, deinstall, or run correctly. Use it for ports where the problem is believed to be temporary.  It is also used on OS releases where the port builds on at least one other release of the same operating system.

The BROKEN array uses the same exact indices as OPT_ON above.  The "all", "${OPSYS}", and "${STANDARD_ARCH}" are straight-forward: They represent broken in all cases, a specific operating system, or a specific arctitecture.  Each item on the list is an additional reason for the broken (so if a port is marked broken for multiple reasons, all the reasons are displayed).

The OPSYS versions can be further refined to specific releases, release ranges (in the form of greater-than-R and less-than-R), and release-arch combinations.  To define specific release or range of releases, use patterns "REL_${MAJOR}: ", "GTE_${release}: " (greater than or equals), and "LTE_${release}: " (less than or equals).  To isolate a specific release/arch combination, use the "${STANDARD_ARCH}_${MAJOR}: " pattern.  The "release" variable can be in the ${OSREL} format (e.g. 9.3 for FreeBSD) or the ${MAJOR} release format (e.g. 9 for FreeBSD). 

Recommendation: Considering using NOT_FOR_OPSYS instead of BROKEN[${OPSYS}] and
NOT_FOR_ARCH instead of BROKEN[${ARCH_STANDARD}] if the issue is not temporary.
```
BROKEN[all]=            Unfetchable (Skips port unconditionally)
BROKEN[x86_64]=         Assembly hardcoded to 32-bit
BROKEN[dragonfly]=      Requires ZFS support
BROKEN[freebsd]=        REL_9: Does not build on FreeBSD RELEASE 9.x
BROKEN[freebsd]=        GTE_10.2: Dunno, it doesn't build on FreeBSD 10.2 or later.
BROKEN[dragonfly]=      LTE_4.6: It doesn't build on DragonFly 4.6 or earlier
BROKEN[freebsd]=        i386_9: Does not build on FreeBSD/i386 RELEASE 9.x
```
Requirement: optional, use as many unique variations as necessary

### BROKEN_SSL

This directive will add a broken message if the default SSL version matches one of the three accepted values.
```
BROKEN_SSL=             libressl-devel
```
Requirement: optional list, items limited to "openssl30", "libressl", "libressl-devel"

### BROKEN_MYSQL

This directive will add a broken message if the default MySQL variant matches an accepted value.
```
BROKEN_MYSQL=       oracle-8.0 mariadb-10.6
```
Requirement: optional list, items limited to "innovation", "oracle-8.0", "oracle-8.4", "mariadb-10.5",
"mariadb-10.6", "mariadb-10.11", "mariadb-11"

### BROKEN_PGSQL

This directive with add a broken message if the default PGSQL variant matches an accepted value.
```
BROKEN_PGSQL=       13 14    
```
Requirement: optional list, items limited to "13", "14", "15", "16", "17"

### NOT_FOR_OPSYS

When a port is certain not to build on any release of a specific operating system, use this setting to identify these systems.  This results in the automatic setting of IGNORE on them.
```
NOT_FOR_OPSYS=          linux sunos openbsd
```
requirement: optional, use once.  Cannot be used with ONLY_FOR_OPSYS

### ONLY_FOR_OPSYS

When the support for a port is limited to just a few or one operating systems, it's more efficient to designate the platforms that it does build on.  These systems are excluded from the automatic setting of IGNORE.
```
ONLY_FOR_OPSYS=         freebsd dragonfly
```
requirement: optional, use once.  Cannot be used with NOT_FOR_OPSYS

### NOT_FOR_ARCH

When a port is known not to support a specific architecture, list it at NOT_FOR_ARCH.  Given the current small number of architectures supported by Ravenports, there is not yet a counterpart "ONLY_FOR_ARCH".  This could change when more architectures are added.
```
NOT_FOR_ARCH=           aarch64 i386
```
requirement: optional, use once.

### DEPRECATED and EXPIRATION_DATE

If a port remains BROKEN for an extended amount of time, it should be removed with warning.  If it becomes obsolete or unacceptably vulnerable, the same should occur.  The DEPRECATED variable contains a message explaining why the port will be removed and possibly a recommendation for users.  The EXPIRATION_DATE is an ISO 8601 format string noting the earliest date that will occur.

The minimum notice time is measured in weeks, typically between 2 and 8, but it can be 6 months or more if a long deprecation period is deemed prudent.
```
DEPRECATED=             Deprecated by upstream
EXPIRATION_DATE=        2017-03-01
```
Requirement: optional

## Extraction-Related Components

### EXTRACT_ONLY

Some ports with multiple distribution files may require that one or more of those files not be automatically unpacked during the extraction phase.  By default, all active distribution files are unpacked, so setting EXTRACT_ONLY explicitly will control which are unpacked.  This is the base definition which is potentially augmented by option helpers, and it references the distribution indices.  The default is the evaluation of ${DF_INDEX}.
```
EXTRACT_ONLY=           1 2
```
Requirements: optional, defaults to ${DF_INDEX}

### EXTRACT_WITH_UNZIP

The tar tool that comes in the ravenports build environment can handle zip archives fine most of the time.  If necessary, zip archives can be unpacked with a dedicated unzip tool that ravenports also provides.  Set EXTRACT_WITH_ZIP to the distribution file index to use unzip.

```
EXTRACT_WITH_UNZIP=     2
```
Requirements: optional, no default.

### EXTRACT_WITH_7Z

If the ravenports tar tool is insufficient, a pre-build requirement on the 7z port can be established so that a native 7z unarchiver can be used to unpack a specific distribution file.  Set EXTRACT_WITH_7z to the distribution file index to use 7z tool.

```
EXTRACT_WITH_7Z=     1
```
Requirements: optional, no default.

### EXTRACT_WITH_LHA

If the ravenports tar tool is insufficient, a pre-build requirement on the lha port can be established so that a native lha unarchiver can be used to unpack a specific distribution file.  Set EXTRACT_WITH_LHA to the distribution file index to use 7z tool.

```
EXTRACT_WITH_LHA=     3
```
Requirements: optional, no default.


### EXTRACT_DEB_PACKAGE

If the distribution file is a Debian package, it can be extracted using the "ar" tool that is part of the ports compiler toolchain. See EXTRACT_DEB_PACKAGE to the distribution file index.

```
EXTRACT_DEB_PACKAGE=    2
```
Requirements: optional, no default

### EXTRACT_HEAD / EXTRACT_TAIL

These setting provide exact control over the extraction of a specific distribution file.  The concept of operation is "(cd ${WRKDIR} && ${EXTRACT_HEAD[x]} ${path-to-distribution-file} ${EXTRACT_TAIL[x]}".  These values are normally taken care of by ravenports, so it's rare to need to set these.  You should always set both; they are a pair.  The index has to match one of the items of ${DF_INDEX}.
```
EXTRACT_HEAD[2]=        /usr/bin/tar -xJf
EXTRACT_TAIL[2]=        --no-same-owner
```
Requirements: optional

### DISTNAME

The ${WRKSRC} directory appears under the ${WRKDIR} directory.  The ${WRKSRC} directory holds the contents of the unpacked distribution file.  By definition, WRKSRC is defined as ${WRKDIR}/${DISTNAME}.
By default, DISTNAME is ${NAMEBASE}-${VERSION}.

After extraction, the value of $ {WRKSRC} must match where the extract files are actually located.
Related, DISTNAME also influences the single distribution file defaults of GitHub.
The effect of DISTNAME on ${WRKSRC} will be negated if EXTRACT_DIRTY list contains "1".

```
DISTNAME=               QProg
```
Requirements: optional.

### EXTRACT_DIRTY 

The convention for distribution files is to place them in a directory and then archive that directory so that when the tarball is unpacked, all the files will fall neatly back into that directory.  Unfortunately, many tarballs add files directly without the encapsulation of a directly which can cause issues for build system.  By setting EXTRACT_DIRTY for each distribution file with this issue, ravenports will create a directory under WRKDIR called ${NAMEBASE}_<#> where "<#>" represents the DF_INDEX given to EXTRACT_DIRTY.   If the EXTRACT_DIRTY list contains "1", it will set WRKSRC to ${WRKDIR}/${NAMEBASE}_1 and ignore any override of DISTNAME.

```
EXTRACT_DIRTY=          1 3
```
Requirements: required for all distribution files that do not unpack into a single directory.

## Patching-Related Components

### PATCH_WRKSRC

The PATCH_WRKSRC variable reflects the directory that is the basis for applying patches.  There's only one setting that applies to all patches.  The default value is ${WRKSRC}.
```
PATCH_WRKSRC=           {{WRKDIR}}
```
Requirements: optional.

### PATCHFILES

The PATCHFILES variable is another one that holds distfile indices.  As seen the DISTFILES section, downloadable patches are considered distfiles and are defined in DISTFILES.  The PATCHFILES indicates which DISTFILES are patches and must be applied during the patch file.  The variable can be augmented by option helpers.
```
PATCHFILES=             6 7
```
Requirements: optional, must be represented in DISTFILES.

### PATCH_STRIP

The PATCH_STRIP variable affects the arguments to the patch tool for patches that come with the port, including EXTRA_PATCHES.  The default is "-p0" and is typically not necessary to change.
```
PATCH_STRIP=            -p1
```
Requirement: optional

### PATCHFILES_STRIP

The PATCHFILES_STRIP variable affects the arguments to the patch tool for patches that are listed in DISTFILES to be downloaded.  The default is "-p0"
```
PATCHFILES_STRIP=       -p3
```
Requirement: optional

### EXTRA_PATCHES

The EXTRA_PATCHES array holds "extra" patches that are applied after the vendor patches and the automatically applied common + opsys patches.  They are typically set by option helpers or condition checks (otherwise they could be converted to automatic patches which are simpler).  The values of EXTRA_PATCHES must be proceeded by either "patches/" or the lowercase version of a supported operating system (e.g. "freebsd/") in the case of an OS-specific extra patch.  The extra patches must be located in the files subdirectory.
```
EXTRA_PATCHES=          extra-patch-map
                        extra-patch-usb
```
Requirement: optional, list

## Configuration-Related Components

### MUST_CONFIGURE

If the configure phase is to be executed, the MUST_CONFIGURE variable has to be set to either "yes" or "gnu".  The latter affects the defaults and behavior of the phase as it indicates use of the widespread GNU configure tools.
```
MUST_CONFIGURE=         gnu
```
Requirement: mandatory if configure phase is needed.  Limited to "yes" or "gnu" in value.

### CONFIGURE_WRKSRC

This indicates the current working directory when the ${CONFIGURE_SCRIPT} is executed.  The default value is ${WRKSRC}.
```
CONFIGURE_WRKSRC=       {{WRKSRC}}/conf
```
Requirement: optional, single string

### CONFIGURE_SCRIPT

The CONFIGURE_SCRIPT variable defines the name of the configure script relative to the ${CONFIGURE_WRKSRC} directory.  By default, it is set to "configure" or "Makefile.PL", depending on Perl settings.
```
CONFIGURE_SCRIPT=       configure.sh
```
Requirement: optional, single string

### GNU_CONFIGURE_PREFIX

The value of GNU_CONFIGURE_PREFIX is provided to GNU configure scripts as the prefix setting.  It is set to "${PREFIX}" by default.
```
GNU_CONFIGURE_PREFIX=   {{PREFIX}}/lib/erlang/lib
```
Requirement: optional, single string

### CONFIGURE_TARGET

The value of CONFIGURE_TARGET is provided to GNU configure scripts as the target setting.  It is set to "${ARCH}-raven-${OPSYS:tl}${OSREL}" by default.
```
CONFIGURE_TARGET=       amd64-pc-freebsd{{OSREL}}
```
Requirement: optional, single string

### CONFIGURE_ENV

The CONFIGURE_ENV is a list of name-value pairs to set in the environment before calling the ${CONFIGURE_SCRIPT}.  They are additional to a few NV pairs set by the framework.  Default is nothing.
```
CONFIGURE_ENV=          OS_SYS="/usr/include" LINGUAS="*"
```
Requirement: optional list.  May contain spaces if contained within quotes.

### CONFIGURE_ARGS

The CONFIGURE_ARGS variable is a list of switches to pass to the configure script.  For non-GNU scripts, it is empty by default.  For GNU configure scripts, the following switches are potentially set pending support by the target script: --prefix, --localstatedir, --mandir, --disable-silent-rules, --infodir, and --build.
```
CONFIGURE_ARGS=         --disable-nls --with-docdir=no
                        --enable-default-catalog={{PREFIX}}/share/sgml/catalog
```
Requirement: optional list.  May contain spaces if contained within quotes.

### CONFIGURE_OUTSOURCE

If CONFIGURE_OUTSOURCE is defined to "yes", it will run the configure script in an empty directory.  A good example of this are the GCC ports.  This will affect the defaults for the CONFIGURE_WRKSRC, BUILD_WRKSRC, INSTALL_WRKSRC and TEST_WRKSRC variables accordingly.  
```
CONFIGURE_OUTSOURCE     yes
```
Requirements: optional, but must be set to "yes" if defined.

## Building-Related Components

### SKIP_BUILD

If there is nothing to build, the SKIP_BUILD variable has to be set to "yes".  This skips the entire build sequence.
```
SKIP_BUILD=             yes
```
Requirements: optional, but must be set to "yes" if defined.

### BUILD_WRKSRC

This indicates the current working directory when the ${MAKEFILE} is executed on the default build target.  The default value is ${WRKSRC}.
```
BUILD_WRKSRC=           {{WRKSRC}}/bindings/mono
```
Requirement: optional, single string

### MAKEFILE

This is the name of the makefile executed by the default build target.  The default value is "Makefile".
```
MAKEFILE=               makefile.unix
```
Requirement: optional, single single

### MAKE_ENV

The MAKE_ENV is a list of name-value pairs to set in the environment before executed the default build target.  It is empty by default.
```
MAKE_ENV=               XDG_CONFIG_HOME=/dev/null  OFLAGS="{{CFLAGS}}"
```
Requirement: optional list.  May contain spaces if contained within quotes.

### MAKE_ARGS

The MAKE_ARGS is a list of extra arguments to sub-make in build and install stages.  It contains the DESTDIR definition by default.
```
MAKE_ARGS=              PROG=execprog CXX="{{CXX}}" LIB="-pthread"
```
Requirement: optional list.  May contain spaces if contained within quotes.

### BUILD_TARGET

This is the build target for the vendor makefile.  It is set to "all" by default.  There may be multiple targets called.
```
BUILD_TARGET=           all manpages
```
Requirement: optional list.

### DESTDIRNAME

The DESTDIRNAME variable defines the _name of the variable_ definition then temporary staging area for the installation (to iterate: it's not defining the path, but the variable name).  The default is "DESTDIR".
```
DESTDIRNAME=            INSTALL_ROOT
```
Requirement: optional string

### DESTDIR_VIA_ENV

If DESTDIR_VIA_ENV is defined to "yes" then set ${DESTDIRNAME} in MAKE_ENV instead of MAKE_ARGS.  It is used extremely rarely.
```
DESTDIR_VIA_ENV=        yes
```
Requirements: optional, but must be set to "yes" if defined.

### SINGLE_JOB

if SINGLE_JOB is defined to "yes" then make will be prevented from spawning parallel jobs.  Building all targets serially is required when the vendor makefile fails to define target dependencies correctly, thus introducing build races.  By default, the raventool will use all available cpus when building a port.
```
SINGLE_JOB=             yes
```
Requirements: optional, but must be set to "yes" if defined.

### MAKE_JOBS_NUMBER_LIMIT

The number of jobs per builder is set by the ravenadm profile being used.  it's common to disable parallel building (see SINGLE_JOB above)
but if there is desire to limit the jobs somewhere between the profile value and 1, MAKE_JOBS_NUMBER_LIMIT can be used to hard-code the
builder limit.  If it's set higher than the profile limit, the profile limit will be used instead.
```
MAKE_JOBS_NUMBER_LIMIT= 3
```
Requirements: optional, but must be set to positive integer if defined.

## Staging-related components

### PREFIX

The PREFIX is the top-level directory that package files are intended to be installed.
The default value of PREFIX is ${LOCALBASE} which is set to "/raven".  This prefix rarely needs to be changed.
One legitimate reason to change the prefix is to support multiple concurrent versions of a port, e.g. gcc13 and gcc14:
```
PREFIX=                        {{LOCALBASE}}/gcc14
```
So gcc13 would be installed at under /raven/gcc13 and gcc14 files would be under /raven/gcc14.

In theory ${LOCALBASE} could be set to other than "/raven" such as "/opt" or "/usr/local", but this has never been
tested.

### SKIP_INSTALL

If there is nothing to install by the main do-install target, the SKIP_INSTALL variable has to be set to "yes".  This skips the do-install target but all other targets in the stage sequence are still enabled.
```
SKIP_INSTALL=           yes
```
Requirements: optional, but must be set to "yes" if defined.

### INSTALL_TARGET

This is the install target for the vendor makefile.  It is set to "install" by default.  There may be multiple targets called.  A common setting for GNU makefiles is "install-strip" which will be interpreted as "install" if WITH_DEBUG is defined.

```
INSTALL_TARGET=         install-strip
```
requirement: optional list

### INSTALL_WRKSRC

This indicates the current working directory when the ${MAKEFILE} is executed on the install target.  The default value is ${WRKSRC}.
```
INSTALL_WRKSRC=         {{WRKSRC}}/build
```
Requirement: optional, single string

### INSTALL_REQ_TOOLCHAIN

The building is supposed to be complete when the "build" stage is complete.  The next phase is installation.  Ravenadm will remove the path to the compiler when the build stage is over.  For ports that try to use the compiler during installation, the build will fail.  In these cases, set INSTALL_REQ_TOOLCHAIN:
```
INSTALL_REQ_TOOLCHAIN=  yes
```
Requirements: optional, but must be set to "yes" if defined.

This will shift part of staging into the build phase, up to the end of "do-install".  That normally fixes the bad citizens (GNU products are especially bad about this). There are no post-install actions involving the compiler allowed.

### INVALID_RPATH

Set to "yes" when it is expected that the package libraries are not on a known search path.  This can happen when they are packaged in a non-standard location, e.g. the ravensys-toolchain.

```
INVALID_RPATH=          yes
```
Requirements: optional, but must be set to "yes" if defined.

Without this setting, the test mode would trigger a fatal error and stop the build.

### MANDIRS

This is used on ports that install man pages in non-standard locations.  It tells the framework where man pages could be in order to automatically compress them before packaging.
```
MANDIRS=                {{PREFIX}}/${PERLMANPREFIX_REL}/man
```
### SOVERSION

When this keyword is defined, two package list substitutions are automatically defined: SOVERSION and SOMAJOR.  For example, 

```
SOVERSION=              2.1.2
```
... causes these definitions in the makefile framework internally:

```
SOVERSION=   2.1.2
PLIST_SUB+=  SOVERSION=${SOVERSION}    # SOVERSION=2.1.2
PLIST_SUB+=  SOMAJOR=${SOVERSION:R:R}  # SOMAJOR=2
```

This is a very common conventional that was previously duplicated across many buildsheets, so the SOVERSION keyword exists mainly for convenience and secondarily for standardization.  Note that values that contain more than 2 periods are considered invalid (but manual definition is still possible in this case, of course.)  Less than two works because :R:R will never remove the first component.

## Flags and other settings that affect building

### CC

This setting redefines the invocation of the C compiler.  The make program sets the initial value, typically "cc".
This almost never needs to be defined on the specification file.  It is more common to see it manipulated via
an environment variable or the special.mk file.

```
CC=                     gcc
```

### CXX

This setting redefines the invocation of the C++ compiler.  The make program sets the initial value, typically "c++".
This almost never needs to be defined on the specification file.  It is more common to see it manipulated via
an environment variable or the special.mk file.

```
CXX=                     clang++
```

### CPP

This setting redefines the invocation of the C preprocessor.  The make program sets the initial value, typically "cpp".
This almost never needs to be defined on the specification file.  It is more common to see it manipulated via
an environment variable or the special.mk file.

```
CPP=                     {{BSPREFIX}}/bin/{{TGTSYS}}-cpp
```

### CFLAGS

Additional switches to pass to the C compiler
```
CFLAGS=                 -DUNIX -I{{LOCALBASE}}/include/skillet
```
Requirement: optional list.
			
### CXXFLAGS

Additional switches to pass to the C++ compiler
```
CXXFLAGS=               -fsigned-char
                        -fomit-frame-pointer
```
Requirement: optional list.

### CPPFLAGS

Additional switches to pass to C/C++ pre-processor

```
CPPFLAGS=               -I{{.CURDIR}}/../alsa-lib/files
```
Requirement: optional list.

### LDFLAGS

Additional switches to pass to the linker
```
LDFLAGS=                -m -lintl
```
Requirement: optional list.

### OPTIMIZER_LEVEL

This sets the -O flag in CFLAGS.  The default is "2", meaning the basic CFLAGS are "-pipe -O2".
```
OPTMIZER_LEVEL=         1
```
Requirement: optional integer value, range 0 to 3.

### SET_DEBUGGING_ON

This is a boolean setting that causes DEBUG_FLAGS to be set in the generated makefile.  If DEBUG_FLAGS are not specifically defined, "-g" is used.
```
SET_DEBUGGING_ON=       yes
```
Requirements: optional, but must be set to "yes" if defined.

### DEBUG_FLAGS

This is single string representing the overriding of the DEBUG flags, which is "-g" by default.  Unlike the other flag settings, these are not contained in an array and thus all the content must remain within a single line.
```
DEBUG_FLAGS=            -g -DDEBUG
```
Requirements: optional single string

## Info files

If the package needs to install GNU info files, list them in INFO (without the trailing .info), one entry per document. These files are assumed to be installed to ${PREFIX}/${INFO_PATH}/${INFO_SUBDIR}. Change INFO_PATH if the package uses a different location. However, this is not recommended. These entries contain just the path relative to ${PREFIX}/${INFO_PATH}/${INFO_SUBDIR}. Appropriate installation/de-installation code will be automatically added to the manifest before package registration. Each variable must be prefixed by the subpackage target plus a colon. For example, lang/gcc34 installs info files to ${PREFIX}/${INFO_PATH}/${INFO_SUBDIR}/gcc34, and INFO will be something like this:

```
INFO=                  clang:gcc34/cpp clang:gcc34/cppinternals fortran:gcc34/g77
```
Using INFO_SUBDIR, this example could be changed to:
```
INFO_SUBDIR=           gcc34
INFO=                  clang:cpp clang:cppinternals fortran:g77
```

Note that it's a convention to have a subpackage named "info" and to place the pages in that subpackage, so the example below is more modern.
Requirement: If a subdirectory is used, all INFO entries must use the same exact subdirectory.

The default value of INFO_PATH is "share/info".  An example of overriding that:
```
INFO_PATH=             share/emacs/info
INFO=                  info:ada-mode
                       info:auth
                       info:autotype
```


## Conditional variables

This section describes methods to conditionally define specific variables.
The variables that have this feature are:
```
CFLAGS
CPPFLAGS
CXXFLAGS
LDFLAGS
CONFIGURE_ENV
CONFIGURE_ARGS
MAKE_ENV
MAKE_ARGS
CMAKE_ARGS
QMAKE_ARGS
```

Additionally, four generic variables can be defined for general use in the port makefile:

```
VAR1
VAR2
VAR3
VAR4
```

Finally, to include operating system or architecture specific lines to the generated makefile, use the following variable name is many times as necessary:

```
MAKEFILE_LINE
```

### Variables defined as a function of the operating system

The format for defining an OS-specific variable is "VAR_OPSYS[${opsys}]= ${variable name}=${single value}.  The ${opsys} value must match those seen in the [OPT_ON](#opt_on) section.  The ${variable name} is one of those listed above and the ${single value} is a single string.  Spaces are allowed in this string only if they are quoted is quoted. Example:
```
VAR_OPSYS[freebsd]=    CFLAGS=-DHAVE_CAPSICUM
                       CFLAGS=-DJS_C_STRINGS_ARE_UTF8
                       CMAKE_ARGS=-DINSTALL_LAYOUT=FREEBSD
                       QMAKE_ARGS=CONFIG+="create_prl link_prl"
```


### Variables defined as a function of the machine architecture

Similarly, variables can be conditionally defined for specific CPU architectures.  The format is "VAR_ARCH[${architecture}]= ${variable_name}=${single value}.  The ${architecture} value must match those seen in the [OPT_ON](#opt_on) section and the string requirements are the same as above.
```
VAR_ARCH[i386]=        CFLAGS=-msse
```

## Dependencies

Many ports depend on other ports and, consequently, the package products may depend on other packages.  Multiple ports can share a common dependency, rather than bundling that dependency with every port or package that needs it. There are several variables that can be used to ensure that all the required bits will be on the user's machine.

### BUILD_DEPENDS

This variable specifies packages the port requires to be installed in order to build.  The format is simple a list of the full origin of the port, for example:
```
BUILD_DEPENDS=          zlib:primary:std
                        xz:primary:std
```
This line causes these ports to produce packages _before_ the current port builds.  In fact, the result packages are installed during the "dependencies" phase which is the earliest phase of the build cycle.

### BUILDRUN_DEPENDS

This variable specifies packages that the port needs both for building and for executing.  Unlike BUILD_DEPENDS, the packages from all lists ports will be added to the port package's manifest.  Being listed on the manifest causes the **pkg(8)** binary package manager to install the requisite packages first when requested to install the port's package.  Example:
```
BUILDRUN_DEPENDS_ON=         lzo:primary:std
                             lz4:primary:std
```
Note that these will be added to only a single package manifest.  Subpackages with the names of "complete", "docs", or "examples" will be ignored.  The first subpackage listed that doesn't have one of those names will be considered the main package, and its that package's manifest that is affected.

### RUN_DEPENDS

This variable specifies packages that the port requires to properly run, but is not required for building in any way.  It affects the manifest of the main package in the same way that occurs for the BUILDRUN_DEPENDS variable.
```
RUN_DEPENDS=                m4:primary:std
```

### EXRUN

This variable specifies "extra" run dependencies for non-main packages as a list.  It is an array variable that requires subpackage names as indexes.  Without this variable, only one subpackage would feature feature dependencies on its manifest.  If only a subpackage is given, then it is assumed one subpackage depends on another.

```
EXRUN[cdb]=                 tinycdb:primary:std
EXRUN[tools]=               primary
```

A new feature is limit "extra" run dependencies to a specific variant or a specific operating system.
To limit to a non-standard variant, add a trailing "/< variant >".

```
EXRUN[cdb]=                 tinycdb:primary:std/loaded
EXRUN[tools]=               primary/loaded
```

To limit to an operationing system, add a trailing "/< platform >" after the variant filter.  If
there's not limit on the variant, it would be shown with two slashes.

```
EXRUN[cdb]=                 tinycdb:primary:std/loaded/linux
EXRUN[cdb]=                 tinycdb:primary:std//linux
EXRUN[tools]=               primary/loaded/freebsd
EXRUN[tools]=               primary//freebsd
```

### Dependencies from specific providers

Some ports tend to use multiple dependencies coming from the same provider, such as GNOME.

#### GNOME_COMPONENTS
This variable specifies GNOME packages and libraries that are used by the port. Available packages are:
```
atk
atkmm
atkmm16
cairo
cairomm
cairomm10
dconf
gconf
gdkpixbuf
glib
glibmm
glibmm24
gtk2
gtk3
gtk4
gtkmm30
gtkmm40
gtksourceview3
gtksourceview4
gtksourceview5
intltool
introspection
libcroco
libglade
libgsf
libidl
librsvg
libsigcxx2
libsigcxx3
libxml2
libxmlxx5
libxslt
orbit2
pango
pangomm
pangomm14
pygobject
vte
```

#### SDL_COMPONENTS
This variable specifies SDL packages and libraries that are used by the port. Available packages are:
```
sdl
image
mixer
net
sound
ttf
```
Version 1 or 2 of SDL must be specified, by adding the suffixes `1` and `2`, respectively.

#### XORG_COMPONENTS
This variable specifies Xorg packages and libraries that are used by the port. Any package that starts with "xorg-" can be used, excluding said prefix. Packages that end in proto are build-only dependencies, while the others are considered libraries.

### Dependencies defined as a function of the operating system

In rare cases, a port will have additional dependencies for certain operating systems.  An example would be a Linux system requiring the BSD library to build BSD-based software where the BSDs wouldn't need that library. 

#### B_DEPS[opsys]

The B_DEPS array appends BUILD_DEPENDS for the given operating system.
```
B_DEPS[netbsd]=          libmd:dev:std
```
#### BR_DEPS[opsys]

The BR_DEPS array appends BUILDRUN_DEPENDS for the given operating system.
```
BR_DEPS[linux]=         nspr:primary:std
```
#### R_DEPS[opsys]

The R_DEPS array appends RUN_DEPENDS for the given operating system.
```
R_DEPS[freebsd]=        bsdisks:primary:std
```

### Required modules defined as a function of the operating system

In rare cases, a port will have require unique modules for certain operating systems.  An example would be a Solaris system requiring the cclibs modules because dl_iterate_phdr isn't supported by gcc before Solaris 11.

#### C_USES[opsys]

The C_USES array appends USES for the given operating system.
```
C_USES[freebsd]=        gold
```

## Miscellaneous

### Monster ports

There is a class of port that is skipped by default - a monster port that consumes so much memory and disk space
that it would not be desirable to build any other port concurrently.  If KAIJU is set, the build is skipped unless the
profile is set to 1 builder and not to use tmpfs.

In practical terms, the Kaiju ports need their own profile and the ports would be built individually.
At the time of this writing, there is only one such port: Chromium.

```
KAIJU=          yes
```

### Proc filesystem support

By default, the proc filesystem is not mounted on the builders.  However, if the MOUNT_PROCFS boolean variable is set, it will be.

```
MOUNT_PROCFS=           yes
```

This is known to be necessary for ports that build with the Go compiler on NetBSD.

### BLOCK_WATCHDOG

This is a boolean setting that by definition can only be set to "yes".
Typically this setting is used during testing as it disabled the watch dog which protects from a runaway build that never ends.
The length of time to detect a stalled build is variable and affected by the average CPU load and the build phase, but it could range from 15 minutes to 2 hours.  It might be wise to set it on a heavy port to ensure it builds on a loaded slow system.

### FPC_EQUIVALENT

This string should be set when the port has a direct counterpart in the FreeBSD collection.  For example:
```
FPC_EQUIVALENT=              irc/weechat
```
This data is used to detect out of date ports.  This was mostly made by Repology, but there are a few out of date ports it can detect
that is masked by Repology.

### GENERATED

This boolean setting is set by various port generators (python, ruby, CRAN, etc).  This setting is internally used, usually to
automatically build the manifests.  It should never be manually set.

### INFRASTRUCTURE

This boolean setting is reserved for ports that form the Ravenports infrastructure.  Setting this effectively blocks the port from appearing
on Repology reports for Ravenports because they are by definition unique.  This setting is reserved for the Ravenports architects.

### SKIP_CCACHE

The boolean setting blocks the use of CCACHE which is automatically turned on when the [I] setting is configured on ravenadm.
For example:
```
[I] Compiler cache directory   /var/cache/ccache-raven
```
It is extremely rare to find a port that needs CCACHE to be actively disabled, but if one is found, setting SKIP_CCACHE is how
to accomplish that.

## Test phase variables

There is the possibility to create user-defined tests of the ports that would execute after the STAGE phase.
The TEST phase does not run normally.  It has to be forced by defining "SELFTEST" in the environment before executing
"ravenadm test" command.  If the test fails, the port build fails.

### TEST_TARGET

The TEST_TARGET definition is mandatory to activate the user defined test.
This is the makefile target that controls the test, e.g.:
```
TEST_TARGET=            check
```

### TEST_ARGS

The TEST_ARGS parameter is passed thought the command line when make runs the TEST_TARGET.
These arguments are optional and are blank by default.  Example:
```
TEST_ARGS=           TESTOPTS=-j{{MAKE_JOBS_NUMBER}}
```

### TEST_ENV

The TEST_ENV parameter modifies the environment during the TEST phase.
It is a blank string by default, but the user can define it, e.g.:
```
TEST_ENV=            {{MAKE_ENV}}
```


| Previous Chapter: [Making a New Port](../wiki/Chapter-2) | [home](Ravenporters_Guide) | Next Chapter: [Descriptions](../wiki/Chapter-4)  |
| ----- |:-----:| -----:|