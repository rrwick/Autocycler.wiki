## Basics

Autocycler gfa2fasta is a simple command to convert an Autocycler GFA file into FASTA format. It can be run after [[Autocycler clean]] or after [[Reorienting with Dnaapler]].

The sequence names in the output FASTA will match the segment names of the input GFA (typically a tig number). The header will also contain the sequence length and `circular=true` if the sequence is circular. For example:
```
>1 length=2885786 circular=true
```



## Example command

```bash
autocycler clean -i autocycler.gfa -o autocycler.fasta
```



## Full usage

```
Usage: autocycler gfa2fasta --in_gfa <IN_GFA> --out_fasta <OUT_FASTA>

Options:
  -i, --in_gfa <IN_GFA>        Input Autocycler GFA file (required)
  -o, --out_fasta <OUT_FASTA>  Output FASTA file (required)
  -h, --help                   Print help
  -V, --version                Print version
```
