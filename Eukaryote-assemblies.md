Autocycler was written with bacterial genomes in mind, but the underlying concepts (consensus assembly) would apply to eukaryote genomes too. So how well does it work in practice?

I tried Autocycler on a _Cryptosporidium_ genome – a single-celled eukaryote with a small 9 Mbp genome. Here is the resulting `consensus_assembly.gfa`:
<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/eukaryote/cryptosporidium-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/eukaryote/cryptosporidium.png" alt="Cryptosporidium Autocycler graph" width="90%"></picture></p>

Each of the eight chromosomes assembled very well, except for the ends where the repeats (e.g. telomeres) resulted in an unresolved hairball.