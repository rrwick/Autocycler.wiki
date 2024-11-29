When running [[Autocycler subsample]] and [[Generating input assemblies]], you will need a genome size estimate. If you don't know the size of your genome, this page describes a couple methods for figuring it out.



## Raven assembly

A simple way to get a genome size estimate is to simply assemble your reads and see how big the assembly is. Raven is the fastest assembler for which I've written a [[helper script|Generating-input-assemblies#assembly-helper-scripts]], so it's a good choice for this. Note that you'll need [seqtk](https://github.com/lh3/seqtk) installed to run the following commands.

```bash
reads=your_reads_here.fastq.gz
threads=16

raven.sh "$reads" temp_assembly "$threads"
genome_size=$(seqtk size DMG2406645.fasta | cut -f2)
rm temp_assembly.*
```



## LRGE

```bash
reads=your_reads_here.fastq.gz
threads=16

genome_size=$(lrge -t"$threads" "$reads")
```

* Faster than Raven
* A bit less accurate, but still good enough!
