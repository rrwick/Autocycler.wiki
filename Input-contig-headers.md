There are three ways that users can influence Autocycler's behaviour via the headers in input contigs: trusted status, cluster weight and consensus weight.


## Trusted

To label an input contig as trusted, include `Autocycler_trusted` (case insensitive) in its FASTA header. This influences [[Autocycler cluster]], ensuring that any cluster with a trusted contig will pass QC.

**Example 1**:
* 12 input assemblies were generated for Autocycler, each of which contains a bacterial chromosome. One of the 12 assemblies also contains a plasmid sequence.
* When Autocycler cluster is run, two clusters are made: one with the chromosome (12 sequences) and one with the plasmid (1 sequence).
* Normally, the plasmid cluster will fail QC (i.e. be put in the `clustering/qc_fail` directory) with this message: `failed QC: present in too few assemblies`. This is because the plasmid cluster only appears in 8.3% of the input assemblies which is below the 25% default threshold for `--min_assemblies` (read more [here](https://github.com/rrwick/Autocycler/wiki/Autocycler-cluster#cluster-qc)).
* However, if the plasmid contig is labelled as trusted (by adding `Autocycler_trusted` to its FASTA header), then the plasmid cluster will pass QC (i.e. be put in the `clustering/qc_pass` directory), ensuring that the plasmid is included in the final Autocycler consensus assembly.


**Example 2**:
* The sequenced bacterial genome contains a prophage, and during culture this has excised itself and produced a separate circular sequence.
* The input assemblies for Autocycler contain the bacterial chromosome (with the integrated prophage), and some of the assemblies also contain a separate circular contig containing just the phage sequence.
* Normally, the phage cluster will fail QC (i.e. be put in the `clustering/qc_fail` directory) with this message: `failed QC: contained within cluster 1`. This is because Autocycler can tell that the sequence in the phage cluster is a part of the sequence of the chromosome cluster.
* However, if the phage contig is labelled as trusted (by adding `Autocycler_trusted` to its FASTA header), then the phage cluster will pass QC (i.e. be put in the `clustering/qc_pass` directory), ensuring that the separate phage sequence is included in the final Autocycler consensus assembly.

Note that trusted contigs are still subject to the other processing that takes place in Autocycler, e.g. [[trimming|Autocycler trim]] and [[sequence resolution|Autocycler resolve]]. So labelling a contig as trusted does not mean it will be included verbatim in Autocycler's final assembly.



## Cluster weight

To adjust the weight given to a contig in [[Autocycler cluster]], include `Autocycler_cluster_weight=` (case insensitive) followed by an integer. For example, `Autocycler_cluster_weight=2`.



## Consensus weight

To adjust the weight given to a contig in [[Autocycler resolve]], include `Autocycler_consensus_weight=` (case insensitive) followed by an integer. For example, `Autocycler_consensus_weight=2`.