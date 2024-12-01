When running [[Autocycler subsample]] and [[Generating input assemblies]], you will need a genome size estimate. If you don't know the size of your genome, this page describes a couple methods for figuring it out.

Both methods store the result in a Bash variable named `genome_size` so you can use `"$genome_size"` in any commands that need the estimate.



## Raven assembly

A simple way to get a genome size estimate is to simply assemble your reads and see how big the assembly is. [Raven](https://github.com/lbcb-sci/raven) is the fastest assembler for which I've written a [[helper script|Generating-input-assemblies#assembly-helper-scripts]], so it's a good choice for this.

Requirements:
* The `raven.sh` [[helper script|Software-requirements-and-installation#installing-helper-scripts]]
* [seqtk](https://github.com/lh3/seqtk) for getting the size of the resulting FASTA

```bash
reads= ont.fastq.gz
threads=16

raven.sh "$reads" temp_assembly "$threads"
genome_size=$(seqtk size DMG2406645.fasta | cut -f2)
rm temp_assembly.*
```



## LRGE

[LRGE](https://github.com/mbhall88/lrge) is a tool which uses pairwise read alignments to get a quick genome size estimate. This approach may be slightly less accurate than the Raven approach above (typically <10%) error, but it's much faster and still accurate enough.

The only requirement is [LRGE](https://github.com/mbhall88/lrge) itself.

```bash
reads= ont.fastq.gz
threads=16

genome_size=$(lrge -t"$threads" "$reads")
```


## Comparison

Typically, the Raven method will deliver more accurate results, but the LRGE method will be faster. Both are accurate enough for the purposes of an Autocycler assembly.

| Method | Time to run  | Error rate |
|--------|--------------|------------|
| Raven  | 1-10 minutes |        <3% |
| LRGE   |    <1 minute |       <10% |
