# Test #2 Documentation

## Essential Steps to Identify SNPs and Indels

### Make a Directory

##### Step 1: Create your own directory
This is step is important because I will need a location to store all of the documents and run the different programs I'll be using. Within this directory I will create individual directories for programs like fastqc. I start by using `cd` to move into the correct directory where I will want my personal directory to live. Then, I made a directory using `mkdir` and typed the desired named `kwood31`.
````
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis
mkdir kwood31
````
Now that the directory is made I can `ls` to ensure that it is there, then I used `cd` to move into the directory. 

### Run Fastqc

##### Step 1: Create a fastqc directory
I start by using `cd` to move into the correct directory where I will want my personal directory to live. Then, I made a directory using `mkdir` and typed the desired named `test2_fastqc`.
````
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31
mkdir test2_fastqc
````
This directory is where I will run fastqc.

##### Step 2: Create a symbolic link to the raw data
I created a symbolic link to the raw data because it allows me to manage storage effectively. Using a symbolic link will allow me to access the data to run fastqc without copying it to my directory and using twice the amount of storage on sphinx. I used a wild card to include all the files ending in .fastq.
````
ln -s ../../../raw_data/*.fastq .
````
I used `ls -l` to ensure that the files were linked, and they were!

##### Step 3: Load fastqc
In order to used fastqc, I need to load it first.
````
spack load fastqc
````

##### Step 4: Run fastqx
I ran all four of the files at the same time by typing fastqc followed by the file names. This will give me the report in html and zip files which I can later download to view.
````
fastqc SRR6922141_1.fastq SRR6922185_1.fastq SRR6922187_1.fastq SRR6922236_1.fastq
````
##### Step 4: Download the files
I need to download the results from the fastqc in order to view them.
````
fastqc SRR6922141_1.fastq SRR6922185_1.fastq SRR6922187_1.fastq SRR6922236_1.fastq
````
 scp kwood31@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31/test2_fastqc/\*html .
