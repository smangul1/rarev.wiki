
```
ls *sra | awk -F "." '{print $1}' >../samples.txt
```


```
while read line;do /u/home/s/serghei/code2/rarev/run_rarev.sh /u/home/d/dkim/project-zarlab/SRA/data/${line}.sra ${line};done<../samples.txt 
/u/home/d/dkim/project-zarlab/SRA/data/SRR2113280.sra
```
