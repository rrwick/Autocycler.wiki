Autocycler was written with bacterial genomes in mind, but the underlying concept of consensus assembly can also apply to eukaryote genomes.

I don't have much experience using Autocycler on eukaryote genomes, but here are some general thoughts/predictions:
* Autocycler expects its input assemblies to be complete, which for a eukaryote genome means telomere-to-telomere (T2T). If that's not possible, then Autocycler isn't appropriate.
* The ends of eukaryote chromosomes will probably not assemble well with Autocycler. This is because they are [[linear|Linear sequences]] and repetitive.
* If you're working with a diploid (or polyploid) genome, then Autocycler will likely produce a collapsed assembly where the assembly switches between haplotypes (see [Heng Li's blog post](https://lh3.github.io/2021/04/17/concepts-in-phased-assemblies)). This is because the homologous sequences for each chromosome will likely be grouped together by [[Autocycler cluster]].
* If you want a haplotype-resolved assembly from Autocycler, you will need to sort input assemblies into consistent haplotypes and run them through Autocycler separately.

Overall, if you're assembling a small haploid eukaryote genome, then Autocycler might do well (except for chromosome ends, see the example below). But if you're assembling a large and/or diploid eukaryote genome, then you're venturing into uncharted territory! Manual intervention and experimentation will likely be required.


## Example small eukaryote genome

I tried Autocycler on _Cryptosporidium_ – a single-celled eukaryote with a small 9 Mbp genome. Here is the resulting `consensus_assembly.gfa` graph:
<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/eukaryote/cryptosporidium-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/eukaryote/cryptosporidium.png" alt="Cryptosporidium Autocycler graph" width="80%"></picture></p>

Autocycler worked well for most of the genome, producing a long contig for each of the eight chromosomes. However, each chromosome ends in an unresolved hairball due to the repetitive telomeres.