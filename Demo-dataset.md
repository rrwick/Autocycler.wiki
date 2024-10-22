This demo dataset is a small 'genome' consisting of some _E. coli_ plasmids. By excluding the chromosome, the file sizes are kept smaller, making this demo quicker to download and assemble.

You can download the demo dataset from here: [`autocycler_demo_dataset.tar`](https://github.com/rrwick/Autocycler/releases/download/v0.1.0/autocycler_demo_dataset.tar)

The `autocycler_demo_dataset.tar` file contains the following:
* `reads.fastq.gz`: 75 Mbp of ONT reads
* `truth.fasta`: an error-free reference

These commands will run an [[automated Autocycler assembly|Fully automated assembly]] using a lower-than-normal subsample count of 8 to reduce the required time:
```bash
threads="16"
genome_size="242000"

autocycler subsample --reads reads.fastq.gz --out_dir subsampled_reads --genome_size "$genome_size" --count 8

mkdir assemblies
for i in 01 05; do
    canu.sh subsampled_reads/sample_"$i".fastq assemblies/canu_"$i" "$threads" "$genome_size"
done
for i in 02 06; do
    flye.sh subsampled_reads/sample_"$i".fastq assemblies/flye_"$i" "$threads"
done
for i in 03 07; do
    miniasm.sh subsampled_reads/sample_"$i".fastq assemblies/miniasm_"$i" "$threads"
done
for i in 04 08; do
    raven.sh subsampled_reads/sample_"$i".fastq assemblies/raven_"$i" "$threads"
done
rm -r subsampled_reads

autocycler compress -i assemblies -a autocycler

autocycler cluster -a autocycler

for c in autocycler/clustering/qc_pass/cluster_*; do
    autocycler trim -c "$c"
    autocycler resolve -c "$c"
done

autocycler combine -a autocycler -i autocycler/clustering/qc_pass/cluster_*/5_final.gfa
```