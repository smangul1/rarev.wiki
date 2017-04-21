
```
ls *sra | awk -F "." '{print $1}' >../samples.txt
```


```
while read line;do /u/home/s/serghei/code2/rarev/run_rarev2.sh /u/home/d/dkim/project-zarlab/SRA/data/${line}.sra ${line};done<../samples.txt 
```

**Make sure to use run_rarev2.sh  which uses /u/home/s/shahar/code/sratoolkit.2.8.2-1-ubuntu64/bin. Otherwise doesn't work! 

Make sure to install pysam


to run job array

```
ls run*sh | awk '{i+=1;print "if [ $1 == "i" ];then ./"$1" ;fi"}' > myFunc.sh
chmod 755 *
cp /u/home/s/serghei/code2/rop/source/myFuncFastWrapper.sh ./
qsub -cwd -V -N rarev -l h_data=12G,time=12:00:00 -t 1-844:1 myFuncFastWrapper.sh
```

## Under serghei account 

```
while read line;do /u/home/s/serghei/code2/rarev/run_rarev.sh /u/home/d/dkim/project-zarlab/SRA/data/${line}.sra ${line};done</u/home/d/dkim/project-zarlab/SRA/samples.txt 
```
