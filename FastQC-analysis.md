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
Now that we have loaded the package through spack, we can run the function. We will do this using the `*` function again to run FastQC on all the files.

```
fastqc *.fastq
```
Once this code is ran, you should see the program's progress as it completes the samples. Now that the samples are complete, you will find .zip and .html files for each .fastq file in your personal FastQC directory. We will now need to copy these files to our desktop in order to view the .html files. 

We can do this by opening a new terminal and using the `cd` command to our desktop. This will be the location where the .html files are saved so that we can open and view them. 

```
cd Desktop
```
Now, we must use the `scp` command to secure copy the .html files from the server to our desktop. To do this we must know the path through the Sphinx server to the location of the .html files. To make this easier on ourselves, go to the location of the .html files and use the `pwd` command. This will print your current working directory and the location of the files. 

```
scp <yourusername>@sphinx.ag.utk.edu/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/yourusername/fastqc/*html ./
```
Once the secure copy has been completed successfully, we can inspect the samples on our desktop.

# 3. Inspecting the FastQC files
Now that the .fastq files have been saved, we can go to the location we saved them, Desktop, and open the samples. We can now make predictions on the quality of the samples. Inspecting these files now will help when determining parameters later. 