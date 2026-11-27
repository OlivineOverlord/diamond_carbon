# Diamond-forming carbon shares the isotopic composition of mantle melts

This repository holds the code and data behind our paper:

> Shea, J., Mikhail, S., and Shorttle, O. Diamond-forming carbon shares the isotopic composition of mantle melts.
> *Geochemical Perspectives Letters* (in review).

Diamonds have long set the mantle's carbon isotope value at about −5 ‰. Melt inclusions from mid-ocean ridge and
Icelandic basalts give −3.6 ± 0.2 ‰ instead (Shea et al., 2026). In this paper we use the diamond compilation of
Stachel et al. (2022). For each diamond with a nitrogen-aggregation temperature, we reconstruct the δ¹³C of the medium
it grew from, using the fractionation between diamond and carbonate at that temperature, and compare the result with
the melt value. A single Jupyter notebook does all of this, and produces every
number, table, and figure in the paper and its Supplementary Information.

## What's here

```
Shea_diamond_carbon_isotopes.ipynb   the analysis
Diamond_Phys_June-2021_A.tab         the diamond compilation of Stachel et al. (2022)
requirements.txt                     the Python packages the notebook needs
```

## Running it

```
pip install -r requirements.txt
jupyter lab Shea_diamond_carbon_isotopes.ipynb
```

Then choose Kernel → Restart & Run All. It takes a few minutes and writes two new folders next to the notebook:

- `figures/` has Figures 1–4, S-1 and S-2, and the graphical abstract, each as a PDF and a 600 dpi PNG.
- `tables/` has Tables S-1 to S-8 as CSV files, the same tables in one Excel workbook, and `results.json`, which
  holds every number we quote in the text. It also has a copy of the sediment data from Plank and Malinverno (2026),
  which we typed into the notebook from their Table 1.

The bootstrap uses a fixed random seed, so you should get exactly our numbers. If you want to try a different mantle
value, change `MANTLE_D13C`, `MANTLE_CI95`, and `MANTLE_SIGMA` in the first code cell.

## Where the data come from

- Stachel, T., Cartigny, P., Chacko, T., and Pearson, D.G. (2022) Carbon and nitrogen in mantle-derived diamonds.
  *Reviews in Mineralogy and Geochemistry* 88, 809–876. Data: https://doi.org/10.7939/DVN/B8VYHV
- Plank, T., and Malinverno, A. (2026) *Geochemistry, Geophysics, Geosystems* 27, e2025GC012824.
- Shea, J., et al. (2026) *Geochemical Perspectives Letters* 39, 36–41.

These data belong to their original authors and keep their original terms. If you reuse them, please cite the
original papers.

## Licence and citation

The code is released under the MIT licence (see `LICENSE`). If you use it, please cite the paper and the archived
version on Zenodo; `CITATION.cff` has the details.

Questions are welcome: Joshua Shea, Department of Earth Sciences, University of Cambridge (jjs83@cam.ac.uk).
