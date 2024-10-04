
#### Test #2 Documentation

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
This command downloaded all the .html files from the `test2_fastqc` directory. Once they were downloaded I could open them in my web browser to view the fastqc report. 
Ex.) [file:///home/katie/SRR6922141_1_fastqc.html](file:///home/katie/SRR6922141_1_fastqc.html)
![Screenshot from 2024-09-29 16-49-20](https://github.com/user-attachments/assets/92bd850f-0072-4761-a1a3-abec00e15844)

### Run Skewer to Trim

##### Step 1: Create a new directory for for trimming
This is step is important because I will need a location to store trimmed data. Data management is important in ensuring accuracy and reducing room for error. I made a directory using `mkdir` and typed the desired named `test2_skewer`.
````
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31/
mkdir test2_skewer
````
Now that the directory is made I can `ls` to ensure that it is there, then I used `cd` to move into the directory. This is where I will keep the trimmed files.

##### Step 2: Create a symbolic link to the raw data
I created a symbolic link to the raw data because it allows me to manage storage effectively. Using a symbolic link will allow me to access the data to run fastqc without copying it to my directory and using twice the amount of storage on sphinx. I used a wild card to include all the files ending in .fastq.
````
ln -s ../../../raw_data/*.fastq .
````
I used `ls -l` to ensure that the files were linked, and they were!

##### Step 3: Use a For Loop to run Skewer
I used skewer because it is a quick and accurate tool to use for trimming reads. I want to run skewer on all 4 files in the most efficient way possible, so I chose to use a for loop.
````
for file in /pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31/test2_skewer/*fastq
> do
> basename=$(basename "$file" .fastq)
> echo $basename
> /sphinx_local/software/skewer/skewer \
> -t 2 \
> -l 95 \
> -Q 30 \
> -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
> $file -o $basename
> done
````
Break down of the command:
- `-t`the number of threads used
- `-l` minimum sequence length I want to keep
- `-Q` Phred score which is the minimum mean quality score across the entire read
- `-x`universal adapter sequence


##### Step 4: Run fastqc on trimmed files
I am running fastqc on the trimmed files to check how the reads have changes, how the quality has changed, and if there's anything else that has happened with the data compared to before I trimmed. *Please Note: if you have logged out of the terminal since completing the previous fastqc you will need to spack load fastqc before complete this step. Please see `Step 3` of `Run fastqc`
````
fastqc SRR6922141_1-trimmed.fastq SRR6922185_1-trimmed.fastq SRR6922187_1-trimmed.fastq SRR6922236_1-trimmed.fastq
````
##### Step 5: Download report
Now that I have run fastqc on the trimmed sequences, I want to review the report. I'll use scp to securely copy the data directly to my computer. *Please Note: You will need to open a new terminal prior to completing this step.
````
 scp kwood31@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31/test2_skewer/\*html .
````
This command downloaded all the .html files from the `test2_skewer` directory. Once they were downloaded I could open them in my web browser to view the fastqc report.

### Read Mapping

##### Step 1: Create a new directory for for trimming
This is step is important because I will need a location to store the data we'll be working on. Data management is important in ensuring accuracy and reducing room for error. I made a directory using `mkdir` and typed the desired named `test2_bwa`.
````
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31/
mkdir test2_bwa
````
Now that the directory is made I can `ls` to ensure that it is there, then I used `cd` to move into the directory. 

##### Step 2: Create a new directory for for trimming
This is step is important because I will need a location to store the index data. Data management is important in ensuring accuracy and reducing room for error. I made a directory using `mkdir` and typed the desired named `solenopsis_genome_index`.
````
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31/
mkdir solenopsis_genome_index
````
Now that the directory is made I can `ls` to ensure that it is there, then I used `cd` to move into the directory. 

##### Step 3: Create a symbolic link to the raw data
I created a symbolic link to the indexed data because the indexed genome for Solenopsis invicta was already created in a different director.
````
ln -s ../../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .
````
I used `ls -l` to ensure that the files were linked properly, and they were!

##### Step 4: Create a symbolic link to your trimmed fastq files
I symbolically linked the trimmed fastq files, so I could map them. I wanted to have them in the test2_skewer directory, so I used `cd ../` to move back one directory. I want to keep the indexed data and the trimmed fastq files separate to eliminate confusion.
````
cd ../
ln -s ../test2_skewer/*trimmed.fastq .
````
I used ls -l to ensure that the files were linked properly.

##### Step 5: Load tools (bwa and samtools) 
I loaded bwa and samtools using spack, so I could use them in the next step.
````
spack load bwa
spack load samtools@1.15.1
````
Always try to load the most recent version of samtools.

##### Step 6: Create a for loop in nano
I created a for loop using nano to map my 4 reads to the indexed reference genome. The 4 loop will run each fastq file and map it to the reference genome, so I don't have to run each individually. I also trimmed the `-trimmed.fastq` using `sed` from the file name to make the filename easier to read quickly. Once the nano script was created, I ran it with `bash` followed by the script name.
````
for file in *fastq
do

basename=$(echo "$file" | sed 's/-trimmed.fastq//')

echo $basename

bwa mem -t 10 \                       
solenopsis_genome_index/solenopsis_invicta_genome.fa.gz \
$file \
| samtools sort -@ 10 -m 4G \
-o $basename.sorted.bam  

done
````
Note, I used more threads because there was no one using the server while I was running this command. 

##### Step 7: Run flagstat
I ran `samtools flagstat` to extract the statistics from the sorted.bam files I just created using bwa. I used a for loop to complete the command on each of the .bam files.
````
for file in *.bam
> do
> samtools flagstat $file > $file.stats
> done
````

##### Step 8: Calculate the number of reads
In order to read the results from the `samtools flagstat` that I just ran, I have to use `cat`.
````
for file in *bam.stats
>do 
>echo $file
>cat $file
> done
````
I scrolled through the output in the shell to find the primary and supplementary reads mapped.

### Adding Read Groups

##### Step 1: Move into the bwa directory
Use `cd` to move into the correct directory. We will need to be in the test2_bwa directory we made earlier because that contains the date we will need to add the read groups to.
````
cd pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31/test2_bwa
````

##### Step 2: Create a nano script
I created script in nano for the for loop I'll use to run the command on all data sets.This will allow me to create a for loop and test it prior to running it to ensure it is doing what I want to do. I used the command `AddorReplaceReadGroups` via GATK, to add the read group information to my alignments files. This will aid in using downstream tools so we can see errors or distinguish between different samples.
````
nano RG.sh
````
This command will create and open the new nano script. Once I'm in the nano script, I added the for loop below.The input is the sorted `BAM` files we made earlier, and the output is the name I want the new file to have. `RGSM` denotes the sample the inputs from, while `RGLB` is the library the sample is from. `RGPL` is the platform used to create the reads. The `sed` command will remove the ".sorted.bam" from the filenames which will help keep the filenames a manageable size.
````
for file in *sorted.bam 
do

basename=$(echo "$file" | sed 's/.sorted.bam//')

echo $basename
echo "/pickett_shared/software/gatk-4.2.6.1/gatk \
        AddOrReplaceReadGroups \
        --INPUT $file \
        --OUTPUT ${basename}_sorted.RG.bam \
        --RGSM $basename \
        --RGLB $basename \
        --RGPL ILLUMINA \
        --RGPU $basename"

done
````
I used the `echo` command with parenthesis around the for loop command, so it would print the command it would complete to the command line.

Step 3: Test the script in the command line
Open a new terminal and log into sphinx ensuring you cd into the test2_bwa directory. 
````
bash RG.sh
````
##### Step 3: Run the for loop on the command line
Now that I've check the for loop is running, I can safely run it on the command line with `bash` followed by the nano scripts name. Before I do this, I need to remove the echo and the parenthesis in front of the command from the nano script. 
````
for file in *sorted.bam 
do

basename=$(echo "$file" | sed 's/.sorted.bam//')

echo $basename
/pickett_shared/software/gatk-4.2.6.1/gatk \
        AddOrReplaceReadGroups \
        --INPUT $file \
        --OUTPUT ${basename}_sorted.RG.bam \
        --RGSM $basename \
        --RGLB $basename \
        --RGPL ILLUMINA \
        --RGPU $basename\

done
````
Then, I saved it with `cntrl O` to overwrite the script. In another terminal (logged into sphinx and in the test2_bwa directory) I entered the `bash RG.sh`
````
bash RG.sh
````
This will just run the lines in that script for me. I saw work being done and data popping up on the shell, so I knew it was working.

##### Create an index using samtools
Now that I have the sorted BAM read groups, I need to create an index in preparation for the next step with `samtools index`
````
spack load samtools@1.15.1
samtools index *_sorted.RG.bam
````
This gave me files ending in .bai that I will use for the next step.

### Calling Variants with GATK

##### Step 1: Make a directory
I created a new directory with `mkdir` to store the files in for `GVCF` documents.
````
mkdir test2_gatk
````
Once it was created, I used cd to move into that directory.

##### Step 2: create symbolic links to the data needed
####### Step 2a:
I created symbolic links to the read groups we created in the previous step that are stored in the test2_bwa directory, and we need to link the reference genome. I used the `ln -s`command to create the symbolic links.
````
ln -s $(readlink -e ../test2_bwa/*_sorted.RG.*) ./
````
The `readlink` allows you to relocate the symbolic link file without breaking it, as long as the other file remains in the same place. The `e` will follow the symbolic links in the path and print the absolute path of the final target, aiding in the `readlink` reduction in broken links. I used the `*` at the beginning and end to look for files that have the "_sorted.RG." in the name with anything before or after that. The `./` tells it to link it to the location that I am currently in.
````
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.dict .
````
This will link the reference genome files I need for variant calling.

##### Step 3: Create nano script
I created script in nano for the for loop I'll use to run the command on all data sets. This will allow me to create a for loop and test it prior to running it to ensure it is doing what I want to do. I used the command `Haplotypecaller` in GATK, to call variants. I used `echo` with parenthesis around the command, so I could see what was going to be done in the command line.
````
For file in *.bam

do

basename=$(echo "$file" | sed 's/_sorted.RG.bam//')

echo $basename
echo "/pickett_shared/software/gatk-4.2.6.1/gatk \
        --java-options "-Xmx4G" \
        HaplotypeCaller \
        -R solenopsis_invicta_genome.fa.gz \
        -I $file \
        -O ${basename}_NC_052664.1.vcf \
        -bamout ${basename}_sorted_NC_052664.1.RG.realigned.bam \
        -L NC_052664.1"
done
````
This command line did show each of the programs I needed being processed, and it it the `sed` command was removing the unneccessary `_sorted.RG.bam` from the new file names.

##### Step 4: Run the for loop
Now that I feel confident the for loop will work, I'm going to run it by using the`bash` command followed by the script name. First, I need to go back into the `nano` script and remove the echo and parenthesis.
````
For file in *.bam

do

basename=$(echo "$file" | sed 's/_sorted.RG.bam//')

echo $basename
/pickett_shared/software/gatk-4.2.6.1/gatk \
        --java-options "-Xmx4G" \
        HaplotypeCaller \
        -R solenopsis_invicta_genome.fa.gz \
        -I $file \
        -O ${basename}_NC_052664.1.vcf \
        -bamout ${basename}_sorted_NC_052664.1.RG.realigned.bam \
        -L NC_052664.1
done
````
I used control `O` to write it out, and then exited to the command line. Then, ran the script.
````
bash gatk.sh
````
The script ran and it produced four additional files per sample including `vcf` files which I'll need for the next step.

##### Optional Step 5: Check the first couple of lines in the .vcf file
I wanted to make sure the last step worked properly, and after not getting any errors I felt pretty good about it. However, before moving onto the next step I just wanted to make there was data in the file. So I used `grep -v` to return data from the file.
````
grep -v '^##' SRR6922141_1_NC_052664.1.vcf | head -n 3
````
Sure enough, it worked and there was data in the file.

##### Step 5: Create a Genomic VCF file
To look at every site, I am going to make a GVCF using `haplotypecaller`. I wrote this for loop with a nano script just like I did the last time, then ran it with `bash GVCF.sh`. To shorten the name I used `sed` to remove the "_sorted.RG.bam" and for the output I added the ".g.vcf" to help me identify the files easier.
````
for file in *.bam

do

basename=$(echo "$file" | sed 's/_sorted.RG.bam//')

echo $basename
/pickett_shared/software/gatk-4.2.6.1/gatk \
        --java-options "-Xmx4G" \
        HaplotypeCaller \
        -R solenopsis_invicta_genome.fa.gz \
        -I $file \
        -O ${basename}.g.vcf \
        -ERC GVCF

done
````

##### Step 6: Read the SNPs and Indels with bcftools
Now that I have the VCF file, I can read the SNPS and Indels using `bcftools view -v snps` and `bcftools view -v indels`. This command will filter the data to show only the SNPs or Indels depending on what comes after the command.
First make sure `bcftools are loaded with `spack load bcftools`
````
bcftools view -v snps SRR6922141_1_NC_052664.1.vcf |grep -v "^#"|wc -l
bcftools view -v snps SRR6922185_1_NC_052664.1.vcf |grep -v "^#"|wc -l
bcftools view -v snps SRR6922187_1_NC_052664.1.vcf |grep -v "^#"|wc -l
bcftools view -v snps SRR6922236_1_NC_052664.1.vcf |grep -v "^#"|wc -l
````
This command gave me the number of SNPs for each sample. I piped `|` the `grep -v "^#"` removed the header lines, so they weren't counted. I piped `|` `wc -l` to count the number of lines which should correspond with the number of SNPs. 
````
bcftools view -v indels SRR6922141_1_NC_052664.1.vcf |grep -v "^#"|wc -l
bcftools view -v indels SRR6922185_1_NC_052664.1.vcf |grep -v "^#"|wc -l
bcftools view -v indels SRR6922187_1_NC_052664.1.vcf |grep -v "^#"|wc -l
bcftools view -v indels SRR6922236_1_NC_052664.1.vcf |grep -v "^#"|wc -l
````
This command gave me the number of Indels for each sample. 

### Variant Calling with GVCFs

##### Note: To prepare for this I created another directory for just the GVCFs, so I could create the symbolic link.
````
mkdir GVCFs
cp *.g.vcf /pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31/GVCFs
````

##### Step 1: Create a new directory
I created a new directory to store my combined GVCF files using `mkdir`.
````
mkdir test2_gatk_combined
````

##### Step 2: Create Symbolic links
I need to link the data to the new directory, so I can combine them using GATK.
````
ln -s $(readlink -e ../test2_gatk/solenopsis_invicta_genome.*) .
````
This created a symbolic link to the reference genome from.
````
ln -s /pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31/GVCFs/*.g.vcf .
````
This linked the GVCF files I copied to the GVCFs directory.

##### Step 3: Combine the GVCF files
I combined the GVCF files using the Sample List method and the `CombineGVCFs` command. 
````
/pickett_shared/software/gatk-4.2.6.1/gatk \
	CombineGVCFs \
	-R solenopsis_invicta_genome.fa.gz \
	--variant sample.list \
	-O solenopsis_combined.g.vcf
````
##### Step 4: Genotype the GVCFs
Now that I have combined the GVCFs into one file, I can use `GATK GenotypeGVCFs` to 
````
/pickett_shared/software/gatk-4.2.6.1/gatk \
	GenotypeGVCFs \
	-R solenopsis_invicta_genome.fa.gz  \
	-V solenopsis_combined.g.vcf \
	-O solenopsis_combined.vcf
````

##### Step 5: Use bcftools to view SNPs
Now that I have combined the GVCFs, I can look at the SNPs using `bcftools`.
````
spack load bcftools
````
This command will load `bcftools`, so I can use it to create a summary stats file for the solenopsis_combined.vcf file.
````
bcftools stats solenopsis_combined.vcf > solenopsis_combined.vcf.stats.txt
````
Now that I have the stats file, I can view it with the command `less`.
````
less solenopsis_combined.vcf.stats.txt
````
### Visualize SNPs and Indels with IGV

##### Step 1: Open a new terminal
I opened a new terminal and opened a new file called `test2_files` by using `cd` followed by the file name.
Please Note: You may need to create a new file on your computer's file system.

##### Step 2: Link reference data
I symbolically linked using `ln -s` like I have done previously to link to the reference genome, so I could upload it to IGV.
````
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.fai .
````
The `.` told my computer to save it to my current location.

##### Step 3: Download files
I downloaded files securely using `scp`, so I could use them on IGV. I have to download them to my computer because I can't upload them from sphinx.
````
scp kwood31@sphinx.ag.utk.edu://pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa .
scp kwood31@sphinx.ag.utk.edu://pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.fai .
scp kwood31@sphinx.ag.utk.edu://pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31/test2_gatk/*_sorted.RG.bam.bai .
scp kwood31@sphinx.ag.utk.edu://pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31/test2_gatk/*RG.realigned.bai .
scp kwood31@sphinx.ag.utk.edu://pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31/test2_gatk/*RG.realigned.bam .
scp kwood31@sphinx.ag.utk.edu://pickett_sphinx/teaching/EPP622_2024/test2/analysis/kwood31/test2_gatk/*NC_052664.1.vcf .
````

Step 4: Pull up IGV
Follow this link to open [IGV Link](https://igv.org/app/).

Step 5: Open documents on IGV
Under the Genome tab upload the reference genome documents.

Step 6: Open sample document
Under Track tab, open the sample document.

Now I can look at SNPs and Indels!