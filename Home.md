<p align="center"><picture><img src="https://github.com/rrwick/Autocycler/wiki/images/logo.png" alt="Autocycler logo" width="90%"></picture></p>



## The problem

Long-read sequencing and assembly have come a long way in recent years. Since bacterial genomes are relatively simple (not too large and not too many repeats), a completed assembly (one contig per replicon) is often possible when assembling long reads.

But even the best assemblers are not perfect! Common problems include:
* Failing to circularise sequences, either duplicating or omitting sequence at the start/end of a contig.
* Producing spurious contigs, e.g. assembling a repetitive part of the chromosome into a separate contig.
* Omitting entire replicons, e.g. failing to include a small plasmid.
* Creating medium-scale indel errors, e.g. deleting 50 bp from the genome.
* Creating large-scale misassemblies, e.g. a significant structural rearrangement.

So imagine that you've done long-read sequencing of a bacterial isolate and assembled the reads. The result _looks_ like a nice completed assembly (e.g. a big circular contig for the chromosome and a couple of smaller circular contigs for plasmids), but how can you be sure that it's free from the kinds of problems listed above?



## The solution

Autocycler addresses these issues by combining multiple alternative assemblies of the same genome (e.g. from different assemblers or different read subsets) into a high-confidence consensus assembly. It achieves this by compressing input assemblies into a compacted De Bruijn graph, clustering similar sequences, trimming overlaps and resolving ambiguities. The result is a long-read assembly you can trust!

Autocycler is designed to be both fully automated and human-guided. This means that unlike its predecessor [Trycycler](https://github.com/rrwick/Trycycler), Autocycler can be run without any human intervention, allowing it to be used on large numbers of genomes. But it still allows for manual examination and intervention when desired.



## Where to begin?

Are you new to Autocycler and interested in trying it out? If so, you'll first need to get it installed, so check out the [[Software requirements and installation]] page.

After that, I'd recommend that you look at the [[Illustrated pipeline overview]] and read the quick start pages. Autocycler can be run in a fully automated manner or with manual intervention.

Finally, I'd suggest that you practise using Autocycler on the provided [[demo dataset|Demo dataset]]. Happy assembling!
