# Identifying ecologically relevant structural metrics from consumer-grade drone imagery for monitoring long-term forest recovery

Code and data for Zahawi and Werden (2026), published in *Ecological Informatics*:
<https://doi.org/10.1016/j.ecoinf.2026.104208>

A decade of repeat drone surveys (2013–2023) across a long-term forest restoration experiment in
southern Costa Rica (13 sites; natural regeneration, applied nucleation, and plantation
treatments established 2004–06), identifying which canopy structural metrics derived from
consumer-grade RGB imagery remain ecologically informative across restoration stages, and how
much replication each requires to detect treatment differences.

## Layout

- `preprocessing/` — derives the structural metric table from the canopy height models.
- `scripts/` — numbered analysis pipeline (`01`–`03`).
- `data/` — canopy height models and the derived metric table (the pipeline inputs).
- `outputs/figures/`, `outputs/tables/` — figures and machine-readable tables produced by the
  pipeline.

## Reproduce

In R (≥ 4.5), from the project root (this folder), render in order:

```r
rmarkdown::render("preprocessing/01_derive_metrics.Rmd")  # canopy height models -> metric table
rmarkdown::render("scripts/01_analysis.Rmd")              # models, bootstrap, power simulation
rmarkdown::render("scripts/02_figures.Rmd")               # figures and main tables
rmarkdown::render("scripts/03_sensitivity.Rmd")           # supplementary sensitivity tables
```

Figures are written to `outputs/figures/`, tables to `outputs/tables/`.

`preprocessing/01_derive_metrics.Rmd` regenerates `data/finalResults_clean.csv`, which is
included, so it can be skipped if you only want to reproduce the statistics.
`scripts/01_analysis.Rmd` writes an intermediate results object that the two scripts after it
read, so it must be run first; it takes roughly 40 minutes, as does `03_sensitivity.Rmd`, while
`02_figures.Rmd` is quick. Random seed 8675309 is set throughout and results are reproducible
from a clean session.

Packages: tidyverse, lme4, lmerTest, emmeans, partR2, MuMIn, boot, terra, raster, patchwork,
cowplot, ggdendro, ggpattern, ggh4x, ggrepel, ggtext, marquee, dendextend, corrplot, viridis,
scales, e1071, pbapply, conflicted, rprojroot.

## Data

- `data/processed_chms/` — the 290 canopy height models from which every reported metric was
  computed, one per site × treatment × terrain method × survey year, corresponding one-to-one
  with the rows of the metric table.
- `data/finalResults_clean.csv` — structural metrics derived from those models (the pipeline
  input).
- `data/chm_fig1/` — six canopy height models clipped to a common extent for Figure 1.

Filenames follow `{site}_{treatment}_{method}_{year}_{month}_{processing}.tif`, where treatment
is `C` (natural regeneration), `I` (applied nucleation), or `P` (plantation), and method is `GPS`
or `MCC`, the two digital terrain model approaches compared in the paper. Surveys were flown in
July 2013 and February 2019, 2021, and 2023.

Earlier processing stages are not included. Raw drone imagery is several terabytes and is
available from the authors on request; vertical correction, outlier masking, gap-filling, and
resampling to a common 0.2 m resolution are described in the Methods of the paper. Upper-tail masking was applied to 20 of the 290 models only (sites LL and MM, with thresholds of 15–26 m set for each model and listed in Supplementary Table S1); no global height cap was applied. The models
deposited here are the corrected, standardized surfaces used throughout the analysis.

## Citation

If you use this code or data, please cite the paper:

> Zahawi, R. A., & Werden, L. K. (2026). Identifying ecologically relevant structural metrics from consumer-grade drone imagery for monitoring long-term forest recovery. *Ecological Informatics*, 100, 104208. <https://doi.org/10.1016/j.ecoinf.2026.104208>

```bibtex
@article{zahawi_werden_2026,
  author  = {Zahawi, Rakan A. and Werden, Leland K.},
  title   = {Identifying ecologically relevant structural metrics from consumer-grade drone imagery for monitoring long-term forest recovery},
  journal = {Ecological Informatics},
  volume  = {100},
  pages   = {104208},
  year    = {2026},
  doi     = {10.1016/j.ecoinf.2026.104208}
}
```
