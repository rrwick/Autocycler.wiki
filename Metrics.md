


## Input assembly metrics

These metrics are created by [[Autocycler compress]] and can be found in `input_assemblies.yaml` (one file for each assembly):
* `input_assemblies_count`: the number of input assemblies used to build Autocycler's compacted De Bruijn graph (positive integer).
* `input_assemblies_total_contigs`: the total number of contigs in all input assemblies (positive integer).
* `input_assemblies_total_length`: the sum of the length of contigs in all input assemblies (positive integer).
* `input_assemblies_compressed_unitig_count`: the number of unitigs in Autocycler's compacted De Bruijn graph (positive integer).
* `input_assemblies_compressed_unitig_total_length`: the sum of the length of unitigs in Autocycler's compacted De Bruijn graph (positive integer).



## Clustering metrics

These metrics are created by [[Autocycler cluster]] and can be found in `clustering/clustering.yaml` (one file for each assembly):
* `pass_cluster_count`
* `fail_cluster_count`
* `pass_contig_count`
* `fail_contig_count`
* `pass_contig_fraction`
* `fail_contig_fraction`
* `cluster_balance_score`
* `cluster_tightness_score`
* `overall_clustering_score`



## Untrimmed cluster metrics

These metrics are created by [[Autocycler cluster]] and can be found in `clustering/qc*/cluster_*/1_untrimmed.yaml` (one file for each cluster):
* `untrimmed_cluster_size`
* `untrimmed_sequence_lengths`
* `untrimmed_sequence_length_mad`
* `untrimmed_cluster_distance`



## Trimmed cluster metrics

These metrics are created by [[Autocycler trim]] and can be found in `clustering/qc*/cluster_*/2_trimmed.yaml` (one file for each cluster):
* `trimmed_cluster_size`
* `trimmed_sequence_lengths`
* `trimmed_sequence_length_mad`



## Consensus assembly metrics

These metrics are created by [[Autocycler combine]] and can be found in `consensus_assembly.yaml` (one file for each assembly):
* `consensus_assembly_total_length`
* `consensus_assembly_total_unitigs`
* `consensus_assembly_fully_resolved`
* `consensus_assembly_clusters`


