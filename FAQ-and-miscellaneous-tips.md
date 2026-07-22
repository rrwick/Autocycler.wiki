## Table of contents

* [Does Autocycler include an assembly pipeline?](#does-autocycler-include-an-assembly-pipeline)
* [Which assemblers should be used with Autocycler?](#which-assemblers-should-be-used-with-autocycler)
* [Polishing after Autocycler](#polishing-after-autocycler)
* [How does Autocycler compare to Trycycler?](#how-does-autocycler-compare-to-trycycler)
* [How does Autocycler compare to Hybracter?](#how-does-autocycler-compare-to-hybracter)
* [Can Autocycler be used on eukaryote genomes?](#can-autocycler-be-used-on-eukaryote-genomes)
* [Can Autocycler be used on mitochondrial/chloroplast genomes?](#can-autocycler-be-used-on-mitochondrialchloroplast-genomes)
* [Can Autocycler be used on metagenomes?](#can-autocycler-be-used-on-metagenomes)
* [Is Autocycler deterministic?](#is-autocycler-deterministic)
* [Does Autocycler rotate circular sequences to a consistent position?](#does-autocycler-rotate-circular-sequences-to-a-consistent-position)
* [How does Autocycler colour sequences in its graphs?](#how-does-autocycler-colour-sequences-in-its-graphs)
* [Suppressing terminal colours](#suppressing-terminal-colours)



## Does Autocycler include an assembly pipeline?

Autocycler itself does not include a full assembly pipeline. The ideal approach will depend on your computational environment and requirements. For example, some users may need to use job schedulers like [SLURM](https://slurm.schedmd.com/documentation.html), while others might use workflow managers such as [Nextflow](https://www.nextflow.io) or [Snakemake](https://snakemake.readthedocs.io/en/stable).

However, I have added the [`pipelines`](https://github.com/rrwick/Autocycler/tree/main/pipelines) directory to the Autocycler repository to gather such resources. It includes a [Bash-based pipeline created by myself](https://github.com/rrwick/Autocycler/tree/main/pipelines/Automated_Autocycler_Bash_script_by_Ryan_Wick) and pipelines submitted by others.

If you are optimising Autocycler assemblies or creating a pipeline, here are some things to keep in mind:
* The most time-consuming step in an Autocycler workflow is the creation of input assemblies, which can be carried out in parallel.
* The choice of input assemblers is up to you, see the next FAQ for some guidance.
* If your pipeline handles multiple isolates, I suggest running [[Autocycler table]] at the end to generate a summary table indicating how well each isolate assembled.
* You are welcome to create a pull request to add your creation to the [`pipelines`](https://github.com/rrwick/Autocycler/tree/main/pipelines) directory so others can use it. See that page for some basic contribution guidelines.



## Which assemblers should be used with Autocycler?

Autocycler is a consensus assembly tool, not an assembler itself, so you need to generate the input long-read assemblies using other tools. I have not done a systematic evaluation of exactly which combinations of assemblers work best with Autocycler, and I suspect the answer would be 'it depends' – some assemblers do better on certain taxa or types of sequences. So I recommend including at least a few different assemblers in your workflow.

Here are some of my thoughts on the available options:
* [Flye](https://github.com/mikolmogorov/Flye) is a good all-rounder and I recommend it for most workflows.
* [Canu](https://github.com/marbl/canu) produces accurate assemblies, but it can be very slow to run. Include it if you can spare the computational time. Skip it if you need a faster workflow.
* [Plassembler](https://github.com/gbouras13/plassembler) is slow to run and complicated to install (has many dependencies and needs a database), but it is the best tool at recovering small plasmids. I recommend including it if small plasmids matter to you.
* [miniasm](https://github.com/lh3/miniasm)(+[Minipolish](https://github.com/rrwick/Minipolish)), [Myloasm](https://github.com/bluenote-1577/myloasm), [Raven](https://github.com/lbcb-sci/raven) and [Redbean](https://github.com/ruanjue/wtdbg2) are all quite fast, often taking just 1 minute or so to run. If you need a quick pipeline, you can try using just these.
* Other options include [Hifiasm](https://github.com/chhylp123/hifiasm), [Ilesta](https://github.com/yvlaere/Ilesta)(+[Minipolish](https://github.com/rrwick/Minipolish)), [LJA](https://github.com/AntonBankevich/LJA), [metaMDBG](https://github.com/GaetanBenoitDev/metaMDBG), [NECAT](https://github.com/xiaochuanle/NECAT) and [NextDenovo](https://github.com/Nextomics/NextDenovo)(+[NextPolish](https://github.com/Nextomics/NextPolish)). None of these are critical, but they can be nice to include for more variety.
* All of the tools mentioned above can be run via [[Autocycler helper]] for convenience.



## Polishing after Autocycler

Since Autocycler assemblies are long-read-only, they may still contain small-scale errors produced by systematic errors in the reads. A common example would be long homopolymers: if a genome contains `A×15` at a locus but most of the long reads erroneously have `A×14` at that locus, the assembly is likely to contain the `A×14` error.

If you are assembling Oxford Nanopore reads, performing long-read polishing with [Medaka](https://github.com/nanoporetech/medaka) can help. I recommend using the `--bacteria` option for the latest methylation-aware model. If you also have short reads, then I recommend using [Polypolish](https://github.com/rrwick/Polypolish) and [Pypolca](https://github.com/gbouras13/pypolca), both of which are conservative (unlikely to introduce new errors).

Further information about polishing is available in these papers:
* [Wick RR, Judd LM, Holt KE. Assembling the perfect bacterial genome using Oxford Nanopore and Illumina sequencing. PLOS Computational Biology. 2023. doi:10.1371/journal.pcbi.1010905.](https://doi.org/10.1371/journal.pcbi.1010905) and its [online tutorial](https://github.com/rrwick/Perfect-bacterial-genome-tutorial/wiki)
* [Bouras G, Judd LM, Edwards RA, Vreugde S, Stinear TP, Wick RR. How low can you go? Short-read polishing of Oxford Nanopore bacterial genome assemblies. Microbial Genomics. 2024. doi:10.1099/mgen.0.001254.](https://doi.org/10.1099/mgen.0.001254)



## How does Autocycler compare to Trycycler?

Autocycler was designed as a faster and automated successor to Trycycler. Both tools perform the same task: combining multiple alternative assemblies of the same genome into a clean consensus assembly. Here are some key differences:
* Trycycler is human-guided and almost always requires user intervention to complete. Autocycler is automated but still allows for human intervention when needed. For many genomes, Autocycler can complete without intervention.
* Both tools produce similar results, but Autocycler is generally easier to use.
* Trycycler is slower because it is written in Python and includes sequence alignment in some steps, which can be time-intensive. Autocycler is faster, being written in Rust and avoiding sequence alignment.

For most users, Autocycler is the better choice!



## How does Autocycler compare to Hybracter?

[Hybracter](https://github.com/gbouras13/hybracter) and Autocycler occupy different niches. Some key points:
* Hybracter is a full assembly pipeline that includes pre-assembly and post-assembly steps such as read QC, short-read polishing, and sequence reorientation. Autocycler focuses solely on long-read assembly and does not perform these additional steps.
* Hybracter uses a single long-read assembler (Flye), whereas Autocycler combines multiple long-read assemblies. This allows Autocycler to avoid Flye-specific errors in its consensus assemblies.
* Hybracter assemblies (`hybracter long`) can be used as input for Autocycler! This is particularly useful because Hybracter includes specialised logic to recover small plasmids, which other long-read assemblers often struggle with.
* While Autocycler often produces complete assemblies without intervention, some genomes may fail or require manual intervention to achieve the best results. If an absolutely no-intervention assembly approach is required, Hybracter is a better choice.



## Can Autocycler be used on eukaryote genomes?

Autocycler was written for bacterial genomes, but its consensus approach can in principle apply to eukaryotes as well. Some things to keep in mind:
* Input assemblies must be complete (telomere-to-telomere). If this is not achievable, Autocycler is unsuitable.
* Chromosome ends are problematic because they are [[linear|Linear sequences]] and repetitive, so probably won't assemble well (see example below).
* Diploid or polyploid genomes will likely collapse to a consensus that switches between haplotypes (see [Heng Li's blog post](https://lh3.github.io/2021/04/17/concepts-in-phased-assemblies)). To obtain haplotype-resolved assemblies, users would need to separate haplotypes in advance and run Autocycler on each independently.

In practice, small haploid eukaryote genomes may work with Autocycler, but larger or diploid genomes will require manual intervention and experimentation.

I used Autocycler on _Cryptosporidium_ (9 Mbp genome, eight chromosomes), and it produced long consentigs for each chromosome, but each ended in an unresolved hairball due to repetitive telomeres. Here is the `consensus_assembly.gfa` file:
<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/eukaryote/cryptosporidium-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/eukaryote/cryptosporidium.png" alt="Cryptosporidium Autocycler graph" width="70%"></picture></p>



## Can Autocycler be used on mitochondrial/chloroplast genomes?

Yes! Since these genomes are circular and descended from bacterial genomes, they are well suited to an Autocycler assembly. I recommend first extracting just the mitochondrial/chloroplast reads from your long read set so you can produce input assemblies without the nuclear genome.



## Can Autocycler be used on metagenomes?

Autocycler is _not_ suitable for assembling an entire metagenome. It expects most input assemblies to be complete (one contig per replicon) which is rarely the case in metagenomic datasets.

However, Autocycler can potentially be used to refine specific components of a metagenome. For example, if a metagenomic sample contains a few high-abundance species that assemble to completion, Autocycler could be used to generate high-quality consensus assemblies for those genomes. A practical approach might involve filtering input assemblies to retain only high-confidence contigs (e.g. those that are circular and/or have high read depth) while discarding fragmented or low-confidence contigs.

Use on metagenomes falls outside Autocycler’s intended scope, and users should approach it as experimental. Manual filtering and careful validation will likely be required!



## Is Autocycler deterministic?

Yes, Autocycler itself is deterministic: for a given set of input assemblies and parameters, it will produce the same consensus assembly. However, not all assemblers are deterministic, so a full Autocycler assembly (including the generation of input assemblies) may differ from run to run.



## Does Autocycler rotate circular sequences to a consistent position?

No, unlike [Trycycler](https://github.com/rrwick/Trycycler), Autocycler does not rotate circular sequences to start at a particular gene (e.g. _dnaA_). I recommend using [Dnaapler](https://github.com/gbouras13/dnaapler) which can be run on Autocycler's FASTA and GFA files.



## How does Autocycler colour sequences in its graphs?

For some of the GFA files it creates, Autocycler adds colours to the segments using the `CL:z:` tag that [Bandage](https://github.com/rrwick/Bandage) can read:
* For the `3_bridged.gfa` graph, anchors are coloured green and bridges are coloured pink (the same scheme used by [Unicycler](https://github.com/rrwick/Unicycler)).
* For the `4_merged.gfa` and `5_final.gfa` graphs, consentigs (sequences created by merging unitigs together) are coloured blue.
* For the final consensus graph made by [[Autocycler combine]], consentigs are again coloured blue, and anything else is a bright orange-red to indicate that the assembly is not complete.



## Suppressing terminal colours

Autocycler uses some [ANSI colours](https://en.wikipedia.org/wiki/ANSI_escape_code#Colors) in its terminal output to stderr for aesthetic purposes. If you would rather no colours (e.g. when redirecting stderr to a log file), you can set the `NO_COLOR` environment variable before running Autocycler:
```bash
export NO_COLOR=1
```
