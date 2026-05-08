2×2r extends HDL genetic correlation analysis to **two traits × two samples**, estimating six pairwise genetic correlations and testing for cross-sample asymmetry to infer causal direction.

---

## Quick start

A built-in demo (BMI × asthma-diagnosed, UKB males vs females) runs with a single command:

```bash
Rscript HDL.2x2r.run.R \
  LD.path=/path/to/UKB_imputed_SVD_eigen99_extraction \
  output.file=HDL.2x2r_BMI_Asthma6152_result.txt
```

> Download the LD reference panel: [Reference panels](https://github.com/zhenin/HDL/wiki/Reference-panels)

Expected output (positive control — significant asymmetry, BMI → asthma):

```
  rG             Estimate       SE            P
  r_G^{11}         0.085      0.017      7.4e-07
  r_G^{22}         0.228      0.027      5.7e-17
  r_G^{12}         0.101      0.029      4.8e-04
  r_G^{21}         0.132      0.028      2.1e-06
  r_G^X            0.906      0.024     <2e-16
  r_G^Y            0.870      0.041     <2e-16

Asymmetry: Delta = -0.031, SE = 0.040, z = -0.775, P = 5.2e-03
Causal direction: X->Y  (BMI -> asthma)
```

---

## Method overview

Given GWAS summary statistics for traits X and Y in two independent samples (s1, s2), 2×2r estimates:

| Symbol | Pair | Sample overlap |
|---|---|---|
| $r_G^{11}$ | X(s1) vs Y(s1) | user-specified (`N0.11`) |
| $r_G^{22}$ | X(s2) vs Y(s2) | user-specified (`N0.22`) |
| $r_G^{12}$ | X(s1) vs Y(s2) | 0 (cross-sample) |
| $r_G^{21}$ | X(s2) vs Y(s1) | 0 (cross-sample) |
| $r_G^X$    | X(s1) vs X(s2) | 0 (cross-sample) |
| $r_G^Y$    | Y(s1) vs Y(s2) | 0 (cross-sample) |

**Asymmetry test.** $\Delta = r_G^{12} - r_G^{21}$, tested under $H_0: \Delta = 0$.

**Causal direction.** When asymmetry is significant ($P < 0.05$), direction is inferred by comparing the sign of $\Delta$ with the within-sample difference $r_G^{22} - r_G^{11}$:
- Same sign → X → Y
- Opposite signs → Y → X

$r_G^X$ and $r_G^Y$ measure genetic similarity of each trait across the two samples and serve as a cohort heterogeneity check.

---

## Input

### GWAS summary statistics

Four files are required, one per trait–sample combination. Each must contain:

| Column | Description |
|---|---|
| `SNP` | rsID |
| `A1` | effect allele |
| `A2` | other allele |
| `N` | sample size |
| `Z` | Z-statistic (or `b` + `se`) |

Format is identical to standard `HDL.rg` input. See [Format of summary statistics](https://github.com/zhenin/HDL/wiki/Format-of-summary-statistics).

### LD reference panel

Same panel used for `HDL.rg`. The UKB-imputed panel (1,029,876 SNPs) is recommended when GWAS data cover most HapMap3 SNPs. See [Reference panels](https://github.com/zhenin/HDL/wiki/Reference-panels).

---

## Full usage

```bash
Rscript HDL.2x2r.run.R \
  LD.path=<path>           \   # required
  output.file=<file>       \   # default: HDL.2x2r_BMI_Asthma6152_result.txt
  Nref=335265              \   # LD reference sample size
  N0.11=<n>                \   # sample overlap within s1 (default: min(N_X1, N_Y1))
  N0.22=<n>                    # sample overlap within s2 (default: min(N_X2, N_Y2))
```

For your own data, load the four GWAS files in R and call `HDL.2x2r` directly:

```r
library(HDL)
res <- HDL.2x2r(
  gwasX1.df = gwasX1,  # trait X, sample 1
  gwasY1.df = gwasY1,  # trait Y, sample 1
  gwasX2.df = gwasX2,  # trait X, sample 2
  gwasY2.df = gwasY2,  # trait Y, sample 2
  LD.path   = "/path/to/UKB_imputed_SVD_eigen99_extraction",
  N0.11     = 0,       # set to 0 if traits measured in non-overlapping individuals
  N0.22     = 0
)
res$estimates.df
res$asymmetry
res$causal.direction
```

---

## Notes

- Set `N0.11 = 0` and `N0.22 = 0` when X and Y are measured in **non-overlapping individuals** within each sample. The default (`NULL`) falls back to `min(N_X, N_Y)`, which is conservative for overlapping cohorts.
- Check $r_G^X$ and $r_G^Y$ before interpreting asymmetry. Values substantially below 1 may indicate cohort heterogeneity rather than a causal signal.
- Use the same LD reference panel and QC filters across all four GWAS inputs.
