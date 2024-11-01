Module: ruby

### Arguments

* none
* ["v31" | "v32" | "v33" ]
* "build"
* "interp"

### Description

The module handles dependencies on the ruby interpreter.

#### Variables that can be set on the specification sheet:
```
RUBY_SETUP        Set to the alternative name of setup.rb
                  default: setup.rb
RUBY_EXTCONF      Set to the alternative name of extconf.rb
                  default: extconf.rb
RUBY_FLAGS        flags passed to ruby
                  default: (blank string)
```

#### Read-only Make variables defined by module:
```
RUBY                 Set to full path of ruby 
                     defined: ${LOCALBASE}/bin/${RUBY_NAME}
RUBY_VER             Set to the alternative short X.Y version of ruby 
                     example: "3.2"
RUBY_SUFFIX          Suffix for ruby binaries and directories
                     example "32"
RUBY_ARCH            Set to target architecture name
                     defined: ${ARCH_STANDARD}-${RUBY_OPSYSMAJ} 
RUBY_SHLIBVER        Major version of libruby
                     example "32"
RUBY_LIBDIR          Installation path for architecture independent libraries
                     defined: ${PREFIX}/lib/ruby/${RUBY_VER}
RUBY_ARCHLIBDIR      Installation path for architecture dependent libraries
                     defined: ${RUBY_LIBDIR}/${RUBY_ARCH}
RUBY_SITELIBDIR      Installation path for site architecture independent libraries
                     defined: ${RUBY_SITEDIR}/${RUBY_VER}
RUBY_SITEARCHLIBDIR  Installation path for site architecture dependent libraries 
                     defined: ${RUBY_SITELIBDIR}/${RUBY_ARCH}
RUBY_DOCDIR          Installation path for documents
                     defined: ${PREFIX}/share/doc/${RUBY_NAME}
RUBY_EXAMPLESDIR     Installation path for examples
                     defined: ${PREFIX}/share/examples/${RUBY_NAME}
RUBY_RIDIR           Installation path for site architecture independent ri documents
                     defined: ${PREFIX}/share/ri/${RUBY_VER}/system
RUBY_SITERIDIR       Installation path for site architecture dependent ri documents
                     defined: ${PREFIX}/share/ri/${RUBY_VER}/site
```

### Ravenadm Incorporation