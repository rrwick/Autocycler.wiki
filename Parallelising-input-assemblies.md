The [[Generating input assemblies]] step is by far the slowest part of an Autocycler assembly, so running assemblies in parallel can save a lot of time. The best way to do this will depend on your system, but this page offers a few general suggestions to get you started.



## GNU Parallel

If you are running your assemblies on a server that is not managed by a queuing system, [GNU parallel](https://www.gnu.org/software/parallel) can manage the parallelisation:

```bash
reads=ont.fastq.gz  # your read set goes here

threads=16  # set as appropriate for your system (no more than 128)
jobs=4      # set as appropriate for your system

genome_size=$(autocycler helper genome_size --reads "$reads" --threads "$threads")  # can set this manually if you know the value

mkdir -p assemblies
rm -f assemblies/jobs.txt
for assembler in canu flye metamdbg miniasm necat nextdenovo plassembler raven; do
    for i in 01 02 03 04; do
        echo "autocycler helper $assembler --reads subsampled_reads/sample_$i.fastq --out_prefix assemblies/${assembler}_$i --threads $threads --genome_size $genome_size" >> assemblies/jobs.txt
    done
done
nice -n 19 parallel --jobs "$jobs" --joblog assemblies/joblog.tsv --results assemblies/logs < assemblies/jobs.txt
```

Some notes on the above commands:
* The `jobs` variable stores the number of concurrent assemblies, so when set to 4 (as above), 4 assemblies will run at once. Running too many jobs at once can overwhelm your system, especially if you run out of RAM. I recommend conservatively setting `jobs` to a small value, at least initially.
* The `threads` variable is how many threads are used _per job_. So the total threads used will be `threads`×`jobs` (64 in the above example).
* Tools such as [`top`](https://en.wikipedia.org/wiki/Top_(software)) and [`htop`](https://en.wikipedia.org/wiki/Htop) can be used to monitor the resource usage of in-progress assemblies.
* To ensure that the assemblies run at a lower CPU priority, I included `nice -n 19`. This is optional but can help reduce the risk of the assemblies slowing down other processes.
* The `assemblies/logs` directory will contain a subdirectory for each assembly containing `stdout` and `stderr` files, which can be useful in troubleshooting any unsuccessful assemblies.



## SLURM


If you are running your assemblies on a cluster that is managed by [SLURM](https://www.arch.jhu.edu/support/slurm-queueing-system), these commands can serve as a template:

```bash
genome_size=$(autocycler helper genome_size --reads "$reads" --threads "$threads")  # can set this manually if you know the value

mkdir -p assemblies
for i in 01 02 03 04; do
    sbatch --job-name=canu_"$i" --time=12:00:00 --mem=128000 --ntasks=1 --cpus-per-task=16 --wrap "autocycler helper canu --reads subsampled_reads/sample_$i.fastq --out_prefix assemblies/canu_$i --threads $threads --genome_size $genome_size"
    sbatch --job-name=flye_"$i" --time=2:00:00 --mem=64000 --ntasks=1 --cpus-per-task=16 --wrap "autocycler helper flye --reads subsampled_reads/sample_$i.fastq --out_prefix assemblies/flye_$i --threads $threads --genome_size $genome_size"
    sbatch --job-name=miniasm_"$i" --time=1:00:00 --mem=64000 --ntasks=1 --cpus-per-task=16 --wrap "autocycler helper miniasm --reads subsampled_reads/sample_$i.fastq --out_prefix assemblies/miniasm_$i --threads $threads --genome_size $genome_size"
    sbatch --job-name=necat_"$i" --time=2:00:00 --mem=64000 --ntasks=1 --cpus-per-task=16 --wrap "autocycler helper necat --reads subsampled_reads/sample_$i.fastq --out_prefix assemblies/necat_$i --threads $threads --genome_size $genome_size"
    sbatch --job-name=nextdenovo_"$i" --time=2:00:00 --mem=64000 --ntasks=1 --cpus-per-task=16 --wrap "autocycler helper nextdenovo --reads subsampled_reads/sample_$i.fastq --out_prefix assemblies/nextdenovo_$i --threads $threads --genome_size $genome_size"
    sbatch --job-name=raven_"$i" --time=1:00:00 --mem=64000 --ntasks=1 --cpus-per-task=16 --wrap "autocycler helper raven --reads subsampled_reads/sample_$i.fastq --out_prefix assemblies/raven_$i --threads $threads --genome_size $genome_size"
done
```

Some notes on the above commands:
* Additional `sbatch` flags (e.g. `--partition`, `--qos`, etc.) may be necessary, depending on the configuration of your cluster.
* The above commands separate each assembler to allow for customising the resource requirements. For example, Canu is more resource intensive, so it can be granted a longer wall time and more memory than other assemblers.
* The above commands assume that the assemblers are available in the `PATH` variable for the running jobs. Depending on the system setup, it may be necessary to activate the environment (e.g. `conda activate autocycler`) at the start of the wrapped command.
  * For example: `sbatch --job-name=canu_"$i" --time=12:00:00 --ntasks=1 --mem=128000 --cpus-per-task=16 --wrap "conda activate autocycler && autocycler helper canu --reads subsampled_reads/sample_$i.fastq --out_prefix assemblies/canu_$i --threads $threads --genome_size $genome_size"`
* Tools such as [`squeue`](https://slurm.schedmd.com/squeue.html), [`sacct`](https://slurm.schedmd.com/sacct.html) and [`scancel`](https://slurm.schedmd.com/scancel.html) can be used to monitor and control SLURM jobs.