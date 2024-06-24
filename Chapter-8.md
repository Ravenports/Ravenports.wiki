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

## Definitions

This section describes how to define scripts per subpackage.

### Format

A subpackage may have multiple scripts, but they all have to be captured in the same file.  The file format is 
[Universal Configuration Language (UCL)](https://github.com/vstakhov/libucl/blob/master/README.md) which is validated during the specification generation.

The script files consist of exactly one named objects whose elements are named arrays of objects.
Those names are restricted to the 8 script times above.
Each object inside the array have two required elements:

    args     String with arguments to pass to script.
             The arguments separated by a single space.
    code     String containing the entire script.

The arguments are not escaped or quoted, so it's not possible to define an argument that contains
a space.  One possible workaround is replace the space with a dummy character (e.g. '@') and
have the script replace the dummy character with a space during execution.

Example:
```
scripts: {
   pre-install: [{code: "exit 1", args: ""}]
   post-install: [{
      args: "A B"
      code: "echo \$1 \$2"
   }]
   post-install-lua: [
    {
       args: ''
       code: 'print("this is post install1")'
    }
    {
       args: ''
       code: 'print("this is post install2")'
    }
    {
       args: 'b.sample'
       code: <<EOS
  sample_file = pkg.prefixed_path(arg[1])
  if arg[2] == nil then
    target_file = string.gsub(sample_file,'.sample', "")
  else
    target_file = pkg.prefixed_path(arg[2])
  end
  if not pkg.stat(target_file) then
    pkg.copy(sample_file, target_file)
  end
EOS
    }
  ]
}
```

The first level object name can be anything, but "scripts" is the convention.

### Files

#### scripts-[subpackage].ucl & scripts-[subpackage].ucl.in

This is the standard script file for the indicated subpackage.
When files/scripts-[subpackage].ucl.in template file is present, SUB_FILES must contain "scripts-[subpackage].ucl".

#### scripts-[subpackage]-[opsys].ucl & scripts-[subpackage]-[opsys].ucl.in

This file defines system-specific scripts.  To avoid definition conflict, use "[opsys]" for the object's name.
The [opsys] must be one of the supported platforms written in lowercase, e.g. files/scripts-primary-dragonfly.ucl.in .
When the template version is used, SUB_FILES must contain "scripts-[subpackage]-[opsys].ucl".

#### scripts-[subpackage]-[arch].ucl & scripts-[subpackage]-[arch].ucl.in

This file defines architecture-specific scripts.  To avoid definition conflict, use "[arch]" for the object's name.
Example: files/scripts-single-x86_64.ucl.in.
When the template version is used, SUB_FILES must contain "scripts-[subpackage]-[arch].ucl".

#### scripts-[subpackage]-[opsys]-[arch].ucl & scripts-[subpackage]-[opsys]-[arch].ucl.in

This file defines system- and architecture-specific scripts.  To avoid definition conflict, use "[opsys]-[arch]" for the object's name.
Example: files/scripts-tools-freebsd-x86_64.ucl.in.
When the template version is used, SUB_FILES must contain "scripts-[subpackage]-[opsys]-[arch].ucl".