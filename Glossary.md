* **contig**: a sequence from one of the input assemblies
* **unitig**: a sequence created by Autocycler's compacted De Bruijn graph
* **anchor unitig**: a unitig which appears exactly once in each input assembly
* **bridge**: a connection between two anchor unitigs
* **unique bridge**: a bridge which doesn't conflict with any other bridges
* **conflicting bridge**: a bridge which conflicts with other bridges, i.e. both cannot be applied.