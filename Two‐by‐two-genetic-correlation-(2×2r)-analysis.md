Two-by-two genetic correlation (2×2r) extends traditional genetic correlation analysis to **two samples and two traits simultaneously**.

Given GWAS summary statistics for two traits measured in two samples, 2×2r estimates a **quartet of genetic correlations**:

```
r_G^{11}   r_G^{12}
r_G^{21}   r_G^{22}
```

where

- **$r_G^{11}$** : genetic correlation between $b_{X1}$ and $b_{Y1}$
- **$r_G^{22}$** : genetic correlation between $b_{X2}$ and $b_{Y2}$
- **$r_G^{12}$** : genetic correlation between $b_{X1}$ and $b_{Y2}$
- **$r_G^{21}$** : genetic correlation between $b_{Y1}$ and $b_{X2}$

Here $b_{X1}, b_{Y1}, b_{X2}, b_{Y2}$ denote the vectors of SNP effect estimates derived from GWAS summary statistics.

This 2×2 correlation structure can reveal **asymmetric genetic architectures**, which may arise from directional genetic effects or sample-specific heterogeneity.

---

# Required input files

2×2r analysis requires GWAS summary statistics for **two traits in two samples**, together with an LD reference panel.

## GWAS summary statistics

Four GWAS summary statistics files are required:

```
traitX_sample1.sumstats.gz
traitY_sample1.sumstats.gz
traitX_sample2.sumstats.gz
traitY_sample2.sumstats.gz
```

These correspond to the effect vectors

```
b_{X1}, b_{Y1}, b_{X2}, b_{Y2}
```

Each summary statistics file should contain the following fields:

```
SNP
A1
A2
beta
se
p
N
```

The format is the same as that used for standard HDL genetic correlation analysis.

---

## LD reference panel

An LD reference panel is required to account for linkage disequilibrium between SNPs.

Example reference files:

```
LD reference matrix
SNP list
```

These are identical to those used in the standard HDL pipeline.

---

## Sample size information

Sample sizes for each GWAS are required:

```
N_{X1}
N_{Y1}
N_{X2}
N_{Y2}
```

where

- **$N_{X1}$** : sample size for trait $X$ in sample 1
- **$N_{Y1}$** : sample size for trait $Y$ in sample 1
- **$N_{X2}$** : sample size for trait $X$ in sample 2
- **$N_{Y2}$** : sample size for trait $Y$ in sample 2

---

# Running 2×2r analysis

Example command:

```
Rscript HDL.2x2r.R \
  --gwasX1 traitX_sample1.sumstats.gz \
  --gwasY1 traitY_sample1.sumstats.gz \
  --gwasX2 traitX_sample2.sumstats.gz \
  --gwasY2 traitY_sample2.sumstats.gz \
  --ld LD_reference \
  --out 2x2r_results
```

Arguments:

```
--gwasX1   GWAS summary statistics for trait X in sample 1
--gwasY1   GWAS summary statistics for trait Y in sample 1
--gwasX2   GWAS summary statistics for trait X in sample 2
--gwasY2   GWAS summary statistics for trait Y in sample 2
--ld       LD reference panel
--out      output prefix
```

---

# Output files

The main output file:

```
2x2r_results.txt
```

Example output:

| parameter | estimate | se | p |
|----------|----------|----|---|
| $r_G^{11}$ | 0.32 | 0.05 | 2e-10 |
| $r_G^{12}$ | 0.41 | 0.06 | 1e-8 |
| $r_G^{21}$ | 0.18 | 0.05 | 5e-4 |
| $r_G^{22}$ | 0.29 | 0.04 | 3e-12 |

Definitions:

- **$r_G^{11}$** : correlation between $b_{X1}$ and $b_{Y1}$
- **$r_G^{22}$** : correlation between $b_{X2}$ and $b_{Y2}$
- **$r_G^{12}$** : correlation between $b_{X1}$ and $b_{Y2}$
- **$r_G^{21}$** : correlation between $b_{Y1}$ and $b_{X2}$

---

# Derived statistics

Additional statistics can be derived from the 2×2r structure.

## Directional difference

Directional asymmetry can be assessed by comparing the two cross-sample correlations:

```
Δ = r_G^{12} − r_G^{21}
```

If

```
r_G^{12} ≈ r_G^{21}
```

the structure is symmetric.

If

```
r_G^{12} ≠ r_G^{21}
```

the pattern suggests directional asymmetry in the genetic architecture.

---

## Sample similarity

Sample similarity for each trait can be evaluated as

```
r_G^{X} = corr(b_{X1}, b_{X2})
r_G^{Y} = corr(b_{Y1}, b_{Y2})
```

These statistics measure the genetic similarity between the two samples for trait $X$ and trait $Y$, respectively.

Large differences between $r_G^{X}$ and $r_G^{Y}$ may indicate heterogeneity between cohorts.

---

# Interpretation of results

Typical patterns include:

### Symmetric pattern

```
r_G^{12} ≈ r_G^{21}
```

This pattern is consistent with shared pleiotropic genetic effects affecting both traits.

---

### Asymmetric pattern

```
r_G^{12} ≠ r_G^{21}
```

This pattern may arise from directional genetic effects or asymmetric genetic architectures across samples.

---

# Relationship to traditional genetic correlation

Traditional genetic correlation estimates the correlation between two traits **within a single sample**.

2×2r extends this framework by incorporating **two samples and two traits simultaneously**, producing a 2×2 correlation structure:

```
        b_{X2}   b_{Y2}
b_{X1}  r_G^{11} r_G^{12}
b_{Y1}  r_G^{21} r_G^{22}
```

This structure enables the detection of **asymmetries that are not observable in standard genetic correlation analysis**.

---

# Example application

Example use case:

```
UK Biobank sex-stratified GWAS
```

Traits:

```
BMI
asthma
```

Using GWAS summary statistics from two cohorts (e.g., male and female samples), the 2×2r framework estimates

```
corr(b_{BMI,1}, b_{asthma,1})
corr(b_{BMI,1}, b_{asthma,2})
corr(b_{asthma,1}, b_{BMI,2})
corr(b_{BMI,2}, b_{asthma,2})
```

allowing the detection of potential asymmetry in the genetic architecture between the two traits.

---

# Visualization

The results can be visualized as a **2×2 genetic correlation matrix**:

```
        b_{X2}     b_{Y2}
b_{X1}  r_G^{11}   r_G^{12}
b_{Y1}  r_G^{21}   r_G^{22}
```

Heatmaps or matrix plots can help visualize symmetric or asymmetric patterns across trait pairs.

---

# Notes and recommendations

### When to apply 2×2r

2×2r analysis is most informative when

- two traits have available GWAS summary statistics
- the traits are measured in **two comparable cohorts** (e.g., sex-stratified GWAS or independent biobanks)
- sample sizes are sufficiently large for stable genetic correlation estimation

---

### Cohort similarity check

Before interpreting asymmetric patterns, it is recommended to evaluate sample similarity:

```
r_G^{X}
r_G^{Y}
```

If either value is very small, the two cohorts may have substantially different genetic architectures or QC pipelines.

---

### Recommended practice

- Use the same LD reference panel across all analyses
- Ensure SNP alignment across the four GWAS summary statistics
- Apply consistent quality control filters before running 2×2r

These steps help ensure stable and interpretable estimates of the 2×2 genetic correlation structure.