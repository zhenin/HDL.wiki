In this example, we will illustrate the use of HDL with an [imputed reference panel](Reference-panels#1029876-qced-uk-biobank-imputed-hapmap3-snps). The example files `gwas1.imputed.example` and `gwas2.imputed.example` can be downloaded [here](https://www.dropbox.com/sh/tdue80pjng9c45a/AACK4vyWgHLKPNL1JB6hWOD9a?dl=0). You can choose either `.rds` or `.txt` files.

Data description
----------------------------------------
* `gwas1.imputed.example`

   This data are based on the summary statistics from [the Neale Lab round 2 GWAS of UK Biobank](https://docs.google.com/spreadsheets/d/1kvPoupSzsSFBNSztMzl04xMoSC3Kcx3CrjVf4yBmESU/edit?ts=5b5f17db#gid=227859291) of **birth weight**. Results for 1,029,876 SNPs on `HDL` [imputed reference panel](Reference-panels#1029876-qced-uk-biobank-imputed-hapmap3-snps) were extracted and stored in the file.


* `gwas2.imputed.example`

   These data are based on the summary statistics from [the Neale Lab round 2 GWAS of UK Biobank](https://docs.google.com/spreadsheets/d/1kvPoupSzsSFBNSztMzl04xMoSC3Kcx3CrjVf4yBmESU/edit?ts=5b5f17db#gid=227859291) of **type 2 diabetes**. Results for 1,029,876 SNPs on `HDL` [imputed reference panel](Reference-panels#1029876-qced-uk-biobank-imputed-hapmap3-snps) were extracted and stored in the file.

Estimating genetic correlation using HDL with an array reference panel
----------------------------------------

The syntax for the imputed reference panel is the same as the syntax for the array reference panel, which is described in [instruction of syntax](Syntax-and-results-of-HDL). Computation should take 15-20 minutes without parallelism. With 4 cores, it takes around 5 minutes.

#### Command line user

``` 
Rscript /Path/to/HDL/HDL.run.R \
gwas1.df=/Path/to/gwas1/gwas1.imputed.example.rds \
gwas2.df=/Path/to/gwas2/gwas2.imputed.example.rds \
LD.path=/Path/to/reference/UKB_imputed_SVD_eigen99_extraction \
output.file=/Path/to/output/test.Rout
```

#### R user

``` r
gwas1.df <- readRDS("/Path/to/gwas1/gwas1.imputed.example.rds")
gwas2.df <- readRDS("/Path/to/gwas2/gwas2.imputed.example.rds")
LD.path <- "/Path/to/reference/UKB_imputed_SVD_eigen99_extraction"
res.HDL <- HDL.rg(gwas1.df, gwas2.df, LD.path)
res.HDL
```

HDL results
----------------------------------------

For how to read `HDL` output, please refer to the [instruction](Syntax-and-results-of-HDL#reading-hdl-results) on the wiki. Comparing with [the `HDL` results based on array reference panel](Example-of-HDL-with-an-array-reference-panel#hdl-results), imputed-panel-based `HDL` provides more accurate results with lower standard error.
 
```
Function arguments:
gwas1.df=/Path/to/gwas1/gwas1.imputed.example.rds
gwas2.df=/Path/to/gwas2/gwas2.imputed.example.rds
LD.path=/Path/to/reference/UKB_imputed_SVD_eigen99_extraction
output.file=/Path/to/output/test.Rout

HDL: High-definition likelihood inference of genetic correlations (HDL)
Version 1.3.2 (2020-06-06) installed
Author: Zheng Ning, Xia Shen
Maintainer: Zheng Ning <zheng.ning@ki.se>
Tutorial: https://github.com/zhenin/HDL
Use citation("HDL") to know how to cite this work.

Analysis starts on Sat Jun  6 22:28:56 2020 
1029876 out of 1029876 (100%) SNPs in reference panel are available in GWAS 1.
1029876 out of 1029876 (100%) SNPs in reference panel are available in GWAS 2.

Integrating piecewise results
Continuing computing standard error with jackknife


Heritability of phenotype 1:  0.1241 (0.0056) 
Heritability of phenotype 2:  0.01 (0.0011) 
Genetic Covariance:  -0.0067 (0.0013) 
Genetic Correlation:  -0.1899 (0.0383) 
P:  6.97e-07

Analysis finished at Sat Jun  6 22:40:45 2020
The results were saved to /Path/to/output/test.Rout
```
