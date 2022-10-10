# 1. Preparing to run FastQC
Before getting started on the FastQC analysis, we must make our test directory.

To begin, `cd` into `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2`and create your own test directory `mkdir <yourusername>`.

Next, we need to go into our test directory.

```
cd <yourusername>
```
Now that we are in our personal test folder, we need to make a directory for the FastQC analysis. 

```
mkdir fastqc
```
```
cd fastqc
```
Next, we must access the raw data within the Sphinx server. We can do this through the use of a soft link. The raw data we need is located in: `/pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta_test2` Now that we are in the correct directory, we can move the fastq files to the fastqc directory we made. This can be done using `*.fastq`. Utilizing the `*` function will allow us to move all 4 fastq files into our directory. Adding a `.` at the end of the link will bring the fastq files into our current directory.

```
ln -s ../../../raw_data/solenopsis_invicta_test2/*.fastq .
```
If this step is done correctly, all 4 fastq files will appear in your personal fastQC directory. Confirm the code ran correctly by using the `ls` command.

# 2. Running FastQC
To begin running FastQC, we must first use spack to load it. 

```
spack load fastqc
```