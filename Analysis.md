# Plan

## QC
- error rate across 2K 100G samples
- Downsample 1000G 1.7x and run rarev 
- how many reads are lost which support the variants


## Apply
- apply for WGS UK10K 4x
- apply rarev on Netherlands - high coverage (45x?)

# Compare
```
Compare to EXAC : number of variants per gene
```

## Case Control 
- synonymous vs non-synonymous 
- loss of function
- see if all the genes from the brain have variants. Take list from GTEX under certain threshold 
- regression with various covariates like batch, PCs, GC, lowcov, %mapped 
- hypergeometric test using normal, ksi{?} test

## Intergenic/introns
- take 1000G WGS and get % by category 
- intron = intergenic, coverage



## Hypervariable distribution

The number of expected rare variants under that null hypothesis that alleles are randomly distributed between case controls. This null distribution is derived from multivariate hypergeometric distribution 

The expected probability P_g,k for a variant to be observed in k copies in group if individuals of sample size N_g and to be absent in individulas from G2 size N_j

P_p,k=2N_p

https://books.google.com/books?id=yYFgCgAAQBAJ&pg=PA232&lpg=PA232&dq=hypergeometric+number+of+variants&source=bl&ots=SnyTr3iyDS&sig=1c5NtUWHJgIZCd8MJ3F3Zem6Wi4&hl=en&sa=X&ved=0ahUKEwjr46G34fjUAhUP4WMKHZxuAEcQ6AEIQjAE#v=onepage&q=hypergeometric%20number%20of%20variants&f=false




# Number of variants per gene

- Identify genes with low rates of variants – is this the same set of genes found in Exac?

###ENSEMBL 

- get gene names and corresponding transcripts
```
awk -F "gene_name" '{print $2}' Homo_sapiens.GRCh38.79.gtf | awk -F ";" '{print $1}' | sed 's/\"//g' >t1
```



### EXAC

/u/home/s/serghei/project/CONVERGE/exac_2015/ExAC.r0.3.1.sites.vep_vPerG.txt

```
python /u/home/s/serghei/code/rarev/exac/vcf2gene.py ExAC.r0.3.1.sites.vep.vcf ExAC.r0.3.1.sites.vep_vPerG.txt
Open ExAC.r0.3.1.sites.vep.vcf



Total of reads used 9362318
```

- Number of genes involved
```
25547 ExAC.r0.3.1.sites.vep_vPerG.txt
```