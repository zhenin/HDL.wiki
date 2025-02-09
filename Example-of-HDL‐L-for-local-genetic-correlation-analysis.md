
## Introduction 

HDL-L is the local version of high-definition likelihood (HDL) (https://github.com/zhenin/HDL). It is specifically tailored for local heritability and genetic correlation analysis using GWAS summary statistics. As a specialized tool, HDL-L addresses the limitations of global correlation estimates by focusing on localized genetic signals which can differ in direction and magnitude across genomic loci. 

HDL-L is a full likelihood-based method, ensuring precision and computational efficiency. Notably, HDL-L achieves an approximate fifty-fold increase in computational speed compared to LAVA (Local Analysis of [co]Variant Association), facilitating more rapid analyses without sacrificing accuracy. This efficiency is critical for large-scale genomic studies where traditional methods may falter due to computational demands.

HDL-L not only enhances our ability to identify shared genetic pathways but also deepens our understanding of the biological mechanisms that underpin these relationships. By integrating both local and global correlation estimates, HDL-L provides a comprehensive view of pleiotropic genetic architectures, offering insights that are essential for both theoretical research and practical applications in human genomics.

Here is the preprint version of our paper: https://www.researchsquare.com/article/rs-4568593/v1

## System Requirements

HDL-L requires only a standard computer with enough RAM to support the in-memory operations.

### Software requirements

**OS Requirements**
This package is supported for macOS and Linux. 

**R Requirements**
R Dependencies: 
```R
dplyr
data.table
tidyverse
```

## Example

Here, we provide a step-by-step tutorial for running HDL.L in R and terminal. Before you begin your analysis, ensure that you have the necessary resources downloaded, you need to download the reference panel and LD first: 

### Step 1: Reference panel and local region definition

As with HDL, we already prepared the pre-computed reference panel and LD for each region of the European-ancestry population. You can download it from [Zenodo](DOI: 10.5281/zenodo.14825987).

"LDfile.zip": Pre-computed Linkage Disequilibrium (LD) reference data for all genomic local regions. These matrices capture the correlation structure among SNPs and are integral for local heritability and genetic correlation estimation. Also, it includes "HDLL_LOC_snps.RData", a data file containing comprehensive information on all loci.

"bimfile.zip": Corresponding BIM files that list SNP information (e.g., chromosome, position, alleles) which helps to clean the summary statistics data and check if there are multiallelic or duplicated SNPs. These files ensure proper SNP matching, QC, and alignment between the GWAS summary statistics and the LD reference panel.

In addition to the existing HDL-L reference panel, we have developed a new LD reference panel specifically tailored for cis-protein quantitative trait loci (cis-pQTL) analysis. This new panel was constructed using data from the Olink Proteomics proximity extension assay (PEA), focusing on approximately 3,000 proteins in the Olink® Explore panel. It can be downloaded from [Zenodo](https://zenodo.org/records/14209926).

If you want to build a reference panel for your predefined loci, you can use compute_ld_eigen.R ([Zenodo](DOI: 10.5281/zenodo.14825987))

### Step 2: The format of summary statistics

To analyze your data using HDL-L, it is crucial to format your summary statistics correctly. Below are the required columns that your input data file must include:

- `SNP`: SNP ID  
- `A1`: Effect allele  
- `A2`: Reference allele  
- `N`: Sample size  
- `Z`: Z-score  

If `Z` is not available, alternatively, you may provide:  
- `b`: Estimate of marginal effect in GWAS  
- `se`: Standard error of the estimates of marginal effects in GWAS  

If the GWAS is based on logistic regression, `b` should be the logarithm of OR (odds ratio), and `se` is the standard error of log(OR). 

The summary statistics should look like (b and se can be absent in this example since Z is available):

```R
##          SNP A1 A2      N        b       se      Z
## 1  rs3131962  G  A 205475 0.001004 0.004590 0.2187
## 2 rs12562034  A  G 205475 0.005382 0.005011 1.0740
## 3 rs11240779  A  G 205475 0.002259 0.003691 0.6119
## 4 rs57181708  G  A 205475 0.005401 0.005114 1.0562
## 5  rs4422948  G  A 205475 0.005368 0.003604 1.4893
## 6  rs4970383  A  C 205475 0.004685 0.003582 1.3080
```

You can follow the [instruction](https://github.com/zhenin/HDL/wiki/Format-of-summary-statistics) to format raw GWAS summary statistics into HDL input.


### Step 3: Run local HDL-L

#### 3.1 Interactive R Tutorial

##### Single-Region Analysis

```R
# Load required libraries
library(HDL)
library(dplyr)

data(gwas1.HDLL.example)  # For "Trait A"
data(gwas2.HDLL.example)  # For "Trait B"

# Paths to the LD reference and bim files
LD.path  <- "/Path/to/LD/LD.path/"
bim.path <- "/Path/to/bim/bim.path/"

# Load locus information file, e.g. "HDLL_LOC_snps.RData"
load(file.path(LD.path, "HDLL_LOC_snps.RData"))

# Run HDL-L analysis for a single region (chr=1, piece=3)
res.HDLL_single <- HDL.L(
  gwas1.example,        # First GWAS data
  gwas2.example,        # Second GWAS data
  Trait1name = "Trait A",
  Trait2name = "Trait B",
  LD.path    = LD.path,
  bim.path   = bim.path,
  chr        = 1,       # chromosome 1
  piece      = 3,       # region index 3
  N0         = 0
)

# View the single-region results
print(res.HDLL_single)


```

##### Whole-Genome Analysis Template

```R
#load the formatted GWAS summary data
gwas1.df = readRDS("Your/Gwas1/data.rds") # you can also use read.table or fread
gwas2.df = readRDS(("Your/Gwas2/data.rds"))

load(file.path(LD.path, "HDLL_LOC_snps.RData")) # Loads NEWLOC

# (Optional) progress bar setup (if using pbapply or similar)
pb <- progress_bar$new(
    format = "  Processing [:bar] :percent ETA: :eta",
    total = total_iterations, clear = FALSE, width=60
)
# Placeholder: your final results list
res_HDLL_list <- vector("list", length = nrow(NEWLOC))
list_index <- 1

for (i in seq_len(nrow(NEWLOC))) {
  chr   <- NEWLOC$CHR[i]
  piece <- NEWLOC$piece[i]
  
  pb$tick() 
  message(sprintf("Processing chr %d, piece %d", chr, piece))
  
  # Validate that chr and piece are numeric
  if (!is.numeric(chr) || !is.numeric(piece)) {
    stop("Chromosome and piece must be numeric.")
  }
  
  # Try-catch block to continue if errors occur in any region
  tryCatch({
    
    # Run HDL-L for this region
    res <- HDL.L(
      gwas1      = gwas1.df,     # Replace with your loaded data
      gwas2      = gwas2.df,     # Replace with your loaded data
      Trait1name = "Trait A",
      Trait2name = "Trait B",
      LD.path    = LD.path,
      bim.path   = bim.path,
      chr        = chr,
      piece      = piece,
      output.file = "",
      eigen.cut   = 0.99,
      N0          = 0,
      lim         = exp(-18)
    )
    
    # Store the result for this region
    res_HDLL_list[[list_index]] <- res
    list_index <- list_index + 1
    
  }, error = function(e) {
    message(sprintf("Error in chr %d, piece %d: %s", 
      chr, piece, conditionMessage(e)))
    # Optionally log this error to a file or take other actions
  })
}

# Combine all successful results into a single data.table (if any exist)
if (length(res_HDLL_list) > 0) {
  # rbindlist is from data.table
  res_HDLL <- rbindlist(res_HDLL_list, fill = TRUE)
} else {
  warning("No successful HDL.L results to combine.")
  res_HDLL <- data.table() # create an empty data.table
}

# Inspect the final combined results
head(res_HDLL)

```

Alternatively, you can use the mcmapply function from the **parallel** package to significantly expedite the processing.

```R
cores <- 5
process_function <- function(chr, piece) {
  cat("Processing chromosome", chr, "region", piece, "\n")
  tryCatch({
    res <- HDL.L(gwas1.df, gwas2.df, Trait1name = Trait1name, Trait2name = Trait2name,
                 LD.path = LD.path, bim.path = bim.path, chr = chr, piece = piece,
                 output.file = output.file, N0 = N0, lim = lim, Nref = Nref, eigen.cut = eigen.cut)
    return(res)
  }, error = function(e) {
    cat("Error in region", piece, ":", conditionMessage(e), "\n")
    return(data.frame())  # Return an empty data.frame on error to keep the output consistent
  })
}

    results <- mcmapply(process_function, as.numeric(NEWLOC$CHR), as.numeric(NEWLOC$piece), SIMPLIFY = FALSE, mc.cores = cores)

```

#### 3.2 Command-Line Execution


You can execute HDL.L on the entire genome or specific regions to obtain results. It is optimized for parallel processing, allowing users to configure the execution to utilize multiple cores. When utilizing a single core, the typical computational time for analyzing all local regions for two GWAS data sets is estimated at approximately 2.5 hours. Users are encouraged to exploit the parallel processing capabilities of their systems by allocating additional cores, thereby reducing the overall computation time. Detailed procedural guidance is provided in the example below.

##### Example with Real UKBB Data

We provide a real data example from UKBB:
```bash
cd /Path/to/Your/directory/
wget https://broad-ukb-sumstats-us-east-1.s3.amazonaws.com/round2/additive-tsvs/21001_irnt.gwas.imputed_v3.female.tsv.bgz -O 21001_irnt.gwas.imputed_v3.female.tsv.bgz

wget https://broad-ukb-sumstats-us-east-1.s3.amazonaws.com/round2/additive-tsvs/I9_CHD.gwas.imputed_v3.male.tsv.bgz -O I9_CHD.gwas.imputed_v3.male.tsv.bgz



Rscript /Path/to/HDL/HDL.data.wrangling.R \
gwas.file=/Path/to/gwas/21001_irnt.gwas.imputed_v3.female.tsv.bgz \
LD.path=/Path/to/reference/UKB_imputed_SVD_eigen99_extraction \
GWAS.type=UKB.Neale \
output.file=/Path/to/gwas/gwas1 \
log.file=/Path/to/log/gwas1


Rscript /Path/to/HDL/HDL.data.wrangling.R \
gwas.file=/Path/to/gwas/I9_CHD.gwas.imputed_v3.male.tsv.bgz \
LD.path=/Path/to/reference/UKB_imputed_SVD_eigen99_extraction \
GWAS.type=UKB.Neale \
output.file=/Path/to/gwas/gwas1 \
log.file=/Path/to/log/gwas1


Rscript /Path/to/HDL/HDL.L.run.R \
gwas1.df=/Path/to/gwas/gwas1.rds \
gwas2.df=/Path/to/gwas/gwas2.rds \
Trait1name="gwas1" \
Trait2name="gwas2" \
LD.path=/Path/to/LD.path/ \
bim.path=/Path/to/bim.path/ \
N0=0 \
output.file=/Path/to/output/test.raw.gwas.Rout \
type="WG" \
cores=1 \
save.path=/Path/to/save/result/


```

If you only want to run on a specific region, you can run this command

```bash
Rscript /Path/to/HDL/HDL.L.run.R \
gwas1.df=/Path/to/gwas/gwas1.hdl.rds \
gwas2.df=/Path/to/gwas/gwas2.hdl.rds \
Trait1name="gwas1" \
Trait2name="gwas2" \
LD.path=/Path/to/LD.path/ \
bim.path=/Path/to/bim.path/ \
N0=0 \
output.file=/Path/to/output/test.raw.gwas.Rout \
chr=1 \
piece=147 \
cores=1 \
type="region"
save.path=/Path/to/save/result/
```

The results of HDL.L are saved in the save.path as a rda file and here is the output file:

```R
Attaching package: ‘data.table’

The following objects are masked from ‘package:dplyr’:

    between, first, last

Loading GWAS1 ... 
Loading GWAS2 ... 
Processing chromosome 1 region 147 
Analysis starts on Mon Apr 22 00:58:23 2024 
0 SNPs were removed in GWAS 1 due to missing N or missing test statistic.  
0 SNPs were removed in GWAS 2 due to missing N or missing test statistic.  
329 out of 329 (100%) SNPs in reference panel are available in GWAS 1.  
329 out of 329 (100%) SNPs in reference panel are available in GWAS 2.  

Point estimates: 
Heritability of phenotype 1:  8.25e-05 
Heritability of phenotype 2:  2e-04 
Genetic Covariance:  7.40e-05 
Genetic Correlation:  0.6396 


Heritability of phenotype 1:  8.25e-05 ,P:0.0893 
Heritability of phenotype 2:  2e-04 , P:0.00e+00 
Genetic Correlation:  0.6396 (-0.4085,1) 
P:  0.2480275 

Analysis finished at Mon Apr 22 00:58:25 2024 
Saving results ... 
Finished!
```

## Citation

If you use the HDL-L software, please cite:

- Li, Y., Pawitan, Y., & Shen, X. *An enhanced framework for local genetic correlation analysis*. (2024)
- Ning, Z., Pawitan, Y. & Shen, X. *High-definition likelihood inference of genetic correlations across human complex traits*. Nat Genet (2020).

## Contact

- Report bugs by opening a new issue on this GitHub page.
- Send email to the authors: [Yuying Li](mailto:yuying.li@ki.se) or [Xia Shen](mailto:shenx@fudan.edu.cn).
