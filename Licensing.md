# Licensing

Compared to other package systems, Ravenports currently has a very limited license framework.  The license data is essentially "information-only"; there's no way to prevent the building of packages of licenses you don't like, for example.  The **pkg info** command will summarize the licenses used and whether they are single, dual or multi-licensed.

License information is considered optional, but very nice to have.

## LICENSES

The LICENSES field has the format of "${subpackage}:${name}".  The ${subpackage} value must match one of the defined subpackage, and the ${name} must match of the following:

