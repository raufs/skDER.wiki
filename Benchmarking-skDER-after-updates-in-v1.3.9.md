## Redo of *Enterococcus* GTDB R207 Manuscript Benchmarking to Account for Correction to skDER's `dynamic` algorithm in v1.3.9 and Incorporate Latest Versions of dRep and galah

***Software versions used for this benchmarking were: skDER v1.3.9, galah v0.6.2, and dRep v4.0.3. For all three programs, skani-based ANI estimation was requested.***

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/80d1a0d1-3161-41b5-aeb6-0545db2d9a2d" />

### Commands used

> [!NOTE]
> If you have recommendations for better options / configurations to use, please just let us know in the Github tickets!

#### skder & cidder (v1.3.9) commands

```bash
\time -v skder -g All_GTDBR207_Enterococcus_Genomes/ -d dynamic -i 99.0 -f 90.0 -c 30 -o results_updated/skder_dynamic_99ANI90AF/ 2> timing_info_updated/skder_dynamic_99ANI90AF.txt
\time -v skder -g All_GTDBR207_Enterococcus_Genomes/ -d dynamic -i 99.0 -f 25.0 -c 30 -o results_updated/skder_dynamic_99ANI25AF/ 2> timing_info_updated/skder_dynamic_99ANI25AF.txt
\time -v skder -g All_GTDBR207_Enterococcus_Genomes/ -d greedy -i 99.0 -f 90.0 -c 30 -o results_updated/skder_greedy_99ANI90AF/ 2> timing_info_updated/skder_greedy_99ANI90AF.txt
\time -v skder -g All_GTDBR207_Enterococcus_Genomes/ -d greedy -i 99.0 -f 25.0 -c 30 -o results_updated/skder_greedy_99ANI25AF/ 2> timing_info_updated/skder_greedy_99ANI25AF.txt
\time -v skder -g All_GTDBR207_Enterococcus_Genomes/ -d low_mem_greedy -i 99.0 -f 90.0 -c 30 -o results_updated/skder_low_mem_greedy_99ANI90AF/ 2> timing_info_updated/skder_low_mem_greedy_99ANI90AF.txt
\time -v skder -g All_GTDBR207_Enterococcus_Genomes/ -d low_mem_greedy -i 99.0 -f 25.0 -c 30 -o results_updated/skder_low_mem_greedy_99ANI25AF/ 2> timing_info_updated/skder_low_mem_greedy_99ANI25AF.txt
\time -v cidder -g All_GTDBR207_Enterococcus_Genomes/ -o results_updated/cidder_90TS/ -mm 10000 -c 30 2> timing_info_updated/cidder_90TS.txt
```

#### galah (v0.6.2) commands

```bash
\time -v galah cluster --genome-fasta-directory All_GTDBR207_Enterococcus_Genomes/ --ani 99.0 --min-aligned-fraction 90.0 --output-representative-list results_updated/galah_99ANI90AF.txt -t 30 2> timing_info_updated/galah_99ANI90AF.txt
\time -v galah cluster --genome-fasta-directory All_GTDBR207_Enterococcus_Genomes/ --ani 99.0 --min-aligned-fraction 25.0 --output-representative-list results_updated/galah_99ANI25AF.txt -t 30 2> timing_info_updated/galah_99ANI25AF.txt
\time -v galah cluster --genome-fasta-directory All_GTDBR207_Enterococcus_Genomes/ --ani 99.0 --min-aligned-fraction 90.0 --output-representative-list results_updated/galah_checkm2_99ANI90AF.txt -t 30 --checkm2-quality-report checkm2_results/quality_report.tsv 2> timing_info_updated/galah_checkm2_99ANI90AF.txt
\time -v galah cluster --genome-fasta-directory All_GTDBR207_Enterococcus_Genomes/ --ani 99.0 --min-aligned-fraction 25.0 --output-representative-list results_updated/galah_checkm2_99ANI25AF.txt -t 30 --checkm2-quality-report checkm2_results/quality_report.tsv 2> timing_info_updated/galah_checkm2_99ANI25AF.txt
```

#### dRep (v4.0.3) commands

```bash
\time -v dRep dereplicate --S_algorithm skani results_updated/dRep_skani_99ANI25AF/ -nc 0.25 -sa 0.99 -p 30 --ignoreGenomeQuality -g All_GTDBR207_Enterococcus_Genomes/*.fna 2> timing_info_updated/dRep_skani_99ANI25AF.txt
\time -v dRep dereplicate --S_algorithm skani results_updated/dRep_skani_99ANI90AF/ -nc 0.90 -sa 0.99 -p 30 --ignoreGenomeQuality -g All_GTDBR207_Enterococcus_Genomes/*.fna 2> timing_info_updated/dRep_skani_99ANI90AF.txt
\time -v dRep dereplicate --S_algorithm skani results_updated/dRep_skani_99ANI25AF_with_gICM2/ -nc 0.25 -sa 0.99 -p 30 --genomeInfo checkm2_results/drep_checkm2_data.csv -g All_GTDBR207_Enterococcus_Genomes/*.fna 2> timing_info_updated/dRep_skani_99ANI25AF_with_gICM2.txt
\time -v dRep dereplicate --S_algorithm skani results_updated/dRep_skani_99ANI90AF_with_gICM2/ -nc 0.90 -sa 0.99 -p 30 --genomeInfo checkm2_results/drep_checkm2_data.csv -g All_GTDBR207_Enterococcus_Genomes/*.fna 2> timing_info_updated/dRep_skani_99ANI90AF_with_gICM2.txt
```