granet uses igraph to generate graphical visuals showing how the representatives selected by skDER or CiDDER relate to the full set of genomes provided as input.

## Example command

```bash
```


We can make remake the plot - making the area of the plot smaller and applying a different layout scheme ("

```bash 
granet -s skder_greedy_99ANI90AF/Skani_Triangle_Edge_Output.txt -d skder_greedy_99ANI90AF/Dereplicated_Representative_Genomes/ -o kamada_kawai_layout.png -w 10 -l kamada_kawai
```

![large_scale_different_layout](https://github.com/user-attachments/assets/6b64b086-f85f-42f2-b200-44c846ce846f)

> Learn about different layout schemes supported by igraph on [this page](https://python.igraph.org/en/stable/tutorial.html#layout-algorithms) of their documentation. 

## Usage

```

```