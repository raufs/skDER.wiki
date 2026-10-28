## Redo of *Enterococcus* GTDB R207 Manuscript Benchmarking to Account for Correction to skDER's `dynamic` algorithm in v1.3.9 and Incorporate Latest Versions of dRep and galah

> [!NOTE]
> Software versions used for this benchmarking were: skDER v1.3.9, galah v0.6.2, and dRep v4.0.3. For all three programs, skani-based ANI estimation was requested. 

*In progress!*



---

## Prior Benchmarking to Supplement Manuscript with Results from skDER's `low_mem_greedy` option in v1.3.3

Please find below an updated version of figure panels 4a-c and 5ab from the skDER manuscript with information for `low_mem_greedy` dereplication mode which was introduced in v1.3.3.

For easier identification of the results for this mode, we also label them:

- **a** denotes skder low_mem_greedy 90% ANI and 25% AF
- **b** denotes skder low_mem_greedy 90% ANI and 90% AF

> [!NOTE]
> skDER and galah were run using skani but dRep was run using FastANI to represent what has previously been the standard approach to dereplication. **A lot of the differences in performance of dRep to skDER and galah are thus due to differences between FastANI and skani**. It was also run without the `–greedy_secondary_clustering` option given that speedup provided by the option was described as limited by the author. dRep does have an option to use skani, the software is well-maintained, and it has been foundational in building concepts in dereplication. If you are interested in metagenomic dereplication - please check out [dRep](https://github.com/MrOlm/drep) and [galah](https://github.com/wwood/galah) as they are more so designed for such application and read our manuscript's Discussion for thoughts around using skDER/CiDDER for metagenomics. 

<img width="800" height="620" alt="image" src="https://github.com/user-attachments/assets/332b822c-a708-4896-b935-42ab7ca5b920" />
