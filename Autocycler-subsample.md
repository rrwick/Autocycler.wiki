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



## Examples

### Example 1

<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/read_subsets/subsets1-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/read_subsets/subsets1.png" alt="read subset example 1" width="60%"></picture></p>

A 150× depth read set represents a typical case for Autocycler: not spectacular but not bad either. Each resulting subsampled set is completely independent from a few others but has some shared reads with most other sets. For example, read set 1 has no overlap with sets 6, 7, and 8, but it does overlap somewhat with the other sets.



### Example 2

<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/read_subsets/subsets2-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/read_subsets/subsets2.png" alt="read subset example 2" width="60%"></picture></p>

Since we have lower input depth in this example, Autocycler has made the subset depth lower as well. Unfortunately, the subsets overlap more, and no two subsets are completely independent.



### Example 3

<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/read_subsets/subsets3-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/read_subsets/subsets3.png" alt="read subset example 3" width="60%"></picture></p>

This example shows a case with a delightfully deep input set, giving us an ideal result. The subsets are deeper than in the the previous two examples, which might help them to assemble better. And they are quite independent, with each subset only sharing some overlap with two others.
