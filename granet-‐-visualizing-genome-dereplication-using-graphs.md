granet uses igraph to generate graphical visuals showing how the representatives selected by skDER or CiDDER relate to the full set of genomes provided as input. Each node corresponds to a genome and edges indicate pairs of genomes are similar at some ANI and AF cutoff (default 99% ANI and 90% AF).

> Note, because skani ANI & AF estimates from a previous skDER analysis are used as inputs for granet, if skDER was run with more stringent cutoffs for ANI / AF then what is requested to be shown - then not all possible edges will be shown. Red nodes are selected representative genomes. 

## Example command

```bash
granet -s skder_greedy_99ANI90AF/Skani_Triangle_Edge_Output.txt \
       -d skder_greedy_99ANI90AF/Dereplicated_Representative_Genomes/ 
```

<p align="center">
<img src="https://github.com/user-attachments/assets/a2cf6c84-68e2-4797-9631-5c90c523f6a6" width="300">
</p>

> Note, while it might appear there are many singleton black (non-representative genomes), if you zoom in you will see it is on top of a red node. This is corrected in v1.2.8 onwards where representative nodes are made to be on top.

We can make remake the plot - making the area of the plot smaller and applying a different layout scheme (Kamada-Kawai in this case):

```bash 
granet -s skder_greedy_99ANI90AF/Skani_Triangle_Edge_Output.txt \
       -d skder_greedy_99ANI90AF/Dereplicated_Representative_Genomes/ \
       -o kamada_kawai_layout.png -w 10 -l kamada_kawai
```

<p align="center">
<img src="https://github.com/user-attachments/assets/6b64b086-f85f-42f2-b200-44c846ce846f" width="300">
</p>

> Learn about different layout schemes supported by igraph on [this page](https://python.igraph.org/en/stable/tutorial.html#layout-algorithms) of their documentation. 

## Usage

```

```