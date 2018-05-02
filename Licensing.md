# Licensing

Compared to other package systems, Ravenports currently has a very limited license framework.  The license data is essentially "information-only"; there's no way to prevent the building of packages of licenses you don't like, for example.  The **pkg info** command will summarize the licenses used and whether they are single, dual or multi-licensed.

License information is considered optional, but very nice to have.

## LICENSE_TERMS

It is preferred that all applicable ports define LICENSE_TERMS.  Due to the original license implementation, many ports only have LICENSE defined.  These ports should gradually be updated to either use LICENSE_TERMS instead, or to keep the LICENSE definitions and add LICENSE_TERMS.

The LICENSE_TERMS defines exactly 1 file path per subpackage.  Typically only one subpackage will contain terms, but you could see a separate terms file for server and client subpackages, for example.

The LICENSE_TERMS field has the format of "${subpackage}:${path}" and is a list.  The ${subpackage} value must match one of the defined subpackage, and the ${path} typically reflects a file within the ${WRKSRC} directory.

```
LICENSE_TERMS=         primary:{{WRKSRC}}/COPYING
```

The LICENSE_TERMS file typically reflects the subpackages' copyright and the rights and restrictions of the end-user.  If the LICENSE_TERMS file indicates the end user is bound to the terms of one or more separately defined licenses, then these licenses would be listed by the LICENSE field.

If a port has LICENSE defined but not LICENSE_TERMS, it will fail under the ravenadm test build.  A warning will be displayed in the log under a normal build.

The following licenses require an accompanying terms:
```
APACHE10    GPLv1(+)    AGPLv3(+)    LGPL20(+)
APACHE11    GPLv2(+)    GMGPL        LGPL21(+)
APACHE20    GPLv3(+)    GMGPL3       LGPL3(+)
            GPLv3RLE
```
For legacy reasons, a missing terms file will be allowed for regular builds, but a fatal error will occur during test mode.

## LICENSE

The LICENSE field has the format of "${name}:${subpackage}" and is a list.  The ${subpackage} value must match one of the defined subpackage, and the ${name} must match of the following abbreviations:


| Abbreviation   | Defined license name | Compatibility |
| :--- | :--- | :---  |
| AFL         | Academic Free License 3.0                   | FSF OSI
| AGPLv3      | GNU Affero General Public License version 3 | FSF GPL OSI
| AGPLv3+     | GNU Affero General Public License version 3 (or later) | FSF GPL OSI
| APACHE10    | Apache License 1.0 | FSF
| APACHE11    | Apache License 1.1 | FSF OSI
| APACHE20    | Apache License 2.0 | FSF OSI
| ART10       | Artistic License version 1.0             | OSI
| ART20       | Artistic License version 2.0             | FSF GPL OSI
| ARTPERL10   | Artistic License (perl) version 1.0      | OSI
| BSD2CLAUSE  | BSD 2-clause "Simplified" License        | FSF OSI COPYFREE
| BSD3CLAUSE  | BSD 3-clause "New" or "Revised" License  | FSF OSI COPYFREE
| BSD4CLAUSE  | BSD 4-clause "Original" or "Old" License | FSF
| CC0_10      | Creative Commons Zero v1.0 Universal     | FSF GPL COPYFREE
| CC_30       | Creative Commons Attribution 3.0         |
| CC_40       | Creative Commons Attribution 4.0         |
| CC_NC_30    | Creative Commons Attribution Non-Commercial 3.0        |
| CC_NC_40    | Creative Commons Attribution Non-Commercial 4.0        |
| CC_NCND_30  | Creative Commons Attribution Non-Commercial No Derivatives 3.0 |
| CC_NCND_40  | Creative Commons Attribution Non-Commercial No Derivatives 3.0 |
| CC_NCSA_30  | Creative Commons Attribution Non-Commercial Share-Alike 3.0 |
| CC_NCSA_40  | Creative Commons Attribution Non-Commercial Share-Alike 4.0 |
| CC_ND_30    | Creative Commons Attribution No Derivatives 3.0 |
| CC_ND_40    | Creative Commons Attribution No Derivatives 4.0 |
| CC_SA_30    | Creative Commons Attribution Share-Alike 3.0 |
| CC_SA_40    | Creative Commons Attribution Share-Alike 4.0 |
| CDDL        | Common Development and Distribution License 1.0  | FSF OSI
| GFDL        | GNU Free Documentation License                   | FSF 
| GMGPL       | GNAT Modified General Public License (based on GPLv2)  | FSF GPL OSI
| GMGPL3      | GNAT Modified General Public License (based on GPLv3)  | FSF GPL OSI
| GPLv1       | GNU General Public License version 1             | FSF GPL OSI
| GPLv1+      | GNU General Public License version 1 (or later)  | FSF GPL OSI
| GPLv2       | GNU General Public License version 2             | FSF GPL OSI
| GPLv2+      | GNU General Public License version 2 (or later)  | FSF GPL OSI
| GPLv3       | GNU General Public License version 3             | FSF GPL OSI
| GPLv3+      | GNU General Public License version 3 (or later)  | FSF GPL OSI
| GPLv3RLE    | GNU GPL version 3 Runtime Library Exception                | FSF GPL OSI
| GPLv3RLE+   | GNU GPL version 3 Runtime Library Exception  (or later)    | FSF GPL OSI
| HPND        | Historical Permission Notice and Disclaimer                | FSF GPL OSI
| ISCL        | Internet Systems Consortium License                        | FSF GPL OSI COPYFREE
| LGPL20      | GNU Library General Public License version 2.0             | FSF GPL OSI
| LGPL20+     | GNU Library General Public License version 2.0 (or later)  | FSF GPL OSI
| LGPL21      | GNU Lesser General Public License version 2.1              | FSF GPL OSI
| LGPL21+     | GNU Lesser General Public License version 2.1 (or later)   | FSF GPL OSI
| LGPL3       | GNU Lesser General Public License version 3                | FSF GPL OSI
| LGPL3+      | GNU Lesser General Public License version 3 (or later)     | FSF GPL OSI
| MIT         | MIT license / X11 license                                  | FSF GPL OSI COPYFREE
| MPL         | Mozilla Public License                                     | FSF OSI
| OpenSSL     | OpenSSL License                                            | FSF
| PostgreSQL  | PostgreSQL Licence                                         | FSF GPL OSI COPYFREE
| PSFL        | Python Software Foundation License                         | FSF GPL OSI
| PUBDOM      | Public Domain                                              | GPL COPYFREE
| RUBY        | Ruby License                                               | FSF
| ZLIB        | zlib License                                               | GPL FSF OSI

If the license is not standard (in other words, not found on this list), define it as **CUSTOM1**, **CUSTOM2**, **CUSTOM3**, or **CUSTOM4**.  When these are used, LICENSE_NAME must be defined.  The ${subpackage} indicates into which package to install the license files.

```
LICENSE=               ISCL:primary GPLv2+:primary
```
Requirement: A license can only appear once.

## LICENSE_NAME

If the LICENSE field contains one or more licenses starting with **CUSTOM**, the LICENSE_NAME must be defined for each of them in the format of ${LICENSE}:"${name string}"

```
LICENSE_NAME=          CUSTOM1:"Info-ZIP license"
```

## LICENSE_FILE

The LICENSE_FILE field is mandatory if LICENSE is defined.  For each license, there must be separate entry in the field list.  The format is ${license}:${path} and ${license} must match LICENSE exactly.  The ${path} is the absolute path to the license file.

```
LICENSE_FILE=          ISCL:{{WRKSRC}}/ISC_License.txt
                       GPLv2+:stock
```

A new allowed value for ${path} is "stock".  If this keyword is present and there is a stock license present at https://github.com/jrmarino/Ravenports/tree/master/Mk/Stock_licenses matching the ${license} (minus any trailing "+" character), then a stock license will be included in the subpackage.  The stock option should only be used if the distribution tarball refers to a license that that it doesn't provide.

## LICENSE_AWK

The LICENSE_AWK field is mandatory if LICENSE_SOURCE is defined.  The two fields work together to extract licenses or license terms from the **top** of source files.  They would be used when there is no standalone file in the distribution tarball for the given licence or terms.  The format is ${license}:"${awk code}" and ${license} must match a defined LICENSE exactly.  The awk code is a regex match that exits when found.

```
LICENSE_AWK=           ISCL:"^$$"
```
The above example will copy the text from the top of the file indicated at LICENSE_SOURCE to the first blank line, and it will create a separate file at the path indicated by LICENSE_FILE.

Alternatively, the form TERMS:"${awk code}" can be used to extract license terms to the LICENSE_TERMS path.
```
LICENSE_AWK=           TERMS:"^pragma"
```
Note that if there are multiple LICENSE_TERMS definitions for multiple subpackages, each subpackage will end up with identical term files at the indicated paths since the "TERMS" prefix is ambiguous in this case.

## LICENSE_SOURCE

The LICENSE_SOURCE field is mandatory if LICENSE_AWK is defined.  The two fields work together to extract licenses or license terms from the **top** of source files.  They would be used when there is no standalone file in the distribution tarball for the given licence or terms.  The format is ${license}:${path} and ${license} must match LICENSE exactly.  The ${path} is the absolute path to the source file that contains the license text at its beginning.

```
LICENSE_SOURCE=        ISCL:{{WRKSRC}}/src/apq-postgresql-client.ads
```
The above example will copy the text from the top of the file indicated at LICENSE_SOURCE to the first match of the regex defined by LICENSE_AWK, and it will create a separate file at the path indicated by LICENSE_FILE.

Alternatively, the form TERMS:"${path}" can be used to extract license terms to the LICENSE_TERMS path.

```
LICENSE_SOURCE=        TERMS:{{WRKSRC}}/sqlite3.h
```
Note that if there are multiple LICENSE_TERMS definitions for multiple subpackages, each subpackage will end up with identical term files at the indicated paths since the "TERMS" prefix is ambiguous in this case.

## LICENSE_SCHEME

Not required unless more than one license is defined. 
If defined and only one license is defined, the value must be "solo".
If multiple licenses are defined, the value must be either "dual" or "multi".
In this case, "dual" means either license and "multi" means conditions of all listed licenses apply. 

```
LICENSE_SCHEME=        dual
```
