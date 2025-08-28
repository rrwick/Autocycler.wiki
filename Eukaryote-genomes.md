Autocycler was written with bacterial genomes in mind, but the underlying concept of consensus assembly can also apply to eukaryote genomes.

I don't have much experience using Autocycler on eukaryote genomes, but here are some general thoughts/predictions:
* Autocycler expects its input assemblies to be complete, which for a eukaryote genome means T2T. If that's not possible, then Autocycler isn't appropriate.
* The ends of eukaryote chromosomes will probably not assemble well with Autocycler. This is because they are [[linear|Linear sequences]] and repetitive.
* If you're dealing with a diploid (or polyploid) genome, then Autocycler will likely produce a collapsed assembly (see [Heng Li's blog post](https://lh3.github.io/2021/04/17/concepts-in-phased-assemblies)) where the assembly switches between haplotypes. This is because the homologous sequences for each chromosome will likely be grouped together by [[Autocycler cluster]].
* If you want a haplotype-resolved assembly from Autocycler, you will need to sort input assemblies into consistent haplotypes yourself before giving them to Autocycler.

Overall, using Autocycler on a eukaryote genome may be possible, but you're venturing into uncharted territory! Manual intervention will most likely be required.


## Example small eukaryote genome

I tried Autocycler on a _Cryptosporidium_ genome – a single-celled eukaryote with a small 9 Mbp genome. Here is the resulting `consensus_assembly.gfa` graph:
<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/eukaryote/cryptosporidium-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/eukaryote/cryptosporidium.png" alt="Cryptosporidium Autocycler graph" width="80%"></picture></p>

In this case, Autocycler did an excellent job for most of the genome, but each chromosome ends in an unresolved hairball.
