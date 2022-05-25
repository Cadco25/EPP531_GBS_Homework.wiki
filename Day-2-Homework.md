3. On Centaur, create a new directory
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/
mkdir cday11-hw
```

4. Symbolically link to the assigned _solenopsis_ read set (mine is SRR6922278, and the sample is from El Recreo)
```
mkdir 1_fastqc
ln -s ../../../raw_data/Solenopsis_invicta/*22278* .
```
5. Run fastqc on the data 

First, load fastqc
```
spack load fastqc
```
Now run fastqc. 
```
mkdir results
fastqc -t 6 -o results SRR6922278_1.fastq
```
Copy the results back to `/pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/fastqc`

```
cd results
cp * /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/fastqc
```
Because of curiosity, I am going to copy the fastqc html to my local machine and take a look. 
```
scp cday11@centaur.ag.utk.edu:/pickett_shared/teaching/EPP531_May2022/analyses/cday11-hw/1_fastqc/results/SRR6922278_1_fastqc.html .
```
Sequence quality looks good!
![image](https://user-images.githubusercontent.com/66843514/170368284-59501439-c508-4f3f-8929-84cc5a365c08.png)

There does appears to be a problem with duplicate sequences.
![image](https://user-images.githubusercontent.com/66843514/170368357-28e67c05-f82e-4a97-b0a7-51b6062e62ad.png)


 
