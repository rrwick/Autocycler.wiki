How do you know if your Autocycler assembly went well or not? This page offers a few approaches.



## Autocycler combine output

The [[Autocycler combine]] command produces a final assembly by combining all of the clusters. Hopefully, each cluster [[resolved|Autocycler resolve]] to a single consentig, in which case it will print this at the end of its stderr output:
```
Consensus assembly is fully resolved 😄
```

If, however, one or more clusters did not resolve to a single sequence, you'll see this message instead:
```
One or more clusters failed to fully resolve 😟
```

In addition to the stderr output, this information is in the `consensus_assembly.yaml` file made by Autocycler combine via the `consensus_assembly_fully_resolved` boolean.



## View assembly graph in Bandage

If you load the `consensus_assembly.gfa` file in [Bandage](https://github.com/rrwick/Bandage), you will hopefully see something like this:
<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/assessment/good-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/assessment/good.png" alt="Bandage assessment - good" width="30%"></picture></p>

However, if things didn't go as well, you might see something like this:
<p align="center"><picture><source srcset="https://github.com/rrwick/Autocycler/wiki/images/assessment/bad-dark.png" media="(prefers-color-scheme: dark)"><img src="https://github.com/rrwick/Autocycler/wiki/images/assessment/bad.png" alt="Bandage assessment - bad" width="35%"></picture></p>



## Check metrics
