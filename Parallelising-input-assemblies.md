The [[Generating input assemblies]] step is by far the slowest part of an Autocycler assembly, so running assemblies in parallel can save a lot of time. The best way to do this can depend on your system, but this page offers a few general suggestions to get you started.



## GNU Parallel

If you are running your assemblies on a server that is not managed by a queuing system, [GNU parallel](https://www.gnu.org/software/parallel) can manage the parallelisation:

```bash
threads=16  # set as appropriate for your system
jobs=4      # set as appropriate for your system

genome_size=$(genome_size_raven.sh "$reads" "$threads")  # can set this manually if you know the value

mkdir assemblies
for assembler in canu flye miniasm necat nextdenovo raven; do
    for i in 01 02 03 04; do
         echo "nice -n 19 $assembler.sh subsampled_reads/sample_$i.fastq assemblies/${assembler}_$i $threads $genome_size" >> assemblies/jobs.txt
    done
done
parallel --jobs "$jobs" --joblog assemblies/joblog.txt --results assemblies/logs < assemblies/jobs.txt
```

Some notes on the above commands:
* The `jobs` variable stores the number of concurrent assemblies, so when set to 4 (as above), 4 assemblies will run at once.
* The `threads` variable is how many threads are used _per job_. So the total threads used will be `threads`×`jobs` (64 in the above example).
* To insure that the assemblies run at a lower priority, I included `nice -n 19`. This is optional but can help reduce the risk of the assemblies slowing down other processes.
* The `assemblies/logs` directory will contain a subdirectory for each assembly containing `stdout` and `stderr` files, which can be useful in troubleshooting any unsuccessful assemblies.



## SLURM


If you are running your assemblies on a server that is not managed by [SLURM](https://www.arch.jhu.edu/support/slurm-queueing-system), these commands can serve as a template:

```bash
threads=16      # threads per SLURM job
memory=64000    # memory (MB) per SLURM job
time=4:00:00    # maximum time per SLURM job

genome_size=$(genome_size_raven.sh "$reads" "$threads")  # can set this manually if you know the value

mkdir assemblies
for assembler in canu flye miniasm necat nextdenovo raven; do
    for i in 01 02 03 04; do
         sbatch --job-name="$assembler"_"$i" --time="$time" --ntasks=1 --mem="$memory"--cpus-per-task="$threads" --wrap "$assembler.sh subsampled_reads/sample_$i.fastq assemblies/${assembler}_$i $threads $genome_size"
    done
done
```

Some notes on the above commands:
* The above loop assumes that the assemblers and helper scripts are available in the `PATH` variable. Depending on the system setup, it may be necessary to activate the environment somehow (e.g. `conda activate autocycler` or `module load autocycler`) at the start of the wrapped command.