## Basics



## Usage

```
Usage: autocycler cluster [OPTIONS] --autocycler_dir <AUTOCYCLER_DIR>

Options:
  -a, --autocycler_dir <AUTOCYCLER_DIR>
          Autocycler directory containing input_assemblies.gfa file (required)
      --cutoff <CUTOFF>
          cutoff distance threshold for hierarchical clustering [default: 0.2]
      --min_assemblies <MIN_ASSEMBLIES>
          exclude clusters with fewer than this many assemblies [default: automatic]
      --manual <MANUAL>
          manually define clusters using tree node numbers [default: automatic]
  -h, --help
          Print help
  -V, --version
          Print version
```


## Notes

* Distance matrix is asymmetric
  * Allows for telling if one sequence is contained in another
* Clusters are first defined using a threshold on the UPGMA tree.
* Then are iteratively refined: try splitting each cluster, see if the score improves.
  * Balance score
  * Tightness score
    * https://www.desmos.com/calculator/jfplrrjeyu
* Two basic types of refinement:
  * A cluster can be split into two when it really should be two separate QC-pass clusters. E.g. when there are two very similar plasmids in the genome (similar enough to be grouped together in the initial threshold-based clustering).
  * An outlier can be removed from a cluster to improve its tightness.
* `--min_assemblies` is automatically set with the following logic:
  * If there is just 1 input assembly (weird) then it's set to one.
  * Otherwise, it is one-quarter of the assembly count (rounded) but no less than 2.



## Toy example

<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/toy_example/cluster-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/toy_example/cluster.png" alt="autocycler cluster" width="50%"></picture></p>