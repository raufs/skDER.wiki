## Comparison to dRep and galah for collapsing redundancy of _Enterococcus_ genomes 

The following are stats from benchmarking skDER (v1.0.7 using skani v0.2.0) with dRep (v3.2.2) and galah (v0.3.1) using similar cutoffs/parameters. dRep was run using FastANI as the secondary clustering method. An ANI % threshold of 99% was used for all methods, but otherwise default parameters were used for all methods with 30 threads. Note, skDER employs a stringent 90% aligned fraction (AF) cutoff by default. 

All methods selected at least a single representative genome for each of the 92 distinct species belonging to _Enterococcus_ or _Enterococcus_-like genera in GTDB R207. 

Here are additional details:

|Program/Method|Time in Minutes|# Representative Genomes Selected (% of Total Genomes)|
|--------------------|------|---------|
|dRep (MASH & FastANI)|>1000|463 (8.8%)|
|galah (Dashing & FastANI)|466|472 (8.9%)|
|skDER - dynamic dereplication (skani)|40|459 (8.7%)|
|skDER - greedy dereplication with 90% (default in skDER) AF cutoff (skani)|34|807 (15.3%)|
|skDER - greedy dereplication with 25% AF cutoff (skani)|35|412 (7.8%)|

***Currently re-calcultating runtimes to better account for I/O usage by other process that ran concurrently for the first time estimates.***

Because the number of representative _E. faecalis_ genomes was a major difference between the methods, we assessed how many unique genes or ortholog groups were found for the sets of representative genomes for the species. To do this we ran Panaroo to profile orthologous genes across the full set of 1902 *E. faecalis* (classified as such and for which we were able to download a genome from NCBI) and found that the total number of 17,829 unique genes are present in the known/charted in *E. faecalis* pangenome. 

|Program/Method|# Representative *E. faecalis* Genomes Selected (% of Total Genomes)|Panaroo genes discovered (% of Comprehensive Pangenome)| 
|--------------------|------|---------|
|dRep (MASH & FastANI)|101|10,787 (60.5%)|
|galah (Dashing & FastANI)|99|11,025 (61.8%)|
|skDER - dynamic dereplication (skani)|66|10,263 (57.6%)|  
|skDER - greedy dereplication with 90% (default in skDER) AF cutoff (skani)|205|14,546 (81.6%)|
|skDER - greedy dereplication with 25% AF cutoff (skani)|73|9,627 (53.9%)|

## Alternative Approaches to Consider

If dereplication based on ANI thresholds is not needed these alternate approaches might also be of interest to you:

#### 1. Phylogenetic construction and pruning while retaining diversity using Treemer or something like it.

One approach to selecting representative genomes might be to construct a phylogenetic/phylogenomic tree for all the genomes and then prune samples while maximizing retention of diversity. [Treemmer](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-018-2164-8) is a really nice program for performing this.

#### 2. Intra-species identification of strains using PopPunk 

[PopPunk](https://genome.cshlp.org/content/early/2019/01/16/gr.241455.118) might also be of interest to users interested in clustering genomes within a species into strain clusters, after which they can select representatives based on N50 or other metrics. PopPunk's infrastructure is well designed for scalability.

#### 3. Fast genome clustering using k-mer sketching with RabbitTclust

[RabbitTClust](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-023-02961-6) seems fast and extremely useful to cluster very large datasets (100s of thousands to million). It is based on k-mer sketches and thus does not assess ANI exactly during the clustering process.

## [Original using skder v1.0.4] Comparison to dRep and galah for collapsing redundancy of _Enterococcus_ genomes

We performed a quick comparison of dRep (v3.2.2) and galah (v0.3.1) with skDER (v1.0.4 using skani v0.1.4) using similar cutoffs/parameters. dRep was run using FastANI as the secondary clustering method with a secondary ANI cutoff of 99%. skDER was run using an ANI cutoff of 99%, an alignment fraction similarity cutoff of 90%, and a maximum alignment fraction difference cutoff of 10%.

We dereplicated 5,291 _Enterococcus_ genomes from GTDB R207. dRep selected 463 representatives (taking ~266 minutes with 30 cpus), galah selected 472 representatives (taking ~546 minutes with 30 cpus), skDER dynamic dereplicatoin selected 437 representatives (taking ~21 minutes with 30 cpus),  and skDER greedy dereplication selected 787 representatives (taking ~25 minutes with 30 cpus). 

Additionally, all methods selected at least a single representative genome for each of the 92 distinct species belonging to _Enterococcus_ or _Enterococcus_-like genera in GTDB R207:

![Species_Representative_Counts](https://github.com/raufs/skDER/assets/4260723/c663109f-1c10-42e3-8677-9fc0a2d89adc)

Because the number of representative _E. faecalis_ genomes was a major difference between the methods (dRep = 101, galah = 99, skDER-dynamic = 63, skDER-greedy = 198), we assessed how many unique genes or ortholog groups were found for the sets of representative genomes for the species. To do this we ran Panaroo to profile orthologous genes across the full set of 1902 E. faecalis (classified as such and for which we were able to download a genome from NCBI) and found that the total number of 17829 unique genes are present in the known/charted in E. faecalis pangenome. Across the set of 101 representative genomes for the species identified dRep, 10787 distinct genes were identified or 60.5% of the total genes in the pangenome. galah produced similar numbers with 11025 (61.8%) unique genes identified across 99 representative genomes. The dynamic dereplication approach in skDER also achieved a similar saturation of the _E. faecalis_ pangenome with 10051 (56.3%) distinct genes identified, however, with only 63 representative genomes selected. In contrast, skDER run with the greedy algorithm selected the most number of representative E. faecalis genomes, 198, but with 14525 distinct genes identified, 81.5% of the total pangenome.

![Permutation_GeneGrowthAccumulation](https://github.com/raufs/skDER/assets/4260723/f943d8c9-736c-4375-a4db-0e33e7489fe4)