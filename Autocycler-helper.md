## Basics

Autocycler helper is a wrapper for various long-read assemblers, providing a consistent command-line interface and standardised outputs. It is an optional tool: not required for running Autocycler, but helpful for scripting and automation. By standardising how each assembler is invoked, it simplifies the process of [[generating input assemblies|Generating input assemblies]].

Autocycler helper replaces the Bash helper scripts used in Autocycler v0.4.0 and earlier. If you prefer to use those scripts (e.g. because they're easier to modify), you can find them in [this earlier commit](https://github.com/rrwick/Autocycler/tree/4815552adfc5540136dc313560d6f1e6d24a506f/scripts) from the Autocycler repository.

This is the only Autocycler subcommand that relies on external tools, making it somewhat fragile. It may fail to run if the assemblers it depends on are not the versions it was developed for. I will do my best to keep it compatible with current tool versions. As of February 2026, it works with the latest versions of all supported tools.



## Example commands

Each assembler is run in the same way:
```bash
autocycler helper canu --reads subsampled_reads/sample_01.fastq --out_prefix canu_01 --threads 16 --genome_size 5.5m
autocycler helper flye --reads subsampled_reads/sample_01.fastq --out_prefix flye_01 --threads 16 --genome_size 5.5m
autocycler helper raven --reads subsampled_reads/sample_01.fastq --out_prefix raven_01 --threads 16 --genome_size 5.5m
```

This allows a Bash loop over assemblers:
```bash
for assembler in canu flye metamdbg miniasm necat nextdenovo plassembler raven; do
    autocycler helper "$assembler" --reads subsampled_reads/sample_01.fastq --out_prefix "$assembler"_01 --threads 16 --genome_size 5.5m
done
```

Autocycler helper can also [[estimate genome size|Genome-size estimation]] via Raven:
```bash
autocycler helper genome_size --reads ont.fastq.gz --threads 16
```




## Full usage

```
Usage: autocycler helper [OPTIONS] --reads <READS>... <TASK>

Arguments:
  <TASK>  Task (required positional) [possible values: genome_size, canu, flye, hifiasm, ilesta, lja,
          metamdbg, miniasm, myloasm, necat, nextdenovo, plassembler, raven, redbean, shasta]

Options:
  -r, --reads <READS>...               Input long reads in FASTQ or uBAM format (required)
  -o, --out_prefix <OUT_PREFIX>        Output prefix (required for all tasks except genome_size)
  -g, --genome_size <GENOME_SIZE>      Estimated genome size (required for some tasks)
  -t, --threads <THREADS>              Number of CPU threads [default: 8]
  -d, --dir <DIR>                      Working directory [default: use a temporary directory]
      --read_type <READ_TYPE>          Read type [default: ont_r10] [possible values: ont_r9, ont_r10,
                                       pacbio_clr, pacbio_hifi]
      --min_depth_abs <MIN_DEPTH_ABS>  Exclude contigs with read depth less than this absolute value
      --min_depth_rel <MIN_DEPTH_REL>  Exclude contigs with read depth less than this fraction of the
                                       longest contig's depth
      --args <ARGS>...                 Additional arguments for the task
  -h, --help                           Print help
  -V, --version                        Print version
```



## Notes

* The `genome_size` task is unique: it produces no output files (therefore does not require `--out_prefix`) and prints a number to stdout.
* All assemblers produce a FASTA file named `<prefix>.fasta`. If available, GFA and log files are saved as `<prefix>.gfa` and `<prefix>.log`.
* The `--out_prefix` value can include directories, which will be created if they don't exist.
* If the input is BAM or multiple files, the reads are first converted to a temporary FASTQ file (in `$TMPDIR`) for the assembler to use. Read names must be unique in this case.
* By default, a temporary working directory is used and deleted when Autocycler helper finishes. If you provide `--dir`, it will be used instead and not deleted.
* Some assemblers require a genome size estimate to be provided via `--genome_size` (see table below). For assemblers that do not need a genome size estimate, this parameter will be ignored.
* Similarly, not all assemblers use `--read_type` (see table below), and it is ignored by those that don't.
* Assemblers that report per-contig read depth (see table below) support filtering with `--min_depth_abs` and `--min_depth_rel`. This is especially useful for metagenome assemblers like metaMDBG and Myloasm.
* All assemblers work with ONT R10 and PacBio HiFi reads. Some (Hifiasm, LJA, Myloasm and metaMDBG) may work poorly or not at all with ONT R9 or PacBio CLR reads due to their lower accuracy.
* Extra arguments can be passed via `--args`. E.g. `autocycler helper flye --args '-i 2 -m 1000' ...` For multi-command workflows, only the assembler receives them (e.g. miniasm but not minimap2 or Minipolish, NextDenovo but not NextPolish, wtdbg2 but not wtpoa-cns).
* For Canu assemblies, additional processing is applied: contigs labelled as 'bubble' or 'repeat' are removed, and circular contigs are trimmed to remove their start-end overlap.
* Plassembler is run using its long-read-only command (`plassembler long`), i.e. Autocycler helper cannot perform hybrid (short+long) Plassembler assemblies.
* Plassembler requires a database which can be in `$CONDA_PREFIX/plassembler_db` or set with `$PLASSEMBLER_DB`.
* Circular Plassembler contigs are randomly reoriented because Autocycler benefits when circular sequences have different starting points, unlike Plassembler which standardises them.
* Shasta is run using one of its haploid assembly configurations (chosen based on `--read_type`) and with a minimum read length of 5 kbp. Its FASTA file is made from its GFA, which provides per-contig depths. Circular contigs are trimmed to remove their start-end overlap.
* stderr is printed to the terminal. stdout is printed too, unless used for file output.
* Output files are overwritten if they already exist.
* If an assembler fails or produces an empty assembly, Autocycler helper will delete the empty FASTA file.

|      Task     |                                                 Assembly method                                                 |     Outputs     | Requires<br>`‑‑genome_size`? | Uses<br>`‑‑read_type`? | Per-contig<br>depths? |
|:-------------:|:---------------------------------------------------------------------------------------------------------------:|:---------------:|:----------------------------:|:----------------------:|:---------------------:|
| `genome_size` |                                    [Raven](https://github.com/lbcb-sci/raven)                                   |       none      |              n/a             |           no           |          n/a          |
|     `canu`    |                                      [Canu](https://github.com/marbl/canu)                                      |    FASTA, log   |              yes             |           yes          |          yes          |
|     `flye`    |                                   [Flye](https://github.com/mikolmogorov/Flye)                                  | FASTA, GFA, log |              no              |           yes          |          yes          |
|   `hifiasm`   |                                 [Hifiasm](https://github.com/chhylp123/hifiasm)                                 |    FASTA, GFA   |              no              |           yes          |          yes          |
|   `ilesta`    |                                     [Ilesta](https://github.com/yvlaere/Ilesta)                                 |    FASTA, GFA   |              no              |           yes          |           no          |
|     `lja`     |                                   [LJA](https://github.com/AntonBankevich/LJA)                                  | FASTA, GFA, log |              no              |           no           |           no          |
|   `metamdbg`  |                             [metaMDBG](https://github.com/GaetanBenoitDev/metaMDBG)                             |    FASTA, log   |              no              |           yes          |          yes          |
|   `miniasm`   |         [miniasm](https://github.com/lh3/miniasm)+<br>[Minipolish](https://github.com/rrwick/Minipolish)        |    FASTA, GFA   |              no              |           yes          |          yes          |
|   `myloasm`   |                               [Myloasm](https://github.com/bluenote-1577/myloasm)                               | FASTA, GFA, log |              no              |           yes          |          yes          |
|    `necat`    |                                  [NECAT](https://github.com/xiaochuanle/NECAT)                                  |      FASTA      |              yes             |           no           |           no          |
|  `nextdenovo` | [NextDenovo](https://github.com/Nextomics/NextDenovo)+<br>[NextPolish](https://github.com/Nextomics/NextPolish) |    FASTA, log   |              yes             |           yes          |           no          |
| `plassembler` |                             [Plassembler](https://github.com/gbouras13/plassembler)                             | FASTA, GFA, log |              no              |           yes          |           no          |
|    `raven`    |                                    [Raven](https://github.com/lbcb-sci/raven)                                   |    FASTA, GFA   |              no              |           no           |           no          |
|   `redbean`   |                            [wtdbg2+<br>wtpoa-cns](https://github.com/ruanjue/wtdbg2)                            |      FASTA      |              yes             |           yes          |           no          |
|    `shasta`   |                                [Shasta](https://github.com/paoloshasta/shasta)                                  | FASTA, GFA, log |              no              |           yes          |          yes          |
