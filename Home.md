<p align="center"><picture><img src="https://github.com/rrwick/Autocycler/wiki/images/logo.png" alt="Autocycler logo" width="90%"></picture></p>



## The problem

Long-read sequencing and assembly have come a long way in recent years. Since bacterial genomes are relatively simple (small, haploid and not too repetitive), a complete assembly (one contig per replicon) is often possible when assembling long reads.

But even the best assemblers are not perfect! Common problems include:
* Failing to cleanly circularise sequences, e.g. duplicating or omitting sequence at the start/end of a contig.
* Omitting pieces of the genome, e.g. failing to include a small plasmid.
* Producing spurious contigs, e.g. assembling a repetitive part of the chromosome into a separate contig.
* Fragmentation, e.g. assembling a single chromosome into two contigs.
* Creating medium-scale indel errors, e.g. deleting 50 bp from the genome.
* Creating large-scale misassemblies, e.g. a significant structural rearrangement.

So how can you be sure that your long-read bacterial assemblies are free from the problems listed above?



## The solution

Autocycler addresses these issues by combining multiple alternative assemblies of the same genome (e.g. from different assemblers and/or different read subsets) into a high-confidence consensus assembly. It achieves this by compressing input assemblies into a compacted De Bruijn graph, clustering similar sequences, trimming overlaps and resolving ambiguities. The result is a long-read assembly you can trust!

Autocycler is designed to be both fully automated and human-guided. This means that unlike its predecessor [Trycycler](https://github.com/rrwick/Trycycler), Autocycler can be run without any human intervention, allowing it to be used on large numbers of genomes. But it still allows for manual examination and intervention when desired.



## An important requirement

Autocycler aims to produce _complete_ assemblies, where each piece of the genome is assembled into one sequence. It therefore requires that at least most (ideally all) of the input assemblies are complete. If complete input assemblies of a genome are not possible, then Autocycler is not appropriate. The most common reason for this is if the genome contains a repeat longer than the read length.



## Where to begin?

If you're new to Autocycler, follow these steps to get started:
* __Install Autocycler__: see the [[Software requirements and installation]] page.
* __Learn the basics__: check out the [[Illustrated pipeline overview]] and quick start pages.
* __Try the demo__: practise using Autocycler on the provided [[demo dataset|Demo dataset]].
* __Ask an LLM__: [Autocycler GPT](https://chatgpt.com/g/g-6994dd5671108191beb90f059ea59b2f-autocycler-gpt) is ChatGPT-based chatbot pre-loaded with Autocycler's documentation and issue threads.

Happy assembling!



## Citation

If you use Autocycler in your research, please cite the following paper:<br>
[Wick RR, Howden BP, Stinear TP (2025). Autocycler: long-read consensus assembly for bacterial genomes. _Bioinformatics_. doi:10.1093/bioinformatics/btaf474.](https://doi.org/10.1093/bioinformatics/btaf474)