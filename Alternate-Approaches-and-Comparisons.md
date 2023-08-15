## Comparison to dRep and gallah for collapsing redundancy of _Enterococcus_ genomes

#### The below content is not too far off from the truth, but I am still revising to reflect an extra genome being selected from the overflow error affecting version 1.

We performed a quick comparison of dRep with skDER using similar parameters. dRep was run using FastANI as the secondary clustering method with a secondary ANI cutoff of 99%. skDER was run using an ANI cutoff of 99%, an alignment fraction similarity cutoff of 90%, and a maximum alignment fraction difference cutoff of 10%. 

From the input of 5,291 _Enterococcus_ genomes from GTDB R207, dRep selected 463 representatives (taking ~266 minutes with 30 cpus), gallah selected 472 representatives (taking ~546 minutes with 30 cpus) and skDER selected 437 representatives (taking ~21 minutes with 30 cpus). 

***The dereplication step following skani ANI computation ran in less than a minute.***

The distribution of N50s for the representative genomes were roughly similar between the two dereplication approaches:


We can see the ANI between representative genomes is roughly the same, though skDER leads to fewer representatives chosen from the _E. faecalis_ species:


Minor note, 1 representative is not shown in the heatmap for skDER because the ordering of each heatmap was determined through GToTree phylogenomics and this genome was excluded to allow for a better core genome alignment.

Additionally, both methods selected a representative genome for each of the 92 species belonging to _Enterococcus_ or _Enterococcus_-like genera in GTDB R207:

Once more, because the number of representative _E. faecalis_ genomes was a major difference between the two methods (dRep = 101, skDER = 63), we assessed how many more unique genes or ortholog groups were found for the two sets of representative genomes for the species. Across the set of 101 representative genomes by dRep, 9396 distinct genes were identified. skDER achieved a similar saturation of the _E. faecalis_ pangenome, 8803 distinct genes identified, with only 63 representative genomes selected.

![](https://github.com/raufs/skDER/blob/main/Panaroo_GeneAccumulationCurve.PNG)

## Alternative Approaches to Consider

If dereplication based on ANI thresholds is not needed these alternate approaches might also be of interest to you:

#### 1. Phylogenetic construction and pruning while retaining diversity using Treemer or something like it.

One approach to selecting representative genomes might be to construct a phylogenetic/phylogenomic tree for all the genomes and then prune samples while maximizing retention of diversity. [Treemmer](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-018-2164-8) is a really nice program for performing this.

#### 2. Intra-species identification of strains using PopPunk 

[PopPunk](https://genome.cshlp.org/content/early/2019/01/16/gr.241455.118) might also be of interest to users interested in clustering genomes within a species into strain clusters, after which they can select representatives based on N50 or other metrics. PopPunk's infrastructure is well designed for scalability.