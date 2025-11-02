## Comparison to dRep and galah for collapsing redundancy of _Enterococcus_ genomes 

For latest benchmarking using skDER v1.3.3 - see the wiki page: [Benchmarking skder low_mem_greedy](https://github.com/raufs/skDER/wiki/Benchmarking-skder-low_mem_greedy).

## Alternate Approaches for Genomic Dereplication

If dereplication based on ANI thresholds is not needed these alternate approaches might also be of interest to you:

#### 1. Phylogenetic construction and pruning while retaining diversity using Treemer or something like it.

One approach to selecting representative genomes might be to construct a phylogenetic/phylogenomic tree for all the genomes and then prune samples while maximizing retention of diversity. [Treemmer](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-018-2164-8) is a really nice program for performing this.

#### 2. Intra-species identification of strains using PopPunk 

[PopPunk](https://genome.cshlp.org/content/early/2019/01/16/gr.241455.118) might also be of interest to users interested in clustering genomes within a species into strain clusters, after which they can select representatives based on N50 or other metrics. PopPunk's infrastructure is well designed for scalability.

#### 3. Fast genome clustering using k-mer sketching with RabbitTclust

[RabbitTClust](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-023-02961-6) seems fast and extremely useful to cluster very large datasets (100s of thousands to million). It is based on k-mer sketches and thus does not assess ANI exactly during the clustering process.