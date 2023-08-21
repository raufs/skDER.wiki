## Comparison to dRep and gallah for collapsing redundancy of _Enterococcus_ genomes

We performed a quick comparison of dRep with skDER using similar cutoffs/parameters. dRep was run using FastANI as the secondary clustering method with a secondary ANI cutoff of 99%. skDER was run using an ANI cutoff of 99%, an alignment fraction similarity cutoff of 90%, and a maximum alignment fraction difference cutoff of 10%.

We dereplicated 5,291 _Enterococcus_ genomes from GTDB R207. dRep selected 463 representatives (taking ~266 minutes with 30 cpus), galah selected 472 representatives (taking ~546 minutes with 30 cpus), skDER dynamic dereplicatoin selected 437 representatives (taking ~21 minutes with 30 cpus),  and skDER greedy dereplication selected 787 representatives (taking ~25 minutes with 30 cpus). 

Additionally, all methods selected at least a single representative genome for each of the 92 distinct species belonging to _Enterococcus_ or _Enterococcus_-like genera in GTDB R207:

![Species_Representative_Counts](https://github.com/raufs/skDER/assets/4260723/c663109f-1c10-42e3-8677-9fc0a2d89adc)

Because the number of representative _E. faecalis_ genomes was a major difference between the methods (dRep = 101, galah = 99, skDER-dynamic = 63, skDER-greedy = 198), we assessed how many unique genes or ortholog groups were found for the sets of representative genomes for the species. To do this we ran Panaroo to profile orthologous genes across the full set of 1902 E. faecalis (classified as such and for which we were able to download a genome from NCBI). Across the set of 101 representative genomes for the species identified dRep, XXXX distinct genes were identified. galah produced similar numbers with ... . The dynamic dereplication approach in skDER also achieved a similar saturation of the _E. faecalis_ pangenome, XXXX distinct genes identified, however, with only 63 representative genomes selected. 

![](https://github.com/raufs/skDER/blob/main/Panaroo_GeneAccumulationCurve.PNG)

## Alternative Approaches to Consider

If dereplication based on ANI thresholds is not needed these alternate approaches might also be of interest to you:

#### 1. Phylogenetic construction and pruning while retaining diversity using Treemer or something like it.

One approach to selecting representative genomes might be to construct a phylogenetic/phylogenomic tree for all the genomes and then prune samples while maximizing retention of diversity. [Treemmer](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-018-2164-8) is a really nice program for performing this.

#### 2. Intra-species identification of strains using PopPunk 

[PopPunk](https://genome.cshlp.org/content/early/2019/01/16/gr.241455.118) might also be of interest to users interested in clustering genomes within a species into strain clusters, after which they can select representatives based on N50 or other metrics. PopPunk's infrastructure is well designed for scalability.