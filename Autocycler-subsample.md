## Basics

The Autocycler subsample command exists to turn a single long-read set into multiple subsets that can be used to [[generate input assemblies for Autocycler|Generating input assemblies]]. The overlap between read subsets is minimised which helps to maximise the independence of the assemblies.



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



## Implementation details

### Step 1: shuffling

The first thing Autocycler subsample does is randomly shuffle the reads. This is to account for any trends in the read set. For example, some Oxford Nanopore sequencing runs suffer from a drop in quality as the run progresses, so if your reads are in temporal order, the first _n_ reads could be better than the last _n_ reads. Randomly shuffling protects against this.



### Step 2: determining the subset depth

Autocycler subsample then decides what read depth each subset will be. This involves balancing two somewhat contradictory goals:
* Maximising the independence of the read subsets.
* Ensuring sufficient read depth in each subset for a good assembly.

These goals can be contradictory because higher subset read depths can help with assembly but decrease independence (due to more overlap between subsets). Conversely, lower subset read depths can make assembly harder but increase independence.

Autocycler subsample uses this function to find a read subset depth: <em>y</em> = <em>m</em> log<sub>2</sub>(4<em>x</em>/<em>m</em>)/2
* _x_ is the full read set depth, _y_ is the subsampled read depth and _m_ is the minimum subset read depth
* The deeper your input reads, the deeper your read subsets will be (but only with logarithmic growth).
* [Explore this function interactively on Desmos!](https://www.desmos.com/calculator/ueuqtfrebs)

In plain language, this function says that an input read set of 25× depth will result in subsets of 25× depth (i.e. they'll be the same as the input set). It then requires a quadrupling of the input depth to add another 25× to the subsets. So 100× input depth gives 50× subset depth, 400x input depth gives 75× subset depth, 1600× input depth gives 100× subset depth, etc. The `--min_read_depth` option lets you change the value of _m_.

I chose these values because 25× is a good lower bound (a read set of this depth might assemble well), 50× is a good target (all assemblers seem to work well in this range) and anything over 100× is unlikely to significantly improve assemblies.



### Step 3: assigning reads to subsets

Autocycler subsample uses the mean read length to calculate how many reads should go in each subset to achieve the target subset read depth. This means the different subsets won't have the exact same number of bases, but they will be close.

To maximise the independence of the subsets, the starting read index is offset by <em>r</em>/<em>c</em>, where _r_ is the read count and _c_ is the subset count. The value of _c_ is controlled by the `--count` option.



* Trying to balance two things:
  1. More independence between read sets
  2. Enough reads in each read set to get a good assembly
* Anything over ~100x is probably overkill, i.e. #2 doesn't improve much over 100x.
* Anything under ~25x will probably struggle to assemble well.
* Uses same formula as Trycycler subsample
* Note that the input FASTQ is read twice: first to get read stats and then again when writing the subsampled files. This means it must be a literal file, e.g. you can't use process substitution like `<(cat *.fastq.gz)`.



## Examples

In these examples, the shuffled input reads are shown as a bar at the top. The subsets are coloured bars, with their position indicating how much they overlap with each other. I used `--min_read_depth 35` and `--count 12` for each.

<br><br>

<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/read_subsets/subsets1-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/read_subsets/subsets1.png" alt="read subset example 1" width="60%"></picture></p>

A 150× depth read set represents a typical case for Autocycler: not spectacular but not bad either. Each resulting subsampled set is completely independent from a few others but has some shared reads with most other sets. For example, read set 1 has no overlap with sets 6, 7, and 8, but it does overlap somewhat with the other sets.

<br><br>

<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/read_subsets/subsets2-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/read_subsets/subsets2.png" alt="read subset example 2" width="60%"></picture></p>

Since we have lower input depth in this example, Autocycler has made the subset depth lower as well. Unfortunately, the subsets overlap more, and no two subsets are completely independent.

<br><br>

<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/read_subsets/subsets3-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/read_subsets/subsets3.png" alt="read subset example 3" width="60%"></picture></p>

This example shows a case with a delightfully deep input set, giving us an ideal result. The subsets are deeper than in the the previous two examples, which might help them to assemble better. And they are quite independent, with each subset only sharing some overlap with two others.
