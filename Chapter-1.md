# Introduction

Ravenports is cross-platform third-party software and package repository builder.  Unlike previous package projects, Ravenports is not anchored to any platform.  If Ravenports advertises support for an operating system, all initial packages and updates are tested against that system (unless the package specifically marks that system as unsupported, of course). 

Ravenports has been designed from scratch for cross-platform portability and performance.  Concurrency, rapid scanning, and reproducible pristine build environments are inherent to the design.  Ravenports has set placeholders for the following operating systems for support: The four major BSD families (FreeBSD, DragonFly, NetBSD, OpenBSD), Linux, SunOS (Solaris + Illumos-based), and MacOS.  Actual support depends on available infrastructure hardware, volunteers, funding, etc.

We've kept the term "port" to reference the target software, and it's used in the same way as the [FreeBSD Ports Collection](https://www.freebsd.org/ports/) defines the term.  However, Ravenport may divide the port into multiple subpackages, and it may support multiple configuration variations.  Thus a single port may be mapped to many packages.

Many ports, especially those that map to a language repository, such as CPAN or Rubygems, may be generated and thus have no maintainer (aka POC/Point of Contact).  Other ports may have been hand-created, but still have no listed POC.  Many ports will be primarily maintained by a single person or entity, although no one "owns" the port.

The ports will be updated en-masse on a regular interval (e.g. every 2-4 weeks on a specific day) and will feature the latest version.  These are free for use by whomever finds them useful.  Older versions of the ports may be available on a commercial basis for companies with specific requirements beyond the scope of a FOSS project. 

| [home](Ravenporters_Guide) | Next Chapter: [Making a New Port](../wiki/Chapter-2)  |
| ----- | -----:|