## Basics



## Example command

```bash
autocycler subsample --reads ont.fastq --out_dir subsampled_reads --genome_size 5.5m
```



## Full usage

```
Usage: autocycler subsample [OPTIONS] --reads <READS> --out_dir <OUT_DIR> --genome_size <GENOME_SIZE>

Options:
  -r, --reads <READS>                    Input long reads in FASTQ format (required)
  -o, --out_dir <OUT_DIR>                Output directory (required)
  -g, --genome_size <GENOME_SIZE>        Estimated genome size (required)
  -c, --count <COUNT>                    Number of subsampled read sets to output [default: 24]
  -d, --min_read_depth <MIN_READ_DEPTH>  Minimum allowed read depth [default: 25.0]
  -s, --seed <SEED>                      Seed for random number generator [default: 0]
  -h, --help                             Print help
  -V, --version                          Print version
```



## Notes

* Trying to balance two things:
  1. More independence between read sets
  2. Enough reads in each read set to get a good assembly
* Anything over ~100x is probably overkill, i.e. #2 doesn't improve much over 100x.
* Anything under ~25x will probably struggle to assemble well.
* Uses same formula as Trycycler subsample
* Note that the input FASTQ is read twice: first to get read stats and then again when writing the subsampled files. This means it must be a literal file, e.g. you can't use process substitution like `<(cat *.fastq.gz)`.

