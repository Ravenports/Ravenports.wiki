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
> @sample /share/examples/orbit/orbit.conf etc/orbit.conf
> ```
> The format is @sample sample-file actual-config-file.

## Automated manifest creation for DOCS and EXAMPLES subpackages

Two standard subpackages are known as DOCS (documentation) and EXAMPLES.  If the manifest for these subpackages are missing, the manifest will be generated automatically.  In these cases, the manifest will always pass.  The logic is that manifest checks for non-functional and often rapidly changing packages may be a burden beyond its worth.  If the port maintainer believes it useful to check DOCS and EXAMPLES against a known package list, then they can, of course, define a manifest appropriately.

## Expanding manifest with keywords

All keywords can also take optional arguments in parentheses. The arguments are owner, group, and mode. This argument is used on the file or directory referenced. To change the owner, group, and mode of a configuration file, use:
```
@sample(games,games,640) etc/config.sample
```
The arguments are optional. If only the group and mode need to be changed, use:
```
@sample(,games,660) etc/config.sample
```
### @desktop-file-utils
Will run update-desktop-database -q after installation and deinstallation.

### @fc directory
Add a @dir entry for the directory passed as an argument, and run fc-cache -fs on that directory after installation and deinstallation.

### @fcfontsdir directory
Add a @dir entry for the directory passed as an argument, and run fc-cache -fs, mkfontscale and mkfontdir on that directory after installation and deinstallation. Additionally, on deinstallation, it removes the fonts.scale and fonts.dir cache files if they are empty. This keyword is equivalent to adding both @fc directory and @fontsdir directory.

### @fontsdir directory
Add a @dir entry for the directory passed as an argument, and run mkfontscale and mkfontdir on that directory after installation and deinstallation. Additionally, on deinstallation, it removes the fonts.scale and fonts.dir cache files if they are empty.

### @glib-schemas
Runs glib-compile-schemas on installation and deinstallation.

### @info file
Add the file passed as argument to the manifest, and updates the info document index on installation and deinstallation. Additionally, it removes the index if empty on deinstallation. This should never be used manually, but always through INFO.

### @rmtry file
Will remove the file on deinstallation, and not give an error if the file is not there.

### @sample file [file]
This is used to handle installation of configuration files, through example files bundled with the package. The “actual”, non-sample, file is either the second filename, if present, or the first filename without the .sample extension.

This does three things. First, add the first file passed as argument, the sample file, to the manifest. Then, on installation, if the actual file is not found, copy the sample file to the actual file. And finally, on deinstallation, remove the actual file if it has not been modified. See Section 7.3, “Configuration Files” for more information.

### @shared-mime-info directory
Runs update-mime-database on the directory on installation and deinstallation.

### @shell file
Add the file passed as argument to the manifest.

On installation, add the full path to file to /etc/shells, while making sure it is not added twice. On deinstallation, remove it from /etc/shells.

### @terminfo
Do not use by itself. If the port installs *.terminfo files, add USES=terminfo to its Makefile.

On installation and deinstallation, if tic is present, refresh ${PREFIX}/share/misc/terminfo.db from the *.terminfo files in ${PREFIX}/share/misc.

### Base Keywords
There are a few keywords that are hardcoded, and documented in pkg-create(8). For the sake of completeness, they are also documented here.

#### @ [file]
The empty keyword is a placeholder to use when the file's owner, group, or mode need to be changed. For example, to set the group of the file to games and add the setgid bit, add:
```
@(,games,2755) sbin/daemon
```
#### @preexec command, @postexec command, @preunexec command, @postunexec command
Execute command as part of the package installation or deinstallation process.

##### @preexec command
Execute command as part of the pre-install scripts.

##### @postexec command
Execute command as part of the post-install scripts.

##### @preunexec command
Execute command as part of the pre-deinstall scripts.

##### @postunexec command
Execute command as part of the post-deinstall scripts.

If command contains any of these sequences somewhere in it, they are expanded inline. For these examples, assume that @cwd is set to /usr/local and the last extracted file was bin/emacs.

##### %F
Ravensw expands to the last filename extracted (as specified). In the example case bin/emacs.

##### %D
Ravensw expands to the current directory prefix, as set with @cwd. In the example case /usr/local.

##### %B
Ravensw expands to the basename of the fully qualified filename, that is, the current directory prefix plus the last filespec, minus the trailing filename. In the example case, that would be /usr/local/bin.

##### %f
Ravensw expands to the filename part of the fully qualified name, or the converse of %B. In the example case, emacs.

##### %LOCALBASE%
Ravenadm replaces this pattern with the localbase defined by the profile.  This occurs before ravensw packages the port.

#### @mode mode
Set default permission for all subsequently extracted files to mode. Format is the same as that used by chmod(1). Use without an arg to set back to default permissions (mode of the file while being packed).

> Important:  
> This must be a numeric mode, like 644, 4755, or 600. It cannnot be a relative mode like u+s.

#### @owner user
Set default ownership for all subsequent files to user. Use without an argument to set back to default ownership (root).

#### @group group
Set default group ownership for all subsequent files to group. Use without an arg to set back to default group ownership (wheel).

#### @comment string
This line is ignored when packing.

#### @dir directory
Declare directory name. By default, directories created under PREFIX by a package installation are automatically removed. Use this when an empty directory under PREFIX needs to be created, or when the directory needs to have non default owner, group, or mode. Directories outside of PREFIX need to be registered. For example, /var/db/${PORTNAME} needs to have a @dir entry whereas ${PREFIX}/share/${PORTNAME} does not if it contains files or uses the default owner, group, and mode.


| Previous Chapter: [Distinfo](../wiki/Chapter-5) | [home](Ravenporters_Guide) | Next Chapter: [Files and Patches](../wiki/Chapter-7)  |
| ----- |:-----:| -----:|