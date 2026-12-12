# analysis/

Part of the pipeline described in [README.md](../README.md).

Python 3.12 pipeline that cleans [data/raw/](../data/raw/README.md) into
[data/processed/](../data/processed/README.md), computes descriptive
statistics, 95% bootstrap confidence intervals for P99 admission duration,
a Two-Way ANOVA and Tukey HSD on mean admission duration, assumption checks
(Shapiro-Wilk and Levene tests, with a Kruskal-Wallis fallback), and
generates the comparative figures used in the final paper.
