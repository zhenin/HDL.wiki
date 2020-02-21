The eigenvalues and eigenvectors of LD matrices are essential input of `HDL`. For the European-ancestry population, we have computed these from 336,000 Genomic British individuals in UK Biobank. You can download these pre-computed reference files from the links below. Two sets of reference panel are provided:

*   1,029,876 QCed UK Biobank imputed HapMap3 SNPs. The size is about 32 GB after extraction. Although it takes more time, using the imputed panel provides more accurate estimates of genetic correlations. Therefore if your GWAS includes most of the HapMap3 SNPs, we recommend the usage of the imputed reference panel. You can download it [here](https://www.dropbox.com/s/trhbeg8vvx0zhdx/UKB_imputed_SVD_eigen99_extraction.tar.gz?dl=0). Because the file size is large, in case of unstable internet connection, it is much more reliable to download the file using `wget`:
```
wget.exe -c -t 1 https://www.dropbox.com/s/trhbeg8vvx0zhdx/UKB_imputed_SVD_eigen99_extraction.tar.gz?dl=0 --no-check-certificate -O \Your\path\UKB_imputed_SVD_eigen99_extraction.tar.gz
```
If the downloading interrupts or gets stuck for a while, you can rerun above command to continue downloading. When the file has finished downloading, you can check its MD5 hash to make sure the downloaded file is complete. On Linux, you can use:
```
test
```

* 307,519 QCed UK Biobank Axiom Array SNPs. The size is about 7.5 GB after unzipping. You can download it [here](https://www.dropbox.com/s/t74qqnhlprd1uex/HDL_UKB_array_eigen90_reference.zip?dl=0). 

