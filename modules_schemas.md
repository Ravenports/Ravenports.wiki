Module: schemas

### Arguments

subpackage (exactly 1)

### Description

This module uses the glib package triggers to establish the gconf and glib schemas.

#### Specification sheet variables
```
GCONF_CONFIG_OPTIONS    Options parameter for heredoc script
                        Default: merged

GCONF_CONFIG_DIRECTORY  Location for the schema installation
                        Default: etc/gconf/gconf.xml.defaults

GCONF_SCHEMAS           Set the following to list of all the gconf schema files that
                        your port installs. These schema files and %gconf.xml files
                        will be automatically added to the subpackage manifest. For
                        example, if your port has "etc/gconf/schemas/(foo.schemas
                        and bar.schemas)", add the following to your Makefile:
                        "GCONF_SCHEMAS=foo.schemas bar.schemas".

GLIB_SCHEMAS            Set the following to list of all gsettings schema files
                        (*.gschema.xml) that your ports installs. The schema files
                        will be automatically added to the subpackage manifest. For
                        example, if your port has
                        "share/glib-2.0/schemas/(foo.gschema.xml and bar.gschema.xml)",
                        add the following to your Makefile:
                        "GLIB_SCHEMAS=foo.gschema.xml bar.gschema.xml".
```

### Ravenadm Incorporation
```
EXRUN[subpackage]+= gtk3:icon-cache:std
```

***
[Back to Modules List](../wiki/Chapter-10)