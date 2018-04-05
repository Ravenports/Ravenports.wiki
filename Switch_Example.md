# Switching to Ravenports on *BSD

This page serves as a checklist for configurations to update on FreeBSD and DragonFly when switching from FreeBSD Port or DPorts respectively.

## 1. Get a list of what's installed by Ports

```
pkg query -e "%a = 0" "%n" > ~/prime.list
```
The above command will return all the primary packages that were installed via the "pkg install" command.  What is excluded are all the packages pulled in as a result of the installation.  Saving this list helps to remember to install the ravenports counterparts.

## 2. Install the ravenports counterparts
```
/raven/sbin/pkg ins <package name triplet>
```
Each package has a unique triplet name, e.g. 

    vim-single-loaded
    xorg-single-standard
    git-complete-standard
    ccache-primary-standard

Using standard pkg(8) search commands, or by checking out the [Ravenports catalog](http://www.ravenports.com/catalog/), determine the full package name and install each desired one.

## 3. Update RC scripts

#### Update /etc/rc.conf to find the Ravenports RC scripts

Override default value of **local_startup**

add to /etc/rc.conf:
> local_startup="/raven/etc/rc.d /usr/local/etc/rc.d"

The above example puts ravenports RC scripts at a higher priority than ports/dports

#### Check over contents of /etc/rc.conf

The contents of /etc/rc.conf my contain references to "/usr/local".  You'll likely want to replace that string with "/raven"

#### Update any configuration files

There may be configuration files located at the /usr/local/etc directory or its subdirectories.  If so, edit analogous ravenports files (/raven/etc) or copy them over to /raven/etc.  Don't blindly copy; review each configuration file to ensure file paths are appropriate.

## 4. Update default PATH definition

Check the following files (as appropriate) and add /raven/bin and /raven/sbin 
```
~/.profile
~/.login
~/.cshrc
~/.shrc
~/.bashrc
```
Depending on the system, you might be able to remove /usr/local/bin and /usr/local/sbin while there.

## GOTCHAS

In rare cases, FreeBSD ports and ravenports share directories, e.g. /var/db/mysql_secure.  In this example, if mysql56-server is installed by ports, and then it's installed on ravenports, and then it's removed on ports, some directories installed by both may be removed.  Doing a forced reinstall on all packages after ports packages are removed should fix that.