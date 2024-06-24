# Package Operations Scripts
All files listed below are to be located in the **files** subdirectory.

## Introduction

rvn(8) runs scripts at distinct phases of package maintenance:

* During package installation, before extracting files
* During package installation, after extracting files
* During package removal, before file deletion
* During package removal, after file deletion

There are two types of supported scripts: Bourne shell and Lua.

## Script types

Since there are two script types and 4 supported phases, there are 8 unique script types:

* pre-install
* post-install
* pre-deinstall
* pre-install-lua
* post-install-lua
* pre-deinstall-lua
* post-deinstall-lua

### Bourne Scripts

There are 7 environment variables defined for the bourne scripts:

    PKG_NAMEBASE     Represents the namebase of the port that created the package.
    PKG_SUBPACKAGE   Represents the subpackage of the port variant.
    PKG_VARIANT      Represents the name of the variant of the port.
    PKG_PREFIX       PREFIX defined within the package at build time.
    PKG_ROOTDIR      represents the root directory where the package will be installed
                     as specified by the -r arguments passed to rvn(8).
    PKG_OUTFILE      path to a temporary file to to be used to be able to send
                     messages via >> to the user that will be shown at the end of the
                     rvn(8) process.
    PKG_UPGRADE      Variable existing when the scripts is run in the context of an
                     upgrade of the package

### Lua Scripts

There are 6 predefined variables for Lua scripts:

    pkg_namebase     namebase of the package.
    pkg_subpackage   subpackage of the package.
    pkg_variant      variant of the package.
    pkg_prefix       PREFIX defined within the package at build time.
    pkg_rootdir      represents the root directory where the package will be
                     installed as specified by the -r arguments passed to rvn(8).
    pkg_upgrade      Boolean to inform the script that it is running in the
                     context of an upgrade

The complete Lua API is available with the exception of the following changes:

    io.open()     has been modified to limit opening files inside the rootdir
                  specified by the -r argument passed to rvn(8).
    os.remove()   has been modified to limit deleting files inside the rootdir
                  specified by the -r argument passed to rvn(8).
    os.rename()   has been modified to limit renaming files inside the rootdir
                  specified by the -r argument passed to rvn(8).
    os.execute()  has been disabled.
    os.exit()     has been disabled.

