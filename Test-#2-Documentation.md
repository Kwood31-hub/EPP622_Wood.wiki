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

##### Step 4: Run fastqc
I ran all four of the files at the same time by typing fastqc followed by the file names. This will give me the report in html and zip files which I can later download to view. I am running a fastqc to check the quality of the sequence data, to ensure I can confidently continue working with this data in future steps.
````
fastqc SRR6922141_1.fastq SRR6922185_1.fastq SRR6922187_1.fastq SRR6922236_1.fastq
````
This command created .zip and .html files for the fastqc reports.

##### Step 6: Download files
Finally, I can download the html report by using an `scp` to securely copy all the `*fastqc.html` to my local drive. In order to use this command, I opened a new terminal and can see I'm just in my home directory `katie@katielinux`.
````
scp kwood31@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31/test2_fastqc/\*html .
````
This command created downloaded all the .html files from the `test2_fastqc` directory. Once they were downloaded I could open them in my web browser to view the fastqc report. 
Ex.) [file:///home/katie/SRR6922141_1_fastqc.html](file:///home/katie/SRR6922141_1_fastqc.html)
![Screenshot from 2024-09-29 16-49-20](https://github.com/user-attachments/assets/92bd850f-0072-4761-a1a3-abec00e15844)

