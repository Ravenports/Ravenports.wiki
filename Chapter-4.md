# Descriptions

Each package contains a description about the role of the package.  These
description files define those descriptions.  The number of packages created
by a port is influenced by the number of package variants and the number of
subpackages of each variant.

The descriptions are files located in the source port's **description** subdirectory.
The description files have a "desc." prefix, followed by the subpackage name and
optionally the variant.

For example, take a port with two variants ("standard", "chinese").  
The first variant has three subpackages,  ("alpha", "bravo", "charlie") and 
the second variant also has three subpackages ("alpha", "charlie", "delta").  
In the most complex case, there will be six description files, one for each package.
```
descriptions/desc.alpha.standard
descriptions/desc.alpha.chinese
descriptions/desc.bravo.standard
descriptions/desc.charlie.standard
descriptions/desc.charlie.chinese
descriptions/desc.delta.chinese
```

If there are multiple variants that have subpackage names in common, a single description
file can be used for all of them (otherwise every variant must have their own file).  The
previous example could reduce to this:
```
descriptions/desc.alpha
descriptions/desc.bravo.standard
descriptions/desc.charlie
descriptions/desc.delta.chinese
```

Some subpackage names have special meaning: "docs", "examples", and "complete".
The definition of package descriptions for these subpackages are optional.  If the
following files are missing, they'll be defined as:

**descriptions/desc.docs:**
```
This is the documents subpackage of the <<two-part origin>> port.
```

**descriptions/desc.examples:**
```
This is the examples subpackage of the <<two-part origin>> port.
```

**descriptions/desc.complete:**
```
This is the <<two-part origin>> metapackage.
It pulls in all subpackages of <<two-part origin>>.
```

A well-written description is complete enough that users would not have to consult the documentation or visit the website to understand what the software does, how it can be useful, or what particularly nice features it has. Mentioning certain requirements like a graphical toolkit, heavy dependencies, runtime environment, or implementation languages help users decide whether this package will work for them.

The description must be limited to 22 lines.  Each line is limited to a maximum of 75 characters.
Do not include a web URL.  This is provided in the specification already.

| Previous Chapter: [Specification](../wiki/Chapter-3) | [home](Ravenporters_Guide) | Next Chapter: [Distinfo](../wiki/Chapter-5)  |
| ----- |:-----:| -----:|