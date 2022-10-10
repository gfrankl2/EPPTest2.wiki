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
Before we run Skewer on our data, we need to think about what we viewed in the html files. For the most part our data seems to be very high quality. This allows us to make decisions in the filtering parameters we will use. Below is an example if running the command on a single sample.

```
/sphinx_local/software/skewer/skewer -t 2 -l 94 -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG -Q 30 <your subset> -o <outfile name>
```
* `-t` stands for number of threads used by this command
* `-l` stands for minimum length of sequence we want to keep in our analyses
* `-Q` is the minimum mean quality score of the sequence
* `-x` is the 3' end adapter sequence

For test 2 we have 4 samples, so the above command for a single sample would be to time consuming. Instead, we will need to utilize a for loop to run all 4 samples much more easily. We can write a for loop to find files ending in _1.fastq, and remember the sample name (BASE). Then, the code will loop through all 4 samples. 

```
for f in *fastq
do
	BASE=$( basename $f | sed 's/_1.fastq//g')
	echo $BASE

	/sphinx_local/software/skewer/skewer \
	-t 2 -l 95 -Q 30 \
	-x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
	$f -o $BASE 
done
```
After the loop has ran, you should have samples in the skewer directory that end in -trimmed.log and -trimmed.fastq. We now need to ensure the trimming and filtering worked. This can be done by running fastq and using `scp` to copy them to our Desktop again. 
```
fastqc *trimmed.fastq
```
Now we once again have .html files that we can open on our personal computer. Open a new terminal and `cd` into Desktop
```
scp '<yourusername>@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/<yourusername>/skewer/*html ./
```
# 3. Analyzing FastQC Output
Now that we have the .html files on our Desktop, it is important to look at the output. After inspecting the files I see they are all above Q30. This means they look normal enough to move forward.