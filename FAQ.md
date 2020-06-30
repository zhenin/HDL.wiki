**Q.** Are there any slides about `HDL` software?

**A.** Yes! Please find the slides [here](https://www.dropbox.com/sh/5npd4nlwxgi1yf8/AABra8U3KEfZHy3-4XnHS_rAa?dl=0).

##

**Q.** How can I compute a reference panel with my own data? 

**A.** We will add this feature soon (I am busy in preparing my thesis defense currently!). The computation for the reference panel is intensive, which requires hundreds of core hours. There are three key steps:
1) QC and cutting chromosomes into pieces for parallelization; 
2) Computing LD between SNPs using `plink`;
3) Performing eigendecomposition on the LD matrix and taking the leading eigenvalues and correspondent eigenvectors.

##

**Q.** How many samples do I need to estimate r<sub>g</sub> between a pair of traits?

**A.** It largely depends on the traits. For traits with larger signals, such as omics, maybe thousands of individuals are sufficient. However, for complex traits like height and weight, you may need a much larger sample size.  


##

**Q.** The r<sub>g</sub> is estimated to be above 1 or below -1. What is going on?

**A.** The estimated r<sub>g</sub> is a combination of the real r<sub>g</sub> and variation. When the real r<sub>g</sub> is close to the boundary (-1 or 1) and/or variation is large, the estimated r<sub>g</sub> can go beyond the boundary. In r<sub>g</sub> estimation, some common reasons generating large variation are: 
1) at least one of the h<sup>2</sup> estimates is very low; 
2) small sample size;
3) many SNPs in the reference panel are absent in one of the two GWASs;
4) there is a severe mismatch between the GWAS population and the population for computing reference panel.

## 

**Q.** Why do I get h<sup>2</sup> = 0?

**A.** This may due to
1) the true h<sup>2</sup> is very low; 
2) small sample size;
3) many SNPs in the reference panel are absent in one of the two GWASs;
4) there is a severe mismatch between the GWAS population and the population for computing reference panel.

