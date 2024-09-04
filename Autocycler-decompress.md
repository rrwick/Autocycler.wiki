## Usage

```
Usage: autocycler decompress [OPTIONS] --in_gfa <IN_GFA>

Options:
  -i, --in_gfa <IN_GFA>      Autocycler GFA file (required)
  -o, --out_dir <OUT_DIR>    Directory where decompressed sequences will be saved (either -o or -f
                             is required)
  -f, --out_file <OUT_FILE>  FASTA file where decompressed sequences will be saved (either -o or -f
                             is required)
  -h, --help                 Print help
  -V, --version              Print version
```



## Caveats

* Case is _not_ preserved with `autocycler compress`, so reconstructing sequences with `autocycler decompress` will give all-uppercase sequences, even if the originals had lowercase bases.
* Autocycler cannot make use of any sequences smaller than the k-mer size (default 51). This means that if you have very small contigs in your assemblies, they will be ignored, and you will not be able to recover them with `autocycler decompress`.
* All contig header whitespace is converted to a single space and will therefore be restored that way when using `autocycler decompress`.
* When decompressing to a single file, the filename and contig name are concatenated. Any spaces in the filename are replaced with underscores (to prevent the truncation of the sequence name).
