# Port Options

Many applications can be built with optional or differing configurations. Examples include choice of natural (human) language, GUI versus command-line, or type of database to support. Users may need a different configuration than the default, so the ports system provides hooks the port author can use to control which variant will be built.

In general, if the port can be effectively limited to one _standard_ option, it may be worth converting the port into 2 variants.  For example, rather than have a small utility with NLS (Native Language support) optional, consider having two variants, "standard" and "nls".  That approach means one less port that an end-user may be forced to customize.  Using variants is not practical if the port cannot be limited to a few options.

## Background 

The ability of Ravenport to provide _variants_ of ports (essentially eliminating the needs for master/slave and duplicate ports) is built upon the Options frame.  Thus a port receives a total set of options, but only some of those may be reserved for the "standard" variant.  However, non-standard variants by definition have access to ALL options.

If the standard variant has no defined options, there's no ability to configure it to build differently.

| Previous Chapter: [Scripts](../wiki/Chapter-8) | [home](Ravenporters_Guide) | Next Chapter: [USES modules](../wiki/Chapter-10)