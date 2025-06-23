## Basics

Autocycler helper is a wrapper for various long-read assemblers, providing a consistent command-line interface and standardised outputs. It simplifies scripting and automation by standardising how each assembler is invoked, making it easier to [[generate input assemblies|Generating input assemblies]] for Autocycler. It replaces the helper Bash scripts that were part of Autocycle v0.4.0 and earlier.




## Example commands

Each assembler is run the same way:
```bash
autocycler helper canu --reads subsampled_reads/sample_01.fastq --out_prefix canu_01 --threads 16 --genome_size 5.5m
autocycler helper flye --reads subsampled_reads/sample_01.fastq --out_prefix flye_01 --threads 16 --genome_size 5.5m
autocycler helper raven --reads subsampled_reads/sample_01.fastq --out_prefix raven_01 --threads 16 --genome_size 5.5m
```

This allows assemblers to be called in a Bash loop:
```bash
for assembler in canu flye metamdbg miniasm necat nextdenovo plassembler raven; do
    autocycler helper "$assembler" --reads subsampled_reads/sample_01.fastq --out_prefix "$assembler"_01 --threads 16 --genome_size 5.5m
done

```

Autocycler helper can also do [[genome-size estimation]] via Raven  – the size will be printed to stdout:
```bash
autocycler helper genome_size --reads subsampled_reads/sample_01.fastq --threads 16
```




## Full usage

```
Usage: autocycler helper [OPTIONS] --reads <READS> <TASK>

Arguments:
  <TASK>  Task (required positional) [possible values: genome_size, canu, flye, lja, metamdbg, miniasm,
          myloasm, necat, nextdenovo, plassembler, raven, redbean]

Options:
  -r, --reads <READS>                  Input long reads in FASTQ format (required)
  -o, --out_prefix <OUT_PREFIX>        Output prefix (required for all tasks except genome_size)
  -g, --genome_size <GENOME_SIZE>      Estimated genome size (required for some tasks)
  -t, --threads <THREADS>              Number of CPU threads [default: 8]
  -d, --dir <DIR>                      Working directory [default: use a temporary directory]
      --read_type <READ_TYPE>          Read type [default: ont_r10] [possible values: ont_r9, ont_r10,
                                       pacbio_clr, pacbio_hifi]
      --min_depth_abs <MIN_DEPTH_ABS>  Exclude contigs with a depth below this value
      --min_depth_rel <MIN_DEPTH_REL>  Exclude contigs with a depth below this fraction of the longet
                                       contig's depth
      --args <ARGS>...                 Additional arguments for the task
  -h, --help                           Print help
  -V, --version                        Print version
```



## Notes

* The `genome_size` task is unique: it produces no output files (therefore does not require `--out_prefix`) and prints a number to stdout. All other tasks run an assembler and produce at least one output file.
* All assemblers produce a FASTA output, which will be saved as `<prefix>.fasta`. The output prefix can contain directories, which will be made if needed. If an assembler produces an assembly graph and/or log file, those will be saved as `<prefix>.gfa` and `<prefix>.log`.
* By default, each assembly will use a temporary directory that is deleted when Autocycler helper finishes, with only final files (FASTA, GFA and log) copied out. If you specify a directory with `--dir`, then the assembly will use that directory and it will not be deleted.
* This is the only subcommand of Autocycler which relies on calling external tools, making it somewhat fragile. I.e. it may fail to run if the assemblers it depends on are not the versions it was developed for. I will do my best to keep it up to date with the current version of all its dependent assemblers.
* Not all assemblers require `--genome_size` (see notes below). For assemblers that do not need a genome size estimate, this parameter will be ignored.
* Similarly, not all assemblers can make use of `--read_type`, and this parameter will be ignored for assemblers that do not use this information.
* For assemblers that report per-contig read depth, the `--min_depth_abs` and `--min_depth_rel` options can be used to filter out low-depth contigs. This is especially useful for metagenome assemblers (metaMDBG and Myloasm) which are more likely to include low-depth contigs in their assemblies.
* Additional arguments can be passed to assemblers using the `--args` option. E.g. `autocycler helper flye --args '-i 2 -m 1000' ...` For assemblers where there are multiple commands, this only applies to one of the commands (see notes below).
* The stderr of each assembler is redirected to the terminal, so it can be seen as if the tool was run directly. This also applies to stdout except for when the tool uses stdout for its assembly.
* When re-run with the same value for `--out_prefix`, Autocycler helper will overwrite existing output files.
* If an assembly fails or produces an empty result, Autocycler helper will not create a FASTA output file (as opposed to creating an empty FASTA file).



## Task-specific notes

### `genome_size`

* Runs a [Raven](https://github.com/lbcb-sci/raven) assembly, then prints the number of bases to stdout.
* Unlike the other tasks, `genome_size` does not produce any output files and therefore does not require `--out_prefix`.


### `canu`

* Runs a [Canu](https://github.com/marbl/canu) assembly.
* Required CLI commands: `canu`
* Output: `<prefix>.fasta`, `<prefix>.log`
* Requires `--genome_size`.
* Has per-contig depths, so will work with `--min_depth_abs` and `--min_depth_rel`.
* Uses different input flag for different read types: ONT R9 or ONT R10 → `-nanopore`, PacBio CLR → `-pacbio`, PacBio HiFi → `-pacbio-hifi`


### `flye`

* Runs a [Flye](https://github.com/mikolmogorov/Flye) assembly.
* Required CLI commands: `flye`
* Output: `<prefix>.fasta`, `<prefix>.gfa`, `<prefix>.log`
* Has per-contig depths, so will work with `--min_depth_abs` and `--min_depth_rel`.
* Uses different input flag for different read types: ONT R9 → `--nano-raw`, ONT R10 → `--nano-hq`, PacBio CLR → `--pacbio-raw`, PacBio HiFi → `--pacbio-hifi`


### `lja`

* Runs an [LJA](https://github.com/AntonBankevich/LJA) assembly.
* Required CLI commands: `lja`
* Output: `<prefix>.fasta`, `<prefix>.gfa`, `<prefix>.log`
* Does not have per-contig depths, so `--min_depth_abs` and `--min_depth_rel` will have no effect.
* Uses the same command for all read types, so `--read_type` will have no effect.
* While advertised as an assembler for PacBio HiFi reads, LJA may also work for high-quality ONT reads (R10 with sup basecalling).
* Unlikely to work well (or at all) for PacBio CLR or ONT R9 reads.


### `metamdbg`

* Runs a [metaMDBG](github.com/GaetanBenoitDev/metaMDBG) assembly.
* Required CLI commands: `metaMDBG`
* Output: `<prefix>.fasta`, `<prefix>.gfa`, `<prefix>.log`
* Has per-contig depths, so will work with `--min_depth_abs` and `--min_depth_rel`. Since metaMDBG is a metagenome assembler, it is prone to including low-depth contig, so using a depth filter (e.g. `--min_depth_rel 0.1` is recommended for isolate genomes.
* Uses different input flag for different read types: ONT R9, ONT R10 or PacBio CLR → `--in-ont`, PacBio HiFi → `--in-hifi`
* Unlikely to work well (or at all) for PacBio CLR or ONT R9 reads.


### `miniasm`

* Runs a [miniasm](https://github.com/lh3/miniasm) assembly followed by [Minipolish](github.com/rrwick/Minipolish) polishing.
* Required CLI commands: `miniasm`, `minipolish`, `minimap2`, `racon`
* Output: `<prefix>.fasta`, `<prefix>.gfa`, `<prefix>.log`
* Has per-contig depths, so will work with `--min_depth_abs` and `--min_depth_rel`.
* Uses different all-vs-all minimap2 settings for different read types: ONT R9 → `-x ava-ont`, ONT R10 → `-k19 -Xw7 -e0 -m100`, PacBio CLR → `-x ava-pb`, PacBio HiFi → `-k23 -Xw11 -e0 -m100`. Minimap2 does not have all-vs-all presets for ONT R10 or PacBio HiFi reads, so those settings were gotten from some experimentation and some guesswork.
* Uses different read-to-reference minimap2 settings for different read types: ONT R9 → `-x map-ont`, ONT R10 → `-x lr:hq`, PacBio CLR → `-x map-pb`, PacBio HiFi → `-x map-hifi`.
* Requires Minipolish v0.2.0 (or later).
* The `--args` option applies only to `miniasm`, i.e. it's not possible to pass extra arguments to Minipolish.


### `myloasm`

* Runs a [Myloasm](https://github.com/bluenote-1577/myloasm) assembly.
* Required CLI commands: `myloasm`
* Output: `<prefix>.fasta`, `<prefix>.gfa`, `<prefix>.log`
* Has per-contig depths, so will work with `--min_depth_abs` and `--min_depth_rel`.
* Uses the `--nano-r10` flag for ONT R10 reads and the `--hifi` flag for PacBio HiFi reads.
* Unlikely to work well (or at all) for PacBio CLR or ONT R9 reads.


### `necat`

* Runs a [NECAT](https://github.com/xiaochuanle/NECAT) assembly.
* Required CLI commands: `necat` or `necat.pl`
* Output: `<prefix>.fasta`
* Does not have per-contig depths, so `--min_depth_abs` and `--min_depth_rel` will have no effect.
* Uses the same config for all read types, so `--read_type` will have no effect.


### `nextdenovo`

* Runs a [NextDenovo](https://github.com/Nextomics/NextDenovo) assembly followed by [NextPolish](https://github.com/Nextomics/NextPolish) polishing.
* Required CLI commands: `nextDenovo`, `nextPolish`
* Output: `<prefix>.fasta`, `<prefix>.log`
* Does not have per-contig depths, so `--min_depth_abs` and `--min_depth_rel` will have no effect.


### `plassembler`

* Runs a plasmid-only [Plassembler](https://github.com/gbouras13/plassembler) assembly.
* Required CLI commands: `plassembler`
* Output: `<prefix>.fasta`, `<prefix>.gfa`, `<prefix>.log`
* Does not have per-contig depths, so `--min_depth_abs` and `--min_depth_rel` will have no effect.


### `raven`

* Runs a [Raven](https://github.com/lbcb-sci/raven) assembly.
* Required CLI commands: `raven`
* Output: `<prefix>.fasta`, `<prefix>.gfa`
* Does not have per-contig depths, so `--min_depth_abs` and `--min_depth_rel` will have no effect.


### `redbean`

* Runs a [Redbean](https://github.com/ruanjue/wtdbg2) (a.k.a. wtdbg2) assembly.
* Required CLI commands: `wtdbg2`, `wtpoa-cns`
* Output: `<prefix>.fasta`
* Does not have per-contig depths, so `--min_depth_abs` and `--min_depth_rel` will have no effect.




|      Task     |      Assembly method      |     Outputs     | Requires<br>`‑‑genome_size`? | Uses<br>`‑‑read_type`? | Provides<br>per-contig<br>depths? | Notes                                                                                                                                                                                                                                                                                                                                                                              |
|:-------------:|:-------------------------:|:---------------:|:----------------------------:|:----------------------:|:---------------------------------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `genome_size` |           Raven           |       none      |              n/a             |           no           |                n/a                | Prints a genome size estimate to stdout.                                                                                                                                                                                                                                                                                                                                           |
|     `canu`    |            Canu           |    FASTA, log   |              yes             |           yes          |                yes                | Any contigs which Canu has labelled as a repeat or bubble are excluded. Start-end overlaps in circular contigs are trimmed according to the coordinates in the contig header.                                                                                                                                                                                                      |
|     `flye`    |            Flye           | FASTA, GFA, log |              no              |           yes          |                yes                |                                                                                                                                                                                                                                                                                                                                                                                    |
|     `lja`     |            LJA            | FASTA, GFA, log |              no              |           no           |                 no                | While LJA is advertised as an assembler for PacBio HiFi reads, it may also work for high-quality ONT reads (R10 with sup basecalling). Unlikely to work well (or at all) for PacBio CLR or ONT R9 reads.                                                                                                                                                                           |
|   `metamdbg`  |          metaMDBG         |    FASTA, log   |              no              |           yes          |                yes                | Unlikely to work well (or at all) for PacBio CLR or ONT R9 reads.                                                                                                                                                                                                                                                                                                                  |
|   `miniasm`   |   miniasm+<br>Minipolish  |    FASTA, GFA   |              no              |           yes          |                yes                | The `--args` option applies only to `miniasm`.                                                                                                                                                                                                                                                                                                                                     |
|   `myloasm`   |          Myloasm          | FASTA, GFA, log |              no              |           yes          |                yes                | Unlikely to work well (or at all) for PacBio CLR or ONT R9 reads.                                                                                                                                                                                                                                                                                                                  |
|    `necat`    |           NECAT           |      FASTA      |              yes             |           no           |                 no                | Sometimes crashes – rerunning crashed assemblies with a different thread count often works.                                                                                                                                                                                                                                                                                        |
|  `nextdenovo` | NextDenovo+<br>NextPolish |    FASTA, log   |              yes             |           yes          |                 no                | The `--args` option applies only to `nextdenovo`.                                                                                                                                                                                                                                                                                                                                  |
| `plassembler` |        Plassembler        | FASTA, GFA, log |              no              |           yes          |                 no                | Requires a database which can be in `$CONDA_PREFIX/plassembler_db` or set with `$PLASSEMBLER_DB`. Has an internal depth filter, so will sometimes produce a GFA file but no FASTA file (when no contigs pass the filter). Circular contigs will be given a random starting position, since Autocycler doesn't like it if all contigs in a cluster have the same starting position. |
|    `raven`    |           Raven           |    FASTA, GFA   |              no              |           no           |                 no                |                                                                                                                                                                                                                                                                                                                                                                                    |
|   `redbean`   |    wtdbg2+<br>wtpoa-cns   |      FASTA      |              yes             |           yes          |                 no                | The `--args` option applies only to `wtdbg2`.                                                                                                                                                                                                                                                                                                                                      |