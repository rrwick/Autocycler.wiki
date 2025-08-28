Autocycler was written with bacterial genomes in mind, but the underlying concepts (consensus assembly) would apply to eukaryote genomes too. So how well does it work in practice?

I don't have much experience in this domain, but here are some general thoughts/predictions:
* T2T input assemblies are necessary.
* The ends of chromosomes will not assemble well with Autocycler. This is because they are [[linear|Linear sequences]] and repetitive.
* If you're dealing with a diploid (or polyploid) genome, then Autocycler will likely produce a collapsed assembly (see [Heng Li's blog post](https://lh3.github.io/2021/04/17/concepts-in-phased-assemblies)) where the sequences switch between haplotypes. This is because the two (or more) homologous sequences for each chromosome will likely be grouped together by [[Autocycler cluster]].
* If you want a haplotype-resolved assembly from Autocycler, you will need to group input assemblies into consistent haplotypes yourself before giving them to Autocycler.

Overall, using Autocycler on a eukaryote genome may be possible, but you're venturing into uncharted territory! Manual intervention will most likely be required.


## Example small eukaryote genome

I tried Autocycler on a _Cryptosporidium_ genome – a single-celled eukaryote with a 9 Mbp genome. Here is the resulting `consensus_assembly.gfa` graph:
<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/eukaryote/cryptosporidium-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/eukaryote/cryptosporidium.png" alt="Cryptosporidium Autocycler graph" width="80%"></picture></p>

Repeats at the ends of each chromosome (e.g. telomeres) resulted in an unresolved hairball. However, the bulk of each chromosome assembled very well. So in this case, Autocycler did an excellent job for most of the genome, but it failed to handle chromosome ends.
