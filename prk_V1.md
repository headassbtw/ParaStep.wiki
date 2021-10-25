V1 is the first version i’ve created, to demo what i could do, and to stop relying on respawn’s VPK format.

Specs are as follows:

* Version (**Int16**)
* Number of files (**Int16**)
* Entries for files:

    * Idx (which `.prkc` the file's data is in, **Int16**)
    * Offset (the location in the `.prkc` file where the data starts, **Int64**)
    * Compressed Size (**Int64**)
    * Decompressed Size (**Int64**)
    * Path Length in Bytes (**Int64**)
    * Path (**String**)