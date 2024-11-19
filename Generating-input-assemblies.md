## Basics

Each of the read subsets made by [[Autocycler subsample]] can now be assembled, producing multiple alternative assemblies of the same genome. It is beneficial to use different assemblers, as different tools can make different errors. While these assemblies are not produced by Autocycler, I have produced some helper scripts for common long-read assemblers to make them easier to run.

Importantly, the input assemblies should be _complete_, i.e. each sequence in the genome should be assembled into a single contig. Autocycler can tolerate a small number of fragmented input assemblies, but if most or all input assemblies are fragmented, Autocycler will not work. In order to achieve this, you will likely need reads which are at least as long as the longest repeat in the genome. For most bacterial genomes, 10kbp reads will be sufficient, but some genomes with long repeats will require longer reads.



## Example commands

```bash
mkdir assemblies
for i in 01 07 13 19; do
    canu.sh subsampled_reads/sample_"$i".fastq assemblies/canu_"$i" "$threads" "$genome_size"
done
for i in 02 08 14 20; do
    flye.sh subsampled_reads/sample_"$i".fastq assemblies/flye_"$i" "$threads"
done
for i in 03 09 15 21; do
    miniasm.sh subsampled_reads/sample_"$i".fastq assemblies/miniasm_"$i" "$threads"
done
for i in 04 10 16 22; do
    necat.sh subsampled_reads/sample_"$i".fastq assemblies/necat_"$i" "$threads" "$genome_size"
done
for i in 05 11 17 23; do
    nextdenovo.sh subsampled_reads/sample_"$i".fastq assemblies/nextdenovo_"$i" "$threads" "$genome_size"
done
for i in 06 12 18 24; do
    raven.sh subsampled_reads/sample_"$i".fastq assemblies/raven_"$i" "$threads"
done
```

These commands make use of the helper scripts (see below) and assume that [[Autocycler subsample]] was run with the default value of `--count 24`. Changing the assembler with each consecutive subset (e.g. Canu for subset 1, Flye for subset 2, etc) ensures that assemblies produced by any one tool are from maximally independent reads.


## Assembly helper scripts

The helper scripts are written in Bash and can be found in the [`scripts`](https://github.com/rrwick/Autocycler/tree/main/scripts) directory of the Autocycler repository.

Each takes the same arguments in the same order:
1. Input reads (FASTQ format)
2. Location/prefix of output file(s) (excluding file extension)
3. Thread count
4. Genome size (only required by some scripts but can be safely included for all)

All scripts will produce a FASTA file as their final result with the name `prefix.fasta`. For tools that also produce a GFA file, this will be saved as `prefix.gfa`. The GFA file is not used by Autocycler, but it can be helpful for manual curation of assembly quality. The assemblies are performed in temporary directories, so all other files (intermediate files, logs, etc) will be deleted.

The software requirements for each script are described at the top of the file. Some scripts (e.g. `flye.sh`) only require the assembler itself. Others (e.g. `miniasm.sh`) require other tools as well. If you use conda to manage your software dependencies, I have created a conda environment file which includes all tools needed for all helper scripts (see [[Software requirements and installation]]).



## Notes

* Autocycler itself is relatively quick to run, so this step (generating input assemblies) will be the slowest step of a full Autocycler assembly.
* While the above commands are written to run in serial (one after another), the assemblies can be generated in parallel. Since generating input assemblies is the most computationally intensive part of an Autocycler assembly, parallelising this step can save a lot of time, if you have the computational resources to do so.
* [Canu](https://github.com/marbl/canu) assemblies can be very accurate but it often takes much longer to run than other assemblers. I recommend using Canu if you have the time and computational resources, but you may wish to exclude it for performance reasons.
* In my experience [NECAT](https://github.com/xiaochuanle/NECAT) can sometimes crash and fail to produce an assembly. Re-running with a different thread count often allows it to complete successfully.
* There is also a helper script for [LJA](https://github.com/AntonBankevich/LJA), but I did not include this assembler in the above commands because it was designed specifically for PacBio HiFi reads. That being said, I have tried it on modern ONT reads (R10.4.1 with sup basecalling) and it worked well.
* There is also a helper script for [metaMDBG](https://github.com/GaetanBenoitDev/metaMDBG), but I did not include this assembler in the above commands because it was designed specifically for metagenomes. However, it seems to work well on isolates, and the helper script includes a depth filter to remove low-depth contigs from the assembly.
* There is also a helper script for [Redbean](https://github.com/ruanjue/wtdbg2), but I did not include this assembler in the above commands because in my experience it produces lower quality assemblies. It is fast to run, however, so may be appropriate when computational resources are limited.



## Optional manual intervention

Before continuing to the [[next step|Autocycler compress]], consider inspecting each input assembly to identify and remove incomplete or problematic assemblies. This optional step helps ensure the rest of Autocycler's pipeline proceeds smoothly.

Consider the following:
* __Check chromosome length:__ For most bacterial genomes, a single chromosome constitutes the majority of the genome. If an assembly lacks a contig of the expected chromosomal length, it is likely fragmented. For example, an _E. coli_ chromosome is ~5 Mbp in length, so a complete _E. coli_ assembly should contain a ~5 Mbp contig. If an _E. coli_ assembly instead contains a 3 Mbp and 2 Mbp contig, it is almost certainly incomplete.
* __Visual inspection of GFA:__ For assemblers that produce a GFA graph file, a visual inspection in [Bandage](https://github.com/rrwick/Bandage) (or the currently maintained fork [BandageNG](https://github.com/asl/BandageNG)) can be useful. Most bacterial sequences are circular, and a contig with a single circularising link (connecting its start to its end) in the graph is likely complete.
* __Input read sufficiency:__ If one or two or the input assemblies contain incomplete sequences, that's generally not a concern. But if many or most input assemblies are fragmented, that suggests that your input read set may be insufficient. For example, your genome may contain a long repeat exceeding your read length.
* __What to remove:__ If an assembly has a fragmented sequence, you can delete the fragmented contigs but leave the rest of the assembly. For example, if an assembly had an incomplete chromosome but all the plasmids were complete, then you can just delete the chromosomal fragments and leave the complete plasmids.