When running [[Autocycler subsample]] and [[Generating input assemblies]], you will need a genome size estimate. If you don't already know the size of your genome, this page describes a couple methods for figuring it out.

A simple way to get a genome size estimate is to assemble your reads and see how big the assembly is. [Raven](https://github.com/lbcb-sci/raven) is a fast assembler, making it a good choice for this. To simplify the process, I have created the `genome_size_raven.sh` helper script which can be found in Autocycler's [`scripts`](https://github.com/rrwick/Autocycler/tree/main/scripts) directory. Another method is to use the [LRGE](https://github.com/mbhall88/lrge) tool, which is simple enough to run that no helper script is needed.

Commands:
```bash
reads=ont.fastq.gz  # your read set goes here
threads=16  # set as appropriate for your system

genome_size=$(genome_size_raven.sh "$reads" "$threads")
# OR
genome_size=$(lrge -t "$threads" "$reads")
```

Typically, the Raven method will deliver more accurate results, but the LRGE method will be faster. Both are accurate enough for the purposes of an Autocycler assembly.

| Method | Time to run  | Error rate |
|--------|--------------|------------|
| Raven  | 1-10 minutes |        <3% |
| LRGE   |    <1 minute |       <10% |

See the [LRGE paper](https://www.biorxiv.org/content/10.1101/2024.12.xx.xxxxxxv1) for a more detailed analysis of genome size estimation using LRGE, Raven and other approaches.