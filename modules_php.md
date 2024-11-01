Module: php

### Arguments

phpize, ext, zend, build, cli, (cgi|mod), web, embed, (81|82|83)

#### Impact
```
phpize   : Use to build a PHP extension.
ext      : Use to build, install and register a PHP extension.
zend     : Use to build, install and register a Zend extension.
build    : Set PHP also as a build dependency.
cli      : Require the CLI version of PHP.
cgi      : Require the CGI version of PHP.
mod      : Require the Apache Module for PHP.
web      : Require the Apache Module or the CGI version of PHP.
embed    : Require the embedded library version of PHP.
80       : Specify latest PHP 8.0.x (otherwise use default PHP)
81       : Specify latest PHP 8.1.x (otherwise use default PHP)
82       : Specify latest PHP 8.2.x (otherwise use default PHP)
```

### Description

This module sets dependencies on a PHP interpreter and all the PHP modules required to build the port.

If the port requires a predefined set of PHP extensions, they can be listed in this way:
```
PHP_EXTENSIONS=             ext1 ext2 ext3
```

PHP and Zend extensions built with "ext" or "zend" arguments are automatically enabled when the port is installed. 
Each port creates a PHP_EXT_INI_FILE file and registers the extension in it.

The PHP_EXT_INI_FILE file has a priority number embedded into its name so that extensions are loaded in the right order. 
The priority is defined by PHP_MOD_PRIORITY and is a number between 00 and 99.

For extensions that do not depend on any extension, the priority is automatically set to 20. Conversely, dependent extensions have their priority set to 30. Some extensions may need to be loaded before everything else (e.g. opcache), or after priority 30 extensions. In those cases, add PHP_MOD_PRIORITY=XX in the port's Makefile.

For example:
```
USES=                   php:ext
PHP_EXTENSIONS=	        xml wddx
PHP_MOD_PRIORITY=       40
```

The port may define PHP_HEADER_DIRS to copy additional headers to package.

#### Variables supported on the specification sheet
```
PHP_EXTENSIONS   : list of extensions to add as dependencies
PHP_MOD_PRIORITY : dictate order module is loaded by overriding its priority
PHP_HEADER_DIRS  : specify additional headers to install for the module
PHP_MODNAME      : Set module's name (default is the $NAMEBASE with the phpXX- prefix removed)
```

### Ravenadm Incorporation
```
if arguments contains at least one of "build", "phpize", "ext", "zend":
   BUILD_DEPENDS+=     phpXX:dev:std
   BUILDRUN_DEPENDS+=  phpXX:primary:std
else:
   RUN_DEPENDS+=       phpXX:primary:std

if arguments contain at least one of "phpize", "ext", "zend":
   BUILD_DEPENDS+=     autoconf:primary:std

for each extension:
   if arguments contain "build" or "ext":
       BUILD_DEPENDS+= phpXX-<extension>:single:std
   else:
       RUN_DEPENDS+=   phpXX-<extension>:single:std
```

***
[Back to Modules List](../wiki/Chapter-10)