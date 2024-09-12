## Basics


## Example command

```bash
for c in autocycler/clustering/qc_pass/cluster_*; do
    autocycler resolve -c "$c"
done
```

Autocycler resolve is typically run on each of the QC-pass clusters, so the command above is in a Bash loop.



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


## Toy example

<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/toy_example/resolve-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/toy_example/resolve.png" alt="Autocycler resolve graphs" width="70%"></picture></p>