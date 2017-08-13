# Process vep

```
python /u/home/s/serghei/code/rarev/analysis/vep/vep2category.py chr1.positions_splitbc.FREQ.singleton.vep chr1.positions_splitbc.FREQ.singleton.vep2
```


```

cat *vep2 >/u/home/s/serghei/project/CONVERGE_rare_variants/results_11257/chr1/vep/chr1_vep2.txt
cat *vep >/u/home/s/serghei/project/CONVERGE_rare_variants/results_11257/chr1/vep/chr1_vep.txt
```


# Install

- download from github, https://github.com/Ensembl/ensembl-vep
- install, chose option homo_sapiens_merged_vep_89_GRCh38.tar.gz - DOESN'T work on ODA - taking to long
- Get database manually as decribed here, http://www.ensembl.org/info/docs/tools/vep/script/vep_cache.html
- Save it to  /nfs/home/smangul/Homo_sapiens

# Notes VEP
- Remember to use --merged when running the VEP with this cache!