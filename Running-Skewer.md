# 1. Data Preparation
Before we get started running Skewer, we need to `cd` into our personal test 2 directory. `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/<yourusername>`. Next, we must create a new directory for Skewer.
```
mkdir skewer
```
```
cd skewer
```
Now we must soft link the fastq files into our new skewer directory.

```
ln -s ../../../raw_data/solenopsis_invicta_test2/*.fastq .
```
# 2. Running Skewer
Since Skewer is locally installed on Sphinx, unlike fastqc,  we do not have to use spack to load the software. 
Before we run Skewer on our data, we need to think about what we viewed in the html files. For the most part our data seems to be very high quality. This allows us to make decisions in the filtering parameters we will use 
```
/sphinx_local/software/skewer/skewer -t 2 -l 94 -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG -Q 30 <your subset> -o <outfile name>
```
