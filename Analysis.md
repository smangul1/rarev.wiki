# Number of variants per gene

## ENSEMBL 

- get gene names and corresponding transcripts
```
awk -F "gene_name" '{print $2}' Homo_sapiens.GRCh38.79.gtf | awk -F ";" '{print $1}' | sed 's/\"//g' >t1
awk -F "transcript_id" '{print $2}' Homo_sapiens.GRCh38.79.gtf | awk -F ";" '{print $1}' | sed 's/\"//g' >t2
paste t1 t2 >Homo_sapiens.GRCh38.79_geneName_transcriptID.txt
awk '{if ($2!="") print }' Homo_sapiens.GRCh38.79_geneName_transcriptID.txt >Homo_sapiens.GRCh38.79_geneName_transcriptID.txt2 
mv Homo_sapiens.GRCh38.79_geneName_transcriptID.txt2 Homo_sapiens.GRCh38.79_geneName_transcriptID.txt
awk '{print $1","$2}' Homo_sapiens.GRCh38.79_geneName_transcriptID.txt >Homo_sapiens.GRCh38.79_geneName_transcriptID.txt2 
sort Homo_sapiens.GRCh38.79_geneName_transcriptID.txt | uniq >Homo_sapiens.GRCh38.79_geneName_transcriptID.txt2
--> 59074 genes, 213,622 transcripts
--> /u/home/s/serghei/project/Homo_sapiens/Ensembl/Homo_sapiens.GRCh38.79_geneName_transcriptID.txt : DDX11L1         ENST00000456328
```

```
genes chr1
awk '{if ($1==1) print }' Homo_sapiens.GRCh38.79.gtf | awk -F "gene_name" '{print $2}' | awk -F ";" '{print $1}' | sed 's/\"//g' | sort | uniq >Homo_sapiens.GRCh38.79_geneName_chr1.txt
```



## CONVERGE

```
awk -F ";" '{print $3}' chr1_vep2.txt | sort | uniq -c >chr1_vep2_VperG.txt
/u/home/s/serghei/project/CONVERGE_rare_variants/results_11257/chr1/vep
7294 chr1_vep2_VperG.txt - gene with at least one variant 
awk '{print $1","$2}' chr1_vep2_VperG.txt >chr1_vep2_VperG.txt2
mv chr1_vep2_VperG.txt2 chr1_vep2_VperG.txt
```
- From transcripts to genes. Some genes are not part of gtf. Need to download new gtf. For example ENST00000631494/MEMSAT3


```
python /u/home/s/serghei/code/rarev/analysis/vep/vep2genes.py chr1_vep2_VperG.txt chr1_vep2_VperG_summary.txt
```

## Compare
- Identify genes with low rates of variants – is this the same set of genes found in Exac?

```
python ~/code/rarev/analysis/vep/compare_geneList.py chr1_vep2_VperG_summary.txt  ~/project/CONVERGE/exac_2015/ExAC.r0.3.1.sites.vep_vPerG.txt chr1_exac_vs_converge_VperG.txt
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