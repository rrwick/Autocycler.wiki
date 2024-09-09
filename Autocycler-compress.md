## Basics

The `autocycler compress` command uses your input assemblies to build a compacted De Bruijn graph. This serves a few purposes. First, since the input assemblies are all quite similar (they are alternative assemblies of the same genome), the graph structure compresses them down into a much smaller file. Second, the graph remembers the path of each input sequence, which means that the input assemblies can be fully recovered from this graph (see [[Autocycler decompress]]. And more importantly for Autocycler, the graph structure provides a convenient way to manipulate the sequences in later steps, e.g. trimming overlap with [[Autocycler trim]] or building a consensus with [[Autocycler resolve]].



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



## Example

For a toy example, I will use the following sequences:
<details>
<summary><b>a.fasta</b></summary>
<figure>
<pre>
<code>>a_1
TCCCTTATCGCTTCCGGAAAATGACTTACTCAATCTGCAGAACTGTGACCTGTGTTCTGGAATCTCACGTGGGAAATAGTAAAGGAATATGATTAACCGATGTATAAGTTTTTCCTCTGTAAACATTACCTGCCAAGACCCAGATATGATTAACCGATCCCTTGCAATTGAGCGACCAAGGACTCCACTAACAACTTTGCTTGCACTAAACTAAGCCTTGGTTGTACTATAACATCAAAGTCTGACAATGATACGGCGTACCTCGCCTTATTATGAAGAGATATGATTAACCGA
>a_2
GCAGTTCAATCCAATAAATACCAGTACACGTTGGATGAAGCTAACTCCGCTCAATACGAGGCTTTGAGCACATTCGTAACTTGCACTAAACTAAGTAGGCG</code>
</pre>
</figure>
</details>

<details>
<summary><b>b.fasta</b></summary>
<figure>
<pre>
<code>>b_1
TGCAAGCAAAGTTGTTAGTGGAGTCCTTGGTCGCTCAATTGCAAGGGATCGGTTAATCATATCTGGGTCTTGGCAGGTAATGTTTACAGAGGAAAAACTTATACATCGGTTAATCATATTCCTTTACTATTTCCCACGTGAGATTCCAGAACACAGGTCACAGTTCTGCGTCCGCAGATTGAGTAAGTCATTTTCCGGAAGCGATAAGGGATCGGTTAATCATATCTCTTCATAATAAGGCGAGGTACGCCGTATCATTGTCATACTATAACATCAAAGTCCAACCAAGGCTTAGTTTAGTGCAAGCAAAGTTGTTAGTGGAGTCCTTGGTC
>b_2
TGCTCAAAGCCTCGTATTGAGAGGAGTTAGCTTCACCAACGTGTACTGGTATTTATTGGATTGAACTGCCGCCTACTTAGTTTAGTGCAAGTTACGAATGTGCTCAAAGCCTCGTATTGAGCGGAGTTAGCTTCACCAACGTGTACTGGTATTTATTGGATTGAACTGCCGCCTACTT</code>
</pre>
</figure>
</details>

## Notes
