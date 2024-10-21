For these demo datasets, I've already completed the input assemblies, since they are the most time-consuming part of an Autocycler assembly. You can therefore start with [[Step 3: Autocycler compress|Autocycler compress]].

To complete a [[fully automated|Fully automated assembly]] Autocycler assembly, with a demo dataset, run these commands:
```bash
tar -xvf autocycler_demo_1.tar.gz
cd autocycler_demo_1

autocycler compress -i assemblies -a autocycler
autocycler cluster -a autocycler
for c in autocycler/clustering/qc_pass/cluster_*; do
    autocycler trim -c "$c"
    autocycler resolve -c "$c"
done
autocycler combine -a autocycler -i autocycler/clustering/qc_pass/cluster_*/5_final.gfa
```