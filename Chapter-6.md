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
* "plist." + [subpackage name] + "." + [variant]

Normally manifests for a subpackage are either 2 components, or 3 components.  However, if both types apply to a subpackage, the 3-component version takes priority.

## Defining manifests through variables

Some ports see their manifests change depending on what options they are configured with.  Accordingly, each defined option will cause two definitions in the PLIST_SUB variable.  For each, an option called **OPTIMIZE** will cause **OPTIMIZE-OFF** and **OPTIMIZE-ON** name-value pairs to be defined in PLIST_SUB.   If the option is set on, the associated "-ON" variable will be set to an empty string and the "-OFF" variable will be set to "@comment ", and vice-versa.  The PLIST_SUB option variables are meant to be placed at the beginning of the line:
```
%%X11-ON%%bin/foo-gui
``` 
The PLIST_SUB variables are always surrounded by "%%".  To make other substitutions, set PLIST_SUB with a list of VAR=VALUE pairs and instances of %%VAR%% will be substituted with VALUE in an manifest.
```
PLIST_SUB=              OCTANE_VERSION=2.4
```
```
lib/liboctane.so.%%OCTANE_VERSION%%
```

## Cleaning up empty directories

When being de-installed, a port has to remove empty directories it created. Most of these directories are removed automatically by pkg(8), but for directories created outside of ${PREFIX}, or empty directories, some more work needs to be done. This is usually accomplished by adding @dir lines for those directories. Subdirectories must be deleted before deleting parent directories.
```
[...]
@dir /var/games/oneko/saved-games
@dir /var/games/oneko
```

## Creating empty directories

Empty directories created during port installation need special attention. They must be present when the package is created. If they are not created by the port code, create them in the specification:
```
post-stage:
        ${MKDIR} ${STAGEDIR}${PREFIX}/some/directory
```
Add the directory to manifest like any other. For example:
```
@dir some/directory
```

## Configuration files
If the port installs configuration file do not list them in pkg-plist. That will cause pkg delete to remove files that have been carefully edited by the user, and a re-installation will wipe them out.

Instead, install sample files with a filename.sample extension. The @sample macro automates configuration file handling. For each sample file, add a line to the manifest:
```
@sample etc/orbit.conf.sample
```
If there is a very good reason not to install a working configuration file by default, only list the sample filename in the manifest, without the @sample followed by a space part, and add a message pointing out that the user must copy and edit the file before the software will work.

> **Note**  
> The sample configuration files should always have the .sample suffix. If for some historical reason using the standard suffix is not possible, or if the sample files come from some other directory, use this construct:
> ```
> @sample etc/orbit.conf-dist etc/orbit.conf
> ```
> or
> ```
> @sample %%EXAMPLESDIR%%/orbit.conf etc/orbit.conf
> ```
> The format is @sample sample-file actual-config-file.

| Previous Chapter: [Distinfo](../wiki/Chapter-5) | [home](Ravenporters_Guide) | Next Chapter: [Files and Patches](../wiki/Chapter-7)  |
| ----- |:-----:| -----:|