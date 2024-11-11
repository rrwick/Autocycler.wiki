## Basics

This step is performed on a per-cluster basis. It aims to resolve repeats and ambiguities in the cluster by following these steps:
* Identifying anchor unitigs: unitigs which occur exactly once in each of the cluster's contigs.
* Creating bridges: connections between anchor unitigs that follow the most common path.
* Applying bridges: first unique bridges (those with no conflicts) and then the most supported conflicting bridges.
* Merging linear sequences

Ideally, this will result in a single consensus unitig for the cluster.



## Example command

```bash
for c in autocycler/clustering/qc_pass/cluster_*; do
    autocycler resolve -c "$c"
done
```

Autocycler resolve is typically run on each of the QC-pass clusters, so the command above is in a Bash loop.

This command takes a cluster directory (represented by `"$c"` in the example) which must contain a `2_trimmed.gfa` file (created by the previous step, [[Autocycler trim]]). It will create `3_bridged.gfa`, `4_merged.gfa` and `5_final.gfa` files in the cluster directory.



## Full usage

```
Usage: autocycler resolve [OPTIONS] --cluster_dir <CLUSTER_DIR>

Options:
  -c, --cluster_dir <CLUSTER_DIR>  Autocycler directory (required)
      --verbose                    Enable verbose output
  -h, --help                       Print help
  -V, --version                    Print version
```


## Notes

* Examining the `4_merged.gfa` graph can reveal locations of structural heterogeneity in the genome – sites where input assemblies disagreed on the ordering of anchor unitigs.


## Toy example

(The toy example is introduced on the [[Autocycler compress page|Autocycler-compress#toy-example]].)

<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/toy_example/resolve-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/toy_example/resolve.png" alt="Autocycler resolve graphs" width="70%"></picture></p>