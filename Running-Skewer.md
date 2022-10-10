# Data Preparation
Before we get started running Skewer, we need to `cd` into our personal test 2 directory. `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/<yourusername>`. Next, we must create a new directory for Skewer.
```
mkdir skewer
```
```
cd skewer
```
Now we must soft link the fastq files into our new skewer directory.
```
```
ln -s ../../../raw_data/solenopsis_invicta_test2/*.fastq .
```
# Running Skewer
Since Skewer is locally installed on Sphinx, unlike  we do not have to use spack to load the software 