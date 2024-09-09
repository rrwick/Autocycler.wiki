## Basics

The `autocycler compress` command uses your input assemblies to build a compacted De Bruijn graph (a.k.a. a unitig graph). This serves a few purposes. First, since the input assemblies are all quite similar (they are alternative assemblies of the same genome), the graph structure compresses them down into a much smaller file. Second, the graph remembers the path of each input sequence, which means that the input assemblies can be fully recovered from this graph (see [[Autocycler decompress]]. And more importantly for Autocycler, the graph structure provides a convenient way to manipulate the sequences in later steps, e.g. trimming overlap with [[Autocycler trim]] or building a consensus with [[Autocycler resolve]].



## Usage

```
Usage: autocycler compress [OPTIONS] --assemblies_dir <ASSEMBLIES_DIR> --autocycler_dir <AUTOCYCLER_DIR>

Options:
  -i, --assemblies_dir <ASSEMBLIES_DIR>  Directory containing input assemblies (required)
  -a, --autocycler_dir <AUTOCYCLER_DIR>  Autocycler directory to be created (required)
      --kmer <KMER>                      K-mer size for De Bruijn graph [default: 51]
  -t, --threads <THREADS>                Number of CPU threads [default: 8]
  -h, --help                             Print help
  -V, --version                          Print version
```



## Notes

* While different _k_-mer sizes will produce different unitig graphs, the final result of Autocycler is not sensitive to this parameter, so there is usually no need to change it from the default value.



## Example

To create a toy example for these documentation pages, I will use the following sequences: [`a.fasta`](https://github.com/rrwick/Autocycler/wiki/files/a.fasta), [`b.fasta`](https://github.com/rrwick/Autocycler/wiki/files/b.fasta), [`c.fasta`](https://github.com/rrwick/Autocycler/wiki/files/c.fasta) and [`d.fasta`](https://github.com/rrwick/Autocycler/wiki/files/d.fasta). These are alternative assemblies of a toy genome, where the [true genome](https://github.com/rrwick/Autocycler/wiki/files/truth.fasta) has two circular sequences: 300 bp and 100 bp.

Running `autocycler compress` on all four input assemblies produces a unitig graph:
<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/toy_example/compress-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/toy_example/compress.png" alt="autocycler compress" width="100%"></picture></p>

Note that since these toy sequences are unrealistically small, I had to reduce the _k_-mer size to 13-bp: `--kmer 13`.

The unitig graph contains structures for two main reasons. First, repeats collapse together, similar to what occurs in a short-read genome assembly. This is because most genomes will contain repeats longer than the _k_-mer sized used to build the graph, and these repeats will be resolved in a [[later step|Autocycler resolve]]. The second reason for graph structure is the fact that the input assemblies are not exactly the same, and their differences creates bubbles.
<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/toy_example/features-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/toy_example/features.png" alt="unitig graph features" width="57%"></picture></p>

Each of the eight input sequences follows a path (saved as a path line in the [GFA file](https://gfa-spec.github.io/GFA-spec/GFA1.html)) through this graph:
<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/toy_example/paths-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/toy_example/paths.png" alt="input sequences paths" width="75%"></picture></p>

None of the four input assemblies are exactly correct, each containing some errors:
* __`a.fasta`__
  * contains a 6-bp deletion in `a1`
  * contains an 18-bp inversion in `a1`
  * contains a 1-bp insertion in `a2`
* __`b.fasta`__
  * both `b1` and `b2` failed to circularise cleanly (contain excess sequence creating start-end overlaps)
  * contains a 1-bp substitution in `b2`
* __`c.fasta`__
  * contains two close 1-bp substitutions in `c1`
  * is missing the smaller sequence in the genome
* __`d.fasta`__
  * both `d1` and `d2` failed to circularise cleanly (missing sequence creating start-end gaps)
  * contains a 1-bp substitution in `d1`
  * contains an additional erroneous contig