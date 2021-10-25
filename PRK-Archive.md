`.prk` (standing for **P**araStep a**rc**hive) is the archive format i’ve chosen to create and use to store other files that i can’t (or don’t want to) embed into assemblies. I’ve taken inspiration from valve’s VPK format, but it’s definitely not cross compatible. There are different versions, and here’s the documentation for them:

## Directory-Content based
These versions have a `.prk` master “directory” file, which tells which subsequent `.prkc` file the archived file is in.

* [V1](prk/v1.md)

## Single-File Based
These versions are self-contained, and don’t have any `.prkc` files

* TBD
