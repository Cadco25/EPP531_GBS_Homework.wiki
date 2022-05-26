1. Align _Solenopsis_ reads to the _Solenopsis_ genome with BWA

First I will make a new directory for the bwa results.
```
mkdir 2_bwa
```
Next, I will link to the indexed solenopsis reference genome.

```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
ln -s /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/genome/* .
```

Now I can link my fastq file to the 2_bwa directory and align it to the reference genome.

```
cd ../
ln -s ../1_fastqc/SRR6922278_1.fastq

bwa mem -t 6 \
solenopsis_genome_index/UNIL_Sinv_3.0.fasta \
SRR6922278_1.fastq \
| samtools view -bSh \
| samtools sort  \
-@ 6 \
-o SRR6922278_sorted.bam
```

Now I can generate stats on the bam file.

```
samtools flagstat SRR6922278_sorted.bam > SRR6922278_sorted.stats
```

Now I can calculate the percentage of reads that mapped.

```
spack load bc%gcc@8.4.1
# divide by 4 because this is not a paired end read
echo $(cat SRR6922278_sorted.bam | wc -l)/4 | bc
# 1223105
# divide this number with the number provided by flagstat, that will be your % mapped
# 1223105/1225376 = 0.998 x 100 = 99.8% 
```