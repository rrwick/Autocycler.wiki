## Usage

```
Usage: autocycler cluster [OPTIONS] --autocycler_dir <AUTOCYCLER_DIR>

Options:
  -a, --autocycler_dir <AUTOCYCLER_DIR>  Autocycler directory containing input_assemblies.gfa file (required)
      --cutoff <CUTOFF>                  cutoff distance threshold for hierarchical clustering [default: 0.2]
      --min_assemblies <MIN_ASSEMBLIES>  exclude clusters with fewer than this many assemblies [default:
                                         automatic]
      --manual <MANUAL>                  manually define clusters using tree node numbers [default: automatic]
  -h, --help                             Print help
  -V, --version                          Print version
```