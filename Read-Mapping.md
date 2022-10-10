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
ln -s ../../../raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta* .
```
Next, we need to link our trimmed files into the `bwa` directory.
