RAREV required the following tags to be present in BAM file. 


If the tags are not present you can get error of this kind 

```
KeyError: "tag 'MD' not present"
```

We suggest remapping the reads using the latest version of BWA.  In case you don't have original fastq file, you can convert reads into FASTQ format using this command 

```
samtools bam2fq in.bam >in.fastq
```
