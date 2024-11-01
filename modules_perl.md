Module: perl

### Arguments

none | [ "configure" | "build" | "run" | "buildmod" | "buildmodtiny" ] | 536 | 538 

* none  (just sets BUILDRUN_DEPENDS with default version of perl)
* "configure" (implies build & run)
* "build" (do not use with configure or run)
* "run"   (do not use with configure or build)
* "buildmod" (implies build, do not use with buildmodtiny)
* "buildmodtiny" (implies build, do not use with buildmod)
* 536   (specify perl-536 for build/run)
* 538   (specify perl-538 for build/run)
          
### Description

This module handles the building of perl modules, but not for the perl interpret ports.

Read-only Make variables set by this module
```
PERL_VERSION    Full version of perl5 (e.g. "5.38.2")
PERL_VER        Short version of perl5 (major.minor without patchlevel, e.g. "5.38")

PERL5	        Set to full path of perl5
                definition: ${LOCALBASE}/bin/perl${PERL_VERSION}

PERL	        Set to full path of perl5, but without version number.
                Use this if you need to replace "#!" lines in scripts.
                definition: ${LOCALBASE}/bin/perl

PERL_ARCH       Directory name of architecture dependent libraries
                definition: mach

SITE_PERL_REL   Relative path to directory of installed site-specific perl packages
                definition: lib/perl5/site_perl

SITE_PERL       Absolute path to directory of installed site-specific perl packages
                definition: ${PREFIX}/${SITE_PERL_REL}

SITE_ARCH_REL   Relative path to directory of installed arch-specific perl packages
                definition: ${SITE_PERL_REL}/${PERL_ARCH}/${PERL_VER}

SITE_ARCH       Absolute path to directory of installed arch-specific perl packages
                definition: ${PREFIX}/${SITE_ARCH_REL}

SITE_MAN1_REL   Relative path to site-specific man1 pages
                definition: ${SITE_PERL_REL}/man/man1

SITE_MAN1       Absolute path to site-specific man1 pages
                definition: ${PREFIX}/${SITE_MAN1_REL}

SITE_MAN3_REL   Relative path to site-specific man3 pages
                definition: ${SITE_PERL_REL}/man/man3

SITE_MAN3       Absolute path to site-specific man3 pages
                definition: ${PREFIX}/${SITE_MAN3_REL}
```

### Ravenadm Incorporation

***
[Back to Modules List](../wiki/Chapter-10)