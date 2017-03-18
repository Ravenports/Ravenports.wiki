# Manifests

Every subpackage has a manifest which lists all the files installed by that package, with the exception of a true metapackage, which only pulls in other packages.  If the port has multiple variants, the maintainer has the option of keeping a common manifest that works for each variant, or creating a unique manifest.  The manifest is also known as a "package list" or "plist" for short.

The files are listed relative to the installation prefix, e.g.
```
bin/oneko
man/man1/oneko.1.gz
lib/X11/app-defaults/Oneko
lib/X11/oneko/cat1.xpm
lib/X11/oneko/cat2.xpm
lib/X11/oneko/mouse.xpm
```

The manifests are named in the following patterns:
* "plist." followed by the subpackage name
* "plist." + < subpackage name > + "." + < variant >

Normally manifests for a subpackage are either 2 components, or 3 components.  However, if both types apply to a subpackage, the 3-component version takes priority.

| Previous Chapter: [Distinfo](../wiki/Chapter-5) | [home](Ravenporters_Guide) | Next Chapter: [Files and Patches](../wiki/Chapter-7)  |
| ----- |:-----:| -----:|