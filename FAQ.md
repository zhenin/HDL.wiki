## General

**Q.** Are there any presentations or slides about HDL?

**A.** Yes! A short presentation about the main ideas and results of HDL is available [here](https://www.youtube.com/watch?v=Q2VR1iL4l9o&list=PLnJh2XY-rMTnOdlGMEUgJfoS_Uu9Qcun0&index=6&t=0s) from 37 to 49 minutes. The presentation was given at the European Mathematical Genetics Meeting (EMGM) 2020.

A shorter 5-min version is available [here](https://youtu.be/YRwTM4L8EzM). This video was selected to be played on the poster session of the 6th of International Conference of Quantitative Genetics (ICQG6) 2020.  

About the `HDL` software, please find the slides [here](https://www.dropbox.com/sh/5npd4nlwxgi1yf8/AABra8U3KEfZHy3-4XnHS_rAa?dl=0).

##

**Q.** How many samples do I need to estimate r<sub>g</sub> between a pair of traits?

**A.** It largely depends on the traits. For traits with larger signals, such as omics, maybe thousands of individuals are sufficient. However, for complex traits like height and weight, you may need a much larger sample size.  

## 

**Q.** Can `HDL` perform partitioned heritability analysis?

**A.** We are actively working on it. It will be coming soon.  

## Reference panel

**Q.** How can I compute a reference panel with my own data? 

**A.** [Here](Build-a-reference-panel) is the pipeline for reference panel building. There are three key steps:
1) QC and cutting chromosomes into pieces for parallelization; 
2) Computing LD between SNPs using `plink`;
3) Performing eigendecomposition on the LD matrix and taking the leading eigenvalues and correspondent eigenvectors.

##

**Q.** A lot of SNPs in the reference panel are absent in my GWAS. Can I believe HDL results in such a scenario? How should I fix this? 

**A.** All the SNPs in the reference panel are carefully QCed common SNPs (MAF > 5%) in European ancestry. Therefore we expect most of them should be available in current GWASs. As a caveat, `HDL` prints a warning when more than 1% SNPs are absent, which is about 10K SNPs for the imputed panel. **The test statistic in HDL is robust against missing SNPs**. When there are many missing SNPs, HDL becomes more conservative, which means it loses some power but will not generate false-positive results. Therefore no further treatment is needed if the missing rate is mild. However, if many panel SNPs are absent in the GWAS, the point estimate of genetic correlation can be biased. When there are too many missing SNPs, one may consider switching to a smaller reference panel, such as the one with HapMap2 SNPs.

The above results are based on simulations using the 435 pairs of traits in the HDL paper. We set three different SNPs missing rates (1%, 2% and 5%) in each GWAS. 10 simulations were performed for each pair of traits and each level of missing rate. The median HDL results across the 10 simulations were taken as representatives. The simulation results were summarized in the figure below, where the x-axis shows the HDL results without missing SNP, and the y-axis shows the HDL results with missing SNPs.

![HDL.missing.SNPs.sim](https://user-images.githubusercontent.com/28891796/86794713-184eb100-c06d-11ea-8715-40a7d2c614f2.png)



##

**Q.** Can't `HDL` solve the missing SNPs by subsetting the reference LD score matrix?

**A.** We did eigendecomposition on the LD matrices, which makes it difficult to subset. Because a subset of the eigenvector matrix will no longer be a proper eigenvector matrix. 

##

**Q.** I work in mainland China. The Dropbox links for reference panels do not work for me. Is there any way I can access the files?

**A.** We have a copy of the reference panels hosted on Baidu Netdisk:
* [1,029,876 QCed UK Biobank imputed HapMap3 SNPs](https://pan.baidu.com/s/1UXiXvUgmXbMyBf8xLcmTVA). Extraction code: qcwe
* [769,306 QCed UK Biobank imputed HapMap2 SNPs](https://pan.baidu.com/s/1A_6p0UX0mjZ9IIr2_grNvg). Extraction code: 86fg
* [307,519 QCed UK Biobank Axiom Array SNPs](https://pan.baidu.com/s/1Gkbkm0Iv2bWGKS7mdUGwNQ). Extraction code: 8wrb

## r<sub>g</sub> estimation

**Q.** The r<sub>g</sub> is estimated to be above 1 or below -1. What is going on?

**A.** The estimated r<sub>g</sub> is a combination of the real r<sub>g</sub> and variation. When the real r<sub>g</sub> is close to the boundary (-1 or 1) and/or variation is large, the estimated r<sub>g</sub> can go beyond the boundary. In r<sub>g</sub> estimation, some common reasons generating large variation are: 
1) at least one of the h<sup>2</sup> estimates is very low; 
2) small sample size;
3) many SNPs in the reference panel are absent in one of the two GWASs;
4) there is a severe mismatch between the GWAS population and the population for computing reference panel.

## h<sup>2</sup> estimation

**Q.** How do `HDL` h<sup>2</sup> estimations compare to those by `LDSC` or linear mixed model (LMM)?

**A.** As r<sub>g</sub> estimation, h<sup>2</sup> estimated by `HDL` is similar with `LDSC` results but more accurate. As an example, we extracted LMM estimates of h<sup>2</sup> of 41 continuous traits in UK Biobank from [Gene ATLAS](http://geneatlas.roslin.ed.ac.uk/). The h<sup>2</sup> estimates given by `HDL` and `LDSC` are similar **(A)**. Nevertheless, the `HDL` estimates are closer to LMM results **(B)** than `LDSC` estimates do **(C)**, suggesting potential underestimated h<sup>2</sup> by LDSC.

![HDL_LDSC_vs_LMM_ukbb_h2_41traits_2](https://user-images.githubusercontent.com/28891796/86263141-17c39f80-bbc1-11ea-9a04-b3395ac445fc.jpeg)


##

**Q.** Why do I get h<sup>2</sup> = 0?

**A.** This may due to
1) the true h<sup>2</sup> is very low; 
2) small sample size;
3) many SNPs in the reference panel are absent in one of the two GWASs;
4) there is a severe mismatch between the GWAS population and the population for computing reference panel.

##

**Q.** I run multiple `HDL` between one trait and multiple traits. Why do I get different h<sup>2</sup> estimates for that trait?

**A.** This may due to
1) different SNPs in the reference panel are absent in different GWASs;
2) different `eigen.cut` was used. Please see [here](https://github.com/zhenin/HDL/wiki/Syntax-and-results-of-HDL) for more details about `eigen.cut`.R users can check `eigen.use` in the output object to find which `eigen.cut` was used.

##

**Q.** Why does the `- h2*lam/Nref` term appear in `llfun` function but not in the Supplementary Information of HDL paper?

**A.** This is something we developed after the published Supplementary Information of the HDL paper. As `Nref` is normally a large quantity, it is, in theory, negligible. The detailed derivation is given below.

Given the reference population with size $N_{ref}$, we have
```math
\sum_{k=1}^M \operatorname{Cov}[\hat{r}_{jk}, \hat{r}_{j'k}] \approx \frac{M}{N_{ref}} r_{jj'},
```
based on **Eq. (5)** of the [Supplementary Notes](https://static-content.springer.com/esm/art%3A10.1038%2Fs41588-020-0653-y/MediaObjects/41588_2020_653_MOESM1_ESM.pdf) of the HDL paper. In practice, we can approximate the element $l_{jj'}$ in the $\symbf{L}$ matrix as follows:
```math
\begin{aligned}
l_{jj'} &= \sum_{k=1}^M r_{jk}r_{kj'} = \sum_{k=1}^M \left[\operatorname{E}[\hat{r}_{jk}]\operatorname{E}[\hat{r}_{j'k}]\right] \\

&= \sum_{k=1}^M\left[\operatorname{E}[\hat{r}_{jk}\hat{r}_{j'k}] - \operatorname{Cov}[\hat{r}_{jk}, \hat{r}_{j'k}]\right] \\

&= \operatorname{E}\left[ \sum_{k=1}^M[\hat{r}_{jk} \hat{r}_{j'k}] \right] - \sum_{k=1}^M \operatorname{Cov}[\hat{r}_{jk}, \hat{r}_{j'k}] \\

& \approx r_j'r_{j'} - \frac{M}{N_{ref}}r_{jj'}.
\end{aligned}
```
Therefore, the $\symbf{\Sigma}$ matrix in the HDL model becomes
```math
\begin{aligned}
\symbf{\Sigma} &= \frac{Nh^2}{M}\symbf{L} + \symbf{R} \\
&=\frac{Nh^2}{M}\symbf{R}'\symbf{R} {\color{red} -\frac{Mh^2}{N_{ref}}\symbf{R}} + \symbf{R}\\
\end{aligned}
```
where ${\color{red} -\frac{Mh^2}{N_{ref}}\symbf{R}}$ corresponds to the `- h2*lam/Nref` term in the currently implemented `llfun` function.

Although this additional term seems to be negligible, we did find that the inclusion of this term could result in even better efficiency for the estimation of e.g., the genetic correlation parameter.