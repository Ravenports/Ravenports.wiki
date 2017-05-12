# Descriptions of Standard Commands

Ravenadm is primary used to build packages from source.  This section contains descriptions of commands typical users would need.  It does not list or describe the developer commands.  Note that most commands assume a functional internet connection.

## Configure command
```
ravenadm configure
```
This command launches a fairly complex configuration menu.  Ravenadm behaves according to a given profile, and this menu will modify, create, and delete these profiles.  It will also allow the user to define versions of special software such as Perl, Python, PostgreSQL, MySQL and derivatives, etc, on a per-profile basis.  This command should be the first one executed by a new user.  See the [dedicated configure command] description for details on each configuration item and submenus.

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

# Help command
```
ravenadm help
```
This command has not be implemented yet.  It is intended to provide descriptions similar to tests with commands such as:
```
# ravenadm help check-ports
```
In the absence of a second argument, the available commands will be listed.  Currently this command does nothing.

# Status command
```
ravenadm status <namebase>[:<variant>]
```
Currently the status command requires a second argument, the "namebase" or "namebase":"variant" identifier of a port.  If no variant is provided, the value of "standard" is assumed.  In other words, these commands are equivalent:
```
# ravenadm status diffutils
# ravenadm status diffutils:standard
```
This command will display the number of ports that must be built or rebuilt including the listed port if the same arguments are given to the build command.  An unlimited number of ports can be passed to the status command, and the resultant report will show the intended build actions.  This is a "dry-run" function.

In the future, the status command may be upgraded to take no arguments.  In that case, all the currently installed package origins will be assumed, and the report will show what needs to be built to completely upgrade the host system.

In the future, the command will take a single argument that is an existing text file with a list of port origins (one per line).  The command will react as if each origin was passed through the command line.

# Status-everything command
```
ravenadm status-everything
```
This command takes no arguments.  It is the equivalent of passing every known port in the collection to the status command.  It would be used as a dry-run to build a complete repository.

# build command
```
ravenadm build <namebase>[:<variant>]
```
The command takes one or more port origins.  Ravenadm will build or rebuild everything necessary to build the list of ports given.  As with the status command, the :_variant_ suffix is optional if a standard variant is desired.  If the package for the given origin already exists and is valid, the origin will be ignore.

In the future, the command will take a single argument that is an existing text file with a list of port origins (one per line).  The command will react as if each origin was passed through the command line.

# force command
```
ravenadm force <namebase>[:<variant>]
```
This command acts identically to the build command with one exception: All packages associated with the given origin list will be deleted, forcing an unconditional rebuild of all listed port origins.  This does not apply to dependencies; deletion requires explicit listing on the command line or provided file (to be implemented).

# build-everything
```
raven build-everything
```
This command will build or rebuild every port in the collection.  All existing valid package will be preserved, so building is limited to what is strictly necessary.
