[Dnaapler](https://github.com/gbouras13/dnaapler) is a tool for reorienting complete microbial genome assemblies. It can be run on an Autocycler assembly to ensure that sequences start at a consistent point, e.g. a _dnaA_ or _repA_ coding sequence.

As of v1.2.0, Dnaapler can accept GFA inputs, in which case it will use the graph structure to only reorient circular sequences. This prevents it from erroneously reorienting a linear sequence as if it were circular (which can occur with FASTA inputs). It is therefore recommended to run Dnaapler on Autocycler GFA files, not Autocycler FASTA files.

When Dnaapler is run with a GFA input, it will produce a GFA output. You can then use [[Autocycler gfa2fasta]] to convert the reoriented assembly to FASTA format.

Example workflow:
```bash
# previous Autocycler commands...
autocycler combine -a autocycler_out -i autocycler_out/clustering/qc_pass/cluster_*/5_final.gfa
dnaapler all -i autocycler_out/consensus_assembly.fasta -o dnaapler -t 8
autocycler gfa2fasta -i dnaapler/dnaapler_reoriented.gfa -o final_assembly.fasta
```