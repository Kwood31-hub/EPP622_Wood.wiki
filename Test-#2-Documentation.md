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
I created a symbolic link to the raw data because it allows me to manage storage effectively. Using a symbolic link will allow me to access the data to run fastqc without copying it to my directory and using twice the amount of storage on sphinx. Because we are working with 4 files we can use a `For Loop` to run this program.
````

