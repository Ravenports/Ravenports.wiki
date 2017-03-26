# USES modules

## cpe

Arguments: None

Include Common Platform Enumeration (CPE) information in package manifest as a CPE 2.3 formatted string. See the [CPE specification](http://static.nvd.nist.gov/feeds/xml/cpe/dictionary/official-cpe-dictionary_v2.3.xml) for details. To add CPE information to a port, follow these steps:

> 1. Search for the official CPE para for the software product either by using the NVD's CPE search engine or in the [official CPE dictionary]http://static.nvd.nist.gov/feeds/xml/cpe/dictionary/official-cpe-dictionary_v2.3.xml (warning, very large XML file). Do not ever make up CPE data.
>
> 1. Add cpe to USES.  The resultant value can be seen with **pkg info** and reviewing annotations/cpe field.  You would see something like 
> ```
> cpe:2.3:a:gnu:gmake:4.2.1:::::dragonfly4.7:x64
> ```
> 1. The product name defaults to NAMEBASE, but can be set with CPE_PRODUCT in the specification.
> 1. The vendor name defaults to the product name, but can be set with CPE_VENDOR.
> 1. The version defaults to the specification's VERSION, but can be set with CPE_VERSION.
> 1. The update field is empty by default, but can be set with CPE_UPDATE
> 

## gmake 

TBW

## libtool

TBW

| Previous Chapter: [Std file substitutions](../wiki/Chapter-9) | [home](Ravenporters_Guide) | Next Chapter: [Special considerations](../wiki/Chapter-11)  |
| ----- |:-----:| -----:|