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

This command will install or upgrade to the latest version of Ravenports (conspiracy collection).  If the currently installed version of Ravenports is the same as the latest version, that information will be displayed but nothing more will happen.  The download and installation of Ravenports is completely automatic. 
