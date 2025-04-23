There are three ways that users can influence Autocycler's behaviour via the headers in input contigs: trusted status, cluster weight and consensus weight.


## Trusted

To label an input contig as trusted, include `Autocycler_trusted` (case insensitive) in its FASTA header. This influences [[Autocycler cluster]], ensuring that any cluster with a trusted contig will pass QC.

**Example 1**:
* 12 input assemblies were generated for Autocycler, each of which contains a bacterial chromosome. One of the 12 assemblies also contains a plasmid sequence.
* When Autocycler cluster is run, two clusters are made: one with the chromosome (12 sequences) and one with the plasmid (1 sequence).
* Normally, the plasmid cluster will fail QC (i.e. be put in the `clustering/qc_fail` directory) with this message: `failed QC: present in too few assemblies`. This is because the plasmid cluster only appears in 1/12 = 8.3% of the input assemblies which is below the 25% default threshold for `--min_assemblies` (read more [here](https://github.com/rrwick/Autocycler/wiki/Autocycler-cluster#cluster-qc)).
* However, if the plasmid contig is labelled as trusted (by adding `Autocycler_trusted` to its FASTA header), then the plasmid cluster will pass QC (i.e. be put in the `clustering/qc_pass` directory), ensuring that the plasmid is included in the final Autocycler consensus assembly.


**Example 2**:
* The sequenced bacterial genome contains a prophage, and during culture this has excised itself and produced a separate circular sequence.
* The input assemblies for Autocycler contain the bacterial chromosome (with the integrated prophage), and some of the assemblies also contain a separate circular contig containing just the phage sequence.
* Normally, the phage cluster will fail QC (i.e. be put in the `clustering/qc_fail` directory) with this message: `failed QC: contained within cluster 1`. This is because Autocycler can tell that the sequence in the phage cluster is a part of the sequence of the chromosome cluster.
* However, if the phage contig is labelled as trusted (by adding `Autocycler_trusted` to its FASTA header), then the phage cluster will pass QC (i.e. be put in the `clustering/qc_pass` directory), ensuring that the separate phage sequence is included in the final Autocycler consensus assembly.

Note that trusted contigs are still subject to the other processing that takes place in Autocycler, e.g. [[trimming|Autocycler trim]] and [[sequence resolution|Autocycler resolve]]. So labelling a contig as trusted does not mean it will be included verbatim in Autocycler's final assembly.



## Cluster weight

To adjust the weight given to a contig in [[Autocycler cluster]], include `Autocycler_cluster_weight=` (case insensitive) followed by an integer. For example, `Autocycler_cluster_weight=2`.

This cluster weight adjusts how Autocycler counts the number of assemblies per cluster. Giving input contigs an increased cluster count makes it more likely that a cluster will pass the `--min_assemblies` threshold, and therefore more likely that a cluster will pass QC.

Example:
* 12 input assemblies were generated for Autocycler, each of which contains a bacterial chromosome. Two of the 12 assemblies also contain a plasmid sequence.
* When Autocycler cluster is run, two clusters are made: one with the chromosome (12 sequences) and one with the plasmid (2 sequences).
* Normally, the plasmid cluster will fail QC (i.e. be put in the `clustering/qc_fail` directory) with this message: `failed QC: present in too few assemblies`. This is because the plasmid cluster only appears in 2/12 = 16.7% of the input assemblies which is below the 25% default threshold for `--min_assemblies` (read more [here](https://github.com/rrwick/Autocycler/wiki/Autocycler-cluster#cluster-qc)).
* However, if the two plasmid contigs were both given a cluster weight of 2 (by adding `Autocycler_cluster_weight=2` to their FASTA headers), then those assemblies will be counted twice during clustering. This will mean that Autocycler cluster will consider them to be in (2×2)/12 = 33.3% of the input assemblies, so the the plasmid cluster will pass QC (i.e. be put in the `clustering/qc_pass` directory).

My [full Autocycler pipeline](https://github.com/rrwick/Autocycler/tree/main/pipelines/Automated_Autocycler_Bash_script_by_Ryan_Wick) uses this feature – it adds a cluster weight of 2 to any circular contigs made by Plassembler. Plassembler can often assemble small contigs that other long-read assemblers will miss, so giving its contigs more cluster weight helps those plasmids to be included in the final Autocycler consensus assembly, even if they were missed by other assemblers.



## Consensus weight

To adjust the weight given to a contig in [[Autocycler resolve]], include `Autocycler_consensus_weight=` (case insensitive) followed by an integer. For example, `Autocycler_consensus_weight=2`.

Example:
* 12 input assemblies were generated for Autocycler.
* The genome contains a long homopolymer where the assemblies don't agree. Seven of the assemblies have `A`×13 and the other five assemblies have `A`x14.
* Normally, when Autocycler resolve is run, the consensus sequence will contain the most common sequence at each locus, so it will contain `A`x13 in this case (because 7 > 5).
* However, if any one of the `A`x14 input contigs was given a consensus weight of 4 (by adding Autocycler_consensus_weight=4 to its FASTA header), then the consensus sequence will contain `A`x14 (because 7 < 4 + 4).

My [full Autocycler pipeline](https://github.com/rrwick/Autocycler/tree/main/pipelines/Automated_Autocycler_Bash_script_by_Ryan_Wick) uses this feature – it adds a consensus weight of 2 to contigs from Flye and Canu, since those tools often have higher sequence accuracy than other long-read assemblers.