# Package Operations Scripts
All files listed below are to be located in the **files** subdirectory.

# Introduction

rvn(8) runs scripts at distinct phases of package maintenance:

* During package installation, before extracting files
* During package installation, after extracting files
* During package removal, before file deletion
* During package removal, after file deletion

There are two types of supported scripts: Bourne shell and Lua.

# Script types

Since there are two script types and 4 supported phases, there are 8 unique script types:

* pre-install
* post-install
* pre-deinstall
* pre-install-lua
* post-install-lua
* pre-deinstall-lua
* post-deinstall-lua

