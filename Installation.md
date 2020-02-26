Firstly you need an R (version &gt;= 3.1.1) in your computer. If you have not installed R, you can easily download and install it from <https://cran.r-project.org/>.

#### Command line user

In order to download the R package `HDL` and related scripts, you can clone `HDL` repository and then install it using `HDL.install.R`:

``` r
git clone https://github.com/zhenin/HDL
cd HDL
Rscript HDL.install.R
```

Once the installation has completed, you can print out the version information by running `HDL.run.R` without any argument:

``` r
Rscript HDL.run.R
```

    ## HDL: High-definition likelihood inference of genetic correlations
    ## (HDL)

    ## Version 1.1 (2020-02-17) installed

    ## Author: Zheng Ning, Xia Shen

    ## Maintainer: Zheng Ning <zheng.ning@ki.se>

    ## Tutorial: https://github.com/zhenin/HDL

    ## Use citation("HDL") to know how to cite this work.

#### R user

You can use the `install_github` function in `devtools` package to install `HDL` from Github:

``` r
library(devtools)
install_github("zhenin/HDL/HDL")
```

and load the package via:

``` r
library(HDL)
```
