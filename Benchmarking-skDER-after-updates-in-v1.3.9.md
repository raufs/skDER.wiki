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

## Raw statistics:

```
row_id	software	method	time	mem	total_rep_count	efaec_rep_countefaec_phylo_breadth	efaec_ogs
1	cidder	cidder defaults	44.97	9.89	826	179	0.33	15541
2	skder	skder dynamic 99% ANI & 90% AF	9.68	2.54	399	47	0.18	9873
3	skder	skder dynamic 99% ANI & 25% AF	10.52	5.81	310	22	0.11	6847
4	skder	skder greedy 99% ANI & 90% AF	9.73	2.52	807	205	0.37	15139
5	skder	skder greedy 99% ANI & 25% AF	12.95	5.90	412	73	0.26	10019
6	skder	skder low_mem_greedy 99% ANI & 90% AF	14.65	0.51	843	219	0.39	15337
7	skder	skder low_mem_greedy 99% ANI & 25% AF	6.80	0.51	427	85	0.28	10692
8	dRep	dRep 99% ANI & 90% AF wo CheckM2	70.57	12.76	1565	391	0.47	16494
9	dRep	dRep 99% ANI & 25% AF wo CheckM2	42.25	12.76	411	77	0.27	10573
10	dRep	dRep 99% ANI & 90% AF w CheckM2	69.5	12.75	1556	391	0.47	16258
11	dRep	dRep 99% ANI & 25% AF w CheckM2	37.25	12.75	406	77	0.26	9693
12	galah	galah 99% ANI & 90% AF wo CheckM2	11.98	2.44	646	146	0.33	13029
13	galah	galah 99% ANI & 25% AF wo CheckM2	12.60	5.37	417	82	0.27	10760
14	galah	galah 99% ANI & 90% AF w CheckM2	11.98	2.44	630	118	0.29	12023
```