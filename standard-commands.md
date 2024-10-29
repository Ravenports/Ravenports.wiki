# Descriptions of Standard Commands

Ravenadm is primary used to build packages from source.  This section contains descriptions of commands typical users would need.  It does not list or describe the developer commands.  Note that most commands assume a functional internet connection.

## Configure command
```
ravenadm configure
```
This command launches a fairly complex configuration menu.  Ravenadm behaves according to a given profile, and this menu will modify, create, and delete these profiles.  It will also allow the user to define versions of special software such as Perl, Python, PostgreSQL, MySQL and derivatives, etc, on a per-profile basis.  This command should be the first one executed by a new user.  See the [dedicated configure command](configure-menu) description for details on each configuration item and submenus.

## Update-ports command
```
ravenadm update-ports
```
This command will install or upgrade to the latest version of Ravenports (conspiracy collection).  If the currently installed version of Ravenports is the same as the latest version, that information will be displayed but nothing more will happen.  The download and installation of Ravenports is completely automatic.  This is the second command a new Ravenports user should issue.

## Check-ports command
```
ravenadm check-ports
```
This command will inform the user if a new version of Ravenports is available.  If the installed version is current, the version number will be displayed, otherwise the output will look something like this:
```
# ravenadm check-ports
A newer version of Ravenports is available: 20170512.1
The 20170510.1 version is currently installed.
```

## Help command
```
ravenadm help
```
In the absence of a second argument, this command lists the recognized commands with a short description.
```
# ravenadm help check-ports
```
When the second argument matches a recognized command, the man page that covers that command will be displayed.

## Status command
```
ravenadm status <namebase>[:<variant>]
ravenadm status <path-to-list>
```
Currently the status command requires a second argument, the "namebase" or "namebase":"variant" identifier of a port.  If no variant is provided, the value of "standard" is assumed.  In other words, these commands are equivalent:
```
# ravenadm status diffutils
# ravenadm status diffutils:standard
```
This command will display the number of ports that must be built or rebuilt including the listed port if the same arguments are given to the build command.  An unlimited number of ports can be passed to the status command, and the resultant report will show the intended build actions.  This is a "dry-run" function.

In lieu of individual ports, the command may be given a path to an existing text file with a list of port origins (one per line).  The command will react as if each origin was passed through the command line.

## Status-everything command
```
ravenadm status-everything
```
This command takes no arguments.  It is the equivalent of passing every known port in the collection to the status command.  It would be used as a dry-run to build a complete repository.

## Build command
```
ravenadm build <namebase>[:<variant>]
ravenadm build <path-to-list>
```
The command takes one or more port origins.  Ravenadm will build or rebuild everything necessary to build the list of ports given.  As with the status command, the :_variant_ suffix is optional if a standard variant is desired.  If the package for the given origin already exists and is valid, the origin will be ignore.

In lieu of individual ports, the command may be given a path to an existing text file with a list of port origins (one per line).  The command will react as if each origin was passed through the command line.

## Force command
```
ravenadm force <namebase>[:<variant>]
ravenadm force <path-to-list>
```
This command acts identically to the build command with one exception: All packages associated with the given origin list will be deleted, forcing an unconditional rebuild of all listed port origins.  This does not apply to dependencies; deletion requires explicit listing on the command line or provided file.

## Build-everything command
```
ravenadm build-everything
```
This command will build or rebuild every port in the collection.  All existing valid package will be preserved, so building is limited to what is strictly necessary.

## Generate-repository command
```
ravenadm generate-repository
```
This command is use by those that wish to publish the collection of packages to a central server.  This allows an unlimited number of client machines to use the binary packages through standard mechanisms of the [BSD package management tool, pkg](https://github.com/freebsd/pkg).  This command is not strictly needed by those that wish to install built packages locally although its use is generally recommended even in that case.

Execute the command after verifying all the desired packages have successfully built.

## Purge-distfiles command
```
ravenadm purge-distfiles
```
This command is used to delete unneeded distribution tarballs to reclaim a significant amount of disk space.  As the ports tree is updated, already downloaded distribution files become obsolete.  Without periodic purging, the distfiles directory will grow by gigabytes.

## Purge-logs command
```
ravenadm purge-logs
```
This command is used to delete obsolete logs from deleted ports.

## Set-options command
```
ravenadm set-options <namebase>[:<variant>]
```
Some ports have user-definable options on the standard variant.  To explictly configure those ports to use different default values on its options, this command can be executed.  It will launch a curses-based configuration menu to set the options which is then cached.

Depending on the settings in the configure menu, the dialog may appear for every unconfigured port.  In that configuration, the only way to change already-configured ports is to use this command.  This command only accepts one port origin at a time.

## Test command
```
ravenadm test <namebase>[:<variant>]
```
This is essentially a developer command.  It acts the same as the "force" command, but additional tests are performed during the build process.  The newly-built package is also installed and uninstalled in an effort to detected files missing from the packing list (aka manifest) and additional "orphan" files that are installed without being listed on the packing manifest.

## Test-everything command
```
ravenadm test-everything
```
This command will rebuild every port in the collection using the additional procedures described in the above section.  Take care as this command *will* remove all packages before starting the bulk build.  Typical users will not need this command.

## Test-Incremental command
```
ravenadm test-incremental
```
This command will build every package that doesn't already exist with the additional test procedures explained above.  This is typically used by repository maintainers to complete package sets under the more stringent quality checks.

## Locate command
```
ravenadm locate <namebase>
```
This is another command mainly used by developers.  The Ravenports collection is split up more or less evenly into 256 "bucket" directories.  This command will inform the user which bucket the buildsheet (or source) is located.  For example:
```
# ravenadm locate m4
Found at /usr/raven/bucket_0E/m4
```
The output is affected by configure menu values.

## subpackages
```
/raven/bin/ravenadm subpackages gmake gmake:nls
gmake:standard subpackages: single
gmake:nls subpackages: single

ravenadm subpackages postgresql96
postgresql96:standard subpackages: complete server client contrib plperl plpython pltcl docs
```
This is a helper command that will quickly list the subpackages when given a port's namebase[:variant] identifier.  A list of ports identifiers can be given, similar to the build, test, and force commands.

## ravenadm generate-website

This command will generate the searchable catalog web pages.  This is how http://ravenports.ironwolf.systems/catalog is updates.  The website is placed at the "www" subdirectory of the configured "profile" directory.

## Future: Search command
To be implemented.  Will allow searching on port name, descriptions, maintainer, etc.