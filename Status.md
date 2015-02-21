# Status

Bad stuff:

* currently very slow (6-7 minutes for a fairly large testbench)
* uses a lot of memory (6 gigabytes peak usage!)
* very likely has (grammar) bugs [0]
* defers some syntax checking to a parsetree visitor (which doesn't yet exist)
* no semantic checking yet

Good stuff:

* successfully parses several large real code bases
* successfully parses the reference implemenation of UVM
* includes regression tests
* can output entire parsetree as compressed XML, thus enabling other tools to be made

[0] Then again, the LRM grammar is ambiguous and has quite a few bugs and inconsistencies.