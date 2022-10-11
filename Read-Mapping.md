For the third step, we will be mapping our reads back to a genome.

# Burrow's Wheeler Alignment (BWA) 
Before we begin, ensure you are in the correct directory: `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/<yoursusername>/`. Now that we are in our personal directory, we need to make a directory for the BWA analysis.

```
mkdir bwa
cd bwa
```
There are two necessary packages we need for the BWA analysis. Before we begin let's load the BWA and samtools packages. Be sure to load the specific version of samtools needed for this this analysis. 

```
spack load bwa
spack load samtools@1.9%gcc@8.4.1
```

Now we need to link our reference genome and the indexed reference genome. We need to put these in their own directory.
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
ln -s ../../../../raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta* .
```
Next, we need to link our trimmed files into the `bwa` directory.
```
cd ../
cd bwa
ln -s ../skewer/*trimmed.fastq .
```
Before continuing, we need to check that everything moved correctly. We can use the `ls` command to do this. 

Next, we need to write a for loop to run the BWA analysis. This will output a SAM file and we will convert to a BAM file. 
```
for b in *trimmed.fastq
do
    BASE=$( basename $b | sed 's/-trimmed.fastq//g')
    echo $BASE

    bwa mem -t 3 \
    solenopsis_genome_index/UNIL_Sinv_3.0.fasta \
   $BASE-trimmed.fastq \
    | samtools view -bSh \
    | samtools sort \
    -@ 3 -m 4G \
    -o $BASE-sorted.bam
done
```
We should now have sorted BAM files. We can use the `samtools flagstat` command. We can do this individually per sample.

```
samtools flagstat <samplename>-sorted.bam > <samplename>-sorted.stats
```
This step will give us our stats files that we can use the `cat` command to open. This will give us information on the samples. We can also use the `bc` command to find more information. First, we need to `cat` the files and get the number of reads mapped.
```
cat <samplename>_sorted.stats
```
We should now have our mapped and supplementary reads written down. Since the `bwa` command can be inaccurate, we need to know how many of the reads were actually mapped. This can be done by looking at the trimmed samples.
```
spack load bc%gcc@8.4.1
```
```
echo $(cat <samplename>-trimmed.fastq | wc -l)/4 | bc
```
echo $(cat SRR6922185-trimmed.fastq | wc -l)/4 | bc*******