## Assembly helper scripts

Each takes the same arguments in the same order:
1. Input reads (FASTQ format)
2. Location/prefix of output file(s) (excluding file extension)
3. Thread count
4. Genome size

Some notes:
* Not all assembly tools need the genome size parameter, but it can always be included (will be ignored for tools that don't use it).
* All tools will produce a FASTA file as their final result. Some tools will also produce a GFA file.
* All other files (intermediate files, logs, etc) will be deleted.