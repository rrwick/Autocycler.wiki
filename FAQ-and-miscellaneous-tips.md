
## How does Autocycler compare to Trycycler?

Autocycler was designed to be a faster and automated successor to Trycycler. Both tools perform the same task: combining multiple alternative assemblies of the same genome into a clean consensus assembly.

* Trycycler was designed to be human-guided.
* Autocycler was designed to be automated (but still allow for human intervention).
* They should give very similar results, but Autocycler is probably easier to use.
* Performance:
  * Trycycler is slower. Written in Python, and it has a few steps which involve aligning all the reads, which is slow.
  * Autocycler is faster. Written in Rust and doesn't align reads.

Most users will probably be better off with Autocycler!



## Can Autocycler be used on eukaryote genomes?

For Autocycler to work, the input assemblies need to mostly be complete: one sequence per piece of DNA in the genome. So if T2T assemblies are possible, then Autocycler should work!

However, phased diploid assemblies might create a problem in the clustering step. If there is a lot of heterozygosity, the two haplotypes for each chromosome might separate in the UPGMA tree, in which case clustering might work (potentially requiring manual specification of the clusters). But more likely it will require the user to separate the haplotypes in the input assemblies. I.e. split each phased input assembly into a maternal assembly and paternal assembly, then run Autocycler twice (once for maternal, once for paternal).



## Can Autocycler be used on mitochondrial/chloroplast genomes?

Yes! Since these genomes are circular and descended from bacterial genomes, they are well suited to an Autocycler assembly. I recommend first extracting just the mitochondrial/chloroplast reads from your long read set so you can produce input assemblies without the nuclear genome.



## Is Autocycler deterministic?

Yes, Autocycler itself is deterministic: for a given set of input assemblies and parameters, it will produce the same consensus assembly. However, not all assemblers are deterministic, so a full Autocycler assembly (including the generation of input assemblies) may differ from run to run.



## Does Autocycler rotate circular sequences to a consistent position?

No, unlike [Trycycler](https://github.com/rrwick/Trycycler), Autocycler does not rotate circular sequences to start at a particular gene (e.g. _dnaA_). I may add this feature in the future, but for now I recommend using [Dnaapler](https://github.com/gbouras13/dnaapler).



## How does Autocycler colour sequences in its graphs?

For some of the GFA files it creates, Autocycler adds colours to the segments using the `CL:z:` tag that [Bandage](https://github.com/rrwick/Bandage) can read:
* For the `3_bridged.gfa` graph, anchors are coloured green and bridges are coloured pink (the same scheme used by [Unicycler](https://github.com/rrwick/Unicycler).
* For the `4_merged.gfa` and `5_final.gfa` graphs, consentigs (sequences created by merging unitigs together) are coloured blue.
* For the final consensus graph made by [[Autocycler combine]], consentigs are again coloured blue, and anything else is a bright orange-red to indicate that the assembly is not complete.