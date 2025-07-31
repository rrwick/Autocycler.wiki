This page describes how to use Autocycler with the absolute minimum amount of information!

First, you'll need to install Autocycler and various long-read assemblers. I recommend using [this environment file](https://github.com/rrwick/Autocycler/tree/main/pipelines/Conda_environment_file_by_Ryan_Wick) to install everything in one conda environment.

Then to run Autocycler, you can use [this Bash script](https://github.com/rrwick/Autocycler/tree/main/pipelines/Automated_Autocycler_Bash_script_by_Ryan_Wick). It takes three input parameters: a long-read FASTQ, a thread count and a parallel job count:
```
autocycler_full.sh reads.fastq.gz 16 4
```

When finished, you'll find your assembly located here: `autocycler_out/consensus_assembly.fasta`.