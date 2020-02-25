If you are reading the document, you should start getting familiar with `HDL` because you have tried it on previous examples (another possibility is you just skip the examples as you really want to see how `HDL` works in real situations, which is OK). On this page, we will go on a safari from downloading GWAS summary statistics to getting the final `HDL` results. 

Same as previous examples, we illustrate the use of `HDL` by estimating the genetic correlation between **birth weight** and **type 2 diabetes** based on the summary statistics from [the Neale Lab round 2 GWAS of UK Biobank](https://docs.google.com/spreadsheets/d/1kvPoupSzsSFBNSztMzl04xMoSC3Kcx3CrjVf4yBmESU/edit?ts=5b5f17db#gid=227859291).

To get more accurate results, in this example, we will use HDL with [the pre-computed imputed reference panel](Reference-panels#1029876-qced-uk-biobank-imputed-hapmap3-snps), which includes 1,029,876 QCed UK Biobank imputed HapMap3 SNPs. Before we start, it is recommended to buckle up (i.e. download the reference panel).

Downloading GWAS summary statistics
----------------------------------------

The first step is to download the GWAS summary statistics by 
```
wget https://www.dropbox.com/s/web7we5ickvradg/20022_irnt.gwas.imputed_v3.both_sexes.tsv.bgz?dl=0 \
-O /Path/to/gwas1/20022_irnt.gwas.imputed_v3.both_sexes.tsv.bgz
wget https://www.dropbox.com/s/0cjl1yv2dm1ipf2/20002_1223.gwas.imputed_v3.both_sexes.tsv.bgz?dl=0 \
-O /Path/to/gwas2/20002_1223.gwas.imputed_v3.both_sexes.tsv.bgz
```
The correct MD5 hash should be `750bae5b2e52a6983f0b6f52311835fe` and `5f884b01d9cb53e3b6a129d78a896f82` respectively. The size of each compressed GWAS file is around 500 MB.

You can then unzip the files by
```
mv /Path/to/gwas1/20022_irnt.gwas.imputed_v3.both_sexes.tsv.bgz \
/Path/to/gwas1/20022_irnt.gwas.imputed_v3.both_sexes.tsv.gz
gunzip /Path/to/gwas1/20022_irnt.gwas.imputed_v3.both_sexes.tsv.gz

mv /Path/to/gwas2/20002_1223.gwas.imputed_v3.both_sexes.tsv.bgz \
/Path/to/gwas2/20002_1223.gwas.imputed_v3.both_sexes.tsv.gz
gunzip /Path/to/gwas2/20002_1223.gwas.imputed_v3.both_sexes.tsv.gz
```


Preparing input data for `HDL`
----------------------------------------

Next, we should transform the raw GWAS summary statistics to [the format](https://github.com/zhenin/HDL#what-data-are-required) that `HDL` can read. The transformed data should include 
Current work for Neale lab GWAS, others testing


Running `HDL` and get results
----------------------------------------
