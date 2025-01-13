## Basics


Autocycler clean allows users to manually delete sequences from a final consensus assembly created by [[Autocycler combine]]. This is typically done when the consensus assembly is not fully resolved (one or more clusters contain multiple tigs), which often occurs for [[linear sequences]], where the ends can be inconsistent between input contigs.





## Example command

```bash
autocycler clean -i autocycler_out/consensus_assembly.gfa -o cleaned_assembly.gfa -r 7,8
```


## Full usage

```
Usage: autocycler clean [OPTIONS] --in_gfa <IN_GFA> --out_gfa <OUT_GFA>

Options:
  -i, --in_gfa <IN_GFA>    Autocycler GFA file (required)
  -o, --out_gfa <OUT_GFA>  Output GFA file (required)
  -r, --remove <REMOVE>    Tig numbers to remove from the input graph
  -h, --help               Print help
  -V, --version            Print version
```



## Notes

* The output GFA created by Autocycler clean is also a valid input. This means that you can clean in multiple stages, using the output of one round of cleaning as the input for the next.
