## Basics

Autocycler dotplot generates pairwise [dot plots](https://en.wikipedia.org/wiki/Dot_plot_(bioinformatics)) for input sequences. This can help to illuminate the differences between sequences and potential structural errors.

Within an Autocycler assembly, the most common way to run Autocycler dotplot is before/after trimming a cluster's sequences with [[Autocycler trim]], allowing the user to subjectively judge whether the trimming was successful. However, Autocycler dotplot can also be run outside of an Autocycler assembly – just give it a FASTA file or directory of FASTA files as input, and it will produce all pairwise dot plots.



## Example commands

Create pairwise dot plots for all sequences in an Autocycler cluster, before and after trimming:
```bash
autocycler dotplot -i qc_pass/cluster_002/1_untrimmed.gfa -o qc_pass/cluster_002/1_untrimmed.png
autocycler dotplot -i qc_pass/cluster_002/2_trimmed.gfa -o qc_pass/cluster_002/2_trimmed.png
```

Create pairwise dot plots for all sequences in a FASTA file:
```bash
autocycler dotplot -i sequences.fasta -o doplots.png
```



## Full usage

```
Usage: autocycler dotplot [OPTIONS] --input <INPUT> --out_png <OUT_PNG>

Options:
  -i, --input <INPUT>      Input Autocycler GFA file, FASTA file or directory (required)
  -o, --out_png <OUT_PNG>  File path where dot plot PNG will be saved (required)
      --res <RES>          Size (in pixels) of dot plot image [default: 2000]
      --kmer <KMER>        K-mer size to use in dot plot [default: 32]
  -h, --help               Print help
  -V, --version            Print version
```



## Notes

* Blue for same-strand matches, red for opposite-strand matches.
* Performance scales with sequence length (n) and sequence number (n^2).
* While Autocycler dotplot can be run on large replicons (e.g. a bacterial chromosome), it can be slow, especially if there are many sequences.
* Text size is scaled to fit in the margins. This means that having too many sequences or very short sequences can be a problem, as it will cause the text size to be very small.



## Example 1: circular plasmid



## Example 2: linear plasmid



## Example 3: plasmid with repeats

