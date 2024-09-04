## Usage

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