# USES modules

USES macros make it easy to declare requirements and settings for a port. They can add dependencies, change building behavior, add metadata to packages, and so on, all by selecting simple, preset values..

Each section in this chapter describes a possible value for USES, along with its possible arguments. Arguments are appended to the value after a colon (:). Multiple arguments are separated by commas (,).

Example using multiple values
```
USES=                  bison perl
```
Example adding an argument
```
USES=                  libtool:keepla
```
Example adding multiple arguments
```
USES=                  drupal:7,theme
```
Example mixing it all together
```
USES=                  pgsql:9.3+ cpe python:2.7,build
```

## Supported Modules

* [ada](modules_ada)
* [autoreconf](modules_autoreconf)
* [bdb](modules_bdb)
* [bfd](modules_bfd)
* [bison](modules_bison)
* [bsd](modules_bsd)
* [bz2](modules_bz2)
* [c++](modules_cxx)
* [cargo](modules_cargo)
* [cclibs](modules_cclibs)
* [charsetfix](modules_charsetfix)
* [clang](modules_clang)
* [cmake](modules_cmake)
* [compiler](modules_compiler)
* [cpe](modules_cpe)
* [cran](modules_cran)
* [curl](modules_curl)
* [desktop-utils](modules_desktop_utils)
* [destdirfix](modules_destdirfix)
* [display](modules_display)
* [dos2unix](modules_dos2unix)
* [execinfo](modules_execinfo)
* [expat](modules_expat)
* [fbsd10fix](modules_fbsd10fix)
* [fontconfig](modules_fontconfig)
* [fonts](modules_fonts)
* [fortran](modules_fortran)
* [freetype](modules_freetype)
* [gem](modules_gem)
* [gettext](modules_gettext)
* [gif](modules_gif)
* [gmake](modules_gmake)
* [gnome-icons](modules_gnome_icons)
* [gold](modules_gold)
* [gprbuild](modules_gprbuild)
* [gtk-doc](modules_gtk_doc)
* [iconv](modules_iconv)
* [intltoolfix](modules_intltoolfix)
* [jpeg](modules_jpeg)
* [libtool](modules_libtool)
* [lua](modules_lua)
* [lz4](modules_lz4)
* [lzo](modules_lzo)
* [macfix](modules_macfix)
* [makeinfo](modules_makeinfo)
* [mbsdfix](modules_mbsdfix)
* [mesa](modules_mesa)
* [meson](modules_meson)
* [mime-info](modules_mimeinfo)
* [mold](modules_mold)
* [mysql](modules_mysql)
* [ncurses](modules_ncurses)
* [ninja](modules_ninja)
* [pcre](modules_pcre)
* [pcre2](modules_pcre2)
* [perl](modules_perl)
* [perl-interp](modules_perl_interp)
* [pgsql](modules_pgsql)
* [php](modules_php)
* [pkgconfig](modules_pkgconfig)
* [png](modules_png)
* [python](modules_python)
* [qt5](modules_qt5)
* [qt6](modules_qt6)
* [readline](modules_readline)
* [rootca](modules_rootca)
* [ruby](modules_ruby)
* [schemas](modules_schemas)
* [scons](modules_scons)
* [shebangfix](modules_shebangfix)
* [smf](modules_smf)
* [solaris-funcs](modules_solaris-funcs)
* [solfix](modules_solfix)
* [sqlite](modules_sqlite)
* [ssl](modules_ssl)
* [tcl](modules_tcl)
* [tiff](modules_tiff)
* [xz](modules_xz)
* [zlib](modules_zlib)
* [zstd](modules_zstd)

| Previous Chapter: [Port Options](../wiki/Chapter-9) | [home](Ravenporters_Guide) | Next Chapter: [Special considerations](../wiki/Chapter-11)  |
| ----- |:-----:| -----:|