# Port Creation Walk-through

This page serves as an example on how to create a new ravenport.

## Step 1: Select a good port name

The namebase of a port often comes directly from the distribution tarball, but not always.  If the port exists in the FreeBSD ports collection, pkgsrc, or ArchLinux packages, consider using the same name these ports use.  

After picking a candidate name, go to https://repology.org/ and find the **search packages** box under the **Quick navigation** heading.  Use the search feature here get a list of repology entries matching the candidate name pattern and look for an exact match.  Click on that match's link to see all the variations that map to the repology entry and confirm that the repology entry actually refers to the same software you are trying to port.

If you find your name isn't a good candidate, use Repology's search feature to identify what other repositories are using and attempt to maintain consistency.

In some cases, the commonly used name is not good (often based on a poor name for the distribution file).  We can intentionally select a namebase that differs from others commonly used, but we may have to open an issue at repology to fix mapping later.

For our example, I enter "libgit" in the repology search box, with these results:

| Metapackage |	Spread	| Newest |
| :--- | --- | ---: |
haskell:gitlib-libgit2 | 2 |3.1.12|
haskell:hlibgit2 |2 |0.18.0.162|
haskell:libgit|2|0.3.12|
libgit2|20|0.26.012|
libgit2-25|1|0.25.1|
libgit2-glib|14|0.26.010|
libgitimport|1|0.0.1|
mingw-w64-libgit2|1|0.26.0|

Okay, so "libgit2" looks like the winner.  After clicking on the libgit2 hyperlink, I confirm that every repository uses "libgit2" except **AUR** which uses "libgit2-git".  I click on the "information" tab at the top of the page and confirm from the "Homepage" and "Downloads" section that libgit2 refers to the same software I'm trying to port.  I leave this "information" page up to refer to it later.

## Step 2: F



| Previous Chapter: [Updating](../wiki/Chapter-13) | [home](Ravenporters_Guide) | Next Chapter: [Appendix](Appendix)  |
| ----- |:-----:| -----:|