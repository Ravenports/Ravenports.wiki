Module: fonts

### Arguments

"fc" or "fontsdir" (implied)

### Description

Ports should use USES=fonts with an argument only when necessary.

Xorg supports TrueType and OpenType via either of the two font subsystems.

Ports to install fonts with which mkfontdir or fc-cache do not work well
should use :fc and/or :fontsdir argument.  fc-cache and mkfontdir
get information such as fontname, encoding, etc. from a font file.
However, mkfontdir does not understand information in some scalable
fonts.  Typical examples are TrueType Collection format and
CJK (Chinese, Japanese, and Korean) TrueType font.  The former is
a format which contains multiple fonts in a single file.
While Xorg supports it, mkfontdir does not generate correct
fonts.dir entries from a TTC font.  CJK fonts often require
modifiers in a XFLD entry to enable special feature which mkfontdir
does not support, either.

Note that ports which do not want mkfontdir need to use
a separate FONTSDIR, not shared ones such as misc or TTF.
This is because other ports using @fontsdir update fonts.dir in these
font directories upon installation and deinstallation.  mkfontdir will
overwrite manually-added entries.

#### Specification definition
```
FONTNAME	Mandatory definition - name of the font

FONTROOTDIR	Font installation root location (don't change)
                Default: ${PREFIX}/share/fonts

FONTSDIR	Font installation location
                Default: ${FONTROOTDIR}/${FONTNAME}
```

### Ravenadm Incorporation
```
if argument = fc:
  BUILD_DEPENDS+=	fontconfig:dev:std
  BUILDRUN_DEPENDS+=	fontconfig:primary:std

if argument = fontsdir:
  BUILD_DEPENDS+=	fontconfig:dev:std
  BUILDRUN_DEPENDS+=	fontconfig:primary:std
  BUILDRUN_DEPENDS+=	xorg-mkfontscale:primary:std
```

***
[Back to Modules List](../wiki/Chapter-10)