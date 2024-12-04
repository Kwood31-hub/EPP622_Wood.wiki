## Annotation of NLR Genes in Grapevines

I completed the computation for the project on Isaac within our labs condo called Telvladi. My files are located in the class directory here `/lustre/isaac/proj/UTK0318/final_project/analysis/kwood31/bin`.

### Create a New Environment for NLRtracker
In order to use all of the programs we need for the NLR-Tracker, we need to create an environment for them.
````
conda create -n nlr_tracker
````
Once the environment is created, I activated it with `conda activate nlr_tracker` so I could install the required software to use in the environment. 

### Install Required Software
I installed the required software per the instructions outlined here: https://github.com/slt666666/NLRtracker?tab=readme-ov-file. 

##### Install [InterProScan](https://www.ebi.ac.uk/interpro/download/)
I did originally try to install InterProScan with conda, but that didn't work. So, I had to download it with `wget` and compile it with the following code.
````
wget "https://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5.71-102.0/interproscan-5.71-102.0-64-bit.tar.gz"
wget "https://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5.71-102.0/interproscan-5.71-102.0-64-bit.tar.gz.md5"
md5sum -c interproscan-5.71-102.0-64-bit.tar.gz.md5
tar -pxvzf interproscan-5.71-102.0-*-bit.tar.gz
````
Before I could use it I did have to run this code to press and index models into the correct format as described on their website.
````
python3 setup.py -f interproscan.properties
````

##### Install HMMER v3.3.2
I originally tried to install HHMER with conda, but that did not work with NLRtracker because it wasn't the right version. So, I had to download the correct version with `wget` and compile it with the following code.
````
 wget "http://eddylab.org/software/hmmer/hmmer-3.3.2.tar.gz"
 tar -pxvzf hmmer-3.3.2.tar.gz
````


##### Install R version 4.1.0 or higher and Packages
I decided to install R using `r-base` first and then `r-essentials` because it installs R and the packages we'll need like `Tidyverse` `Bioconductor` and `Biostrings`.
````
conda install conda--forge::r-base
conda install r::r-essentials
````
When asked if I would like to install the following packages I entered `y` to continue installing after checking to make sure that a version greater than or equal to 4.1.0 will be installed.

##### Install FIMO (MEME 5.2.0)
The Conda version of MEME did not work with the NLRtracker, so I had to install the correct version (MEME 5.2.0) in order for it to work. I followed the directions on their website to download, compile, and install FIMO.
````
wget https://meme-suite.org/meme/meme-software/5.2.0/meme-5.2.0.tar.gz
tar zxf meme-5.2.0.tar.gz
cd meme-5.2.0
./configure --prefix=$HOME/meme --enable-build-libxml2 --enable-build-libxslt
make
make test
make install
````

##### Install Java 
I tried to run NLRtracker with the version I had already, but InterProScan will not work with any other version than Java 11. So, I had to force conda to install that version.
````
conda install anaconda::openjdk=11.0.13
````

### Get Data
Now that I have all of the software installed and ready to use, I can gather my data in one place.

##### Create Directories for File Management
From the `/lustre/isaac/proj/UTK0318/final_project/analysis` directory, I made a new directory called `kwood31` to store to work in and store my files in for the final project.
````
mkdir kwood31
````
Now that I have my own directory to work in, I need some additional directories to store the data in. I used `cd kwood31` to move into the new directory.
````
mkdir input
mkdir output
mkdir src
mkdir bin
````
I made four directories for proper file management for this project. The input bin will store the raw data aka the input for the 

##### Get Data
I moved into the `input` directory because this is where I am going to store the data in.
````
cd input
````
I used pwd to get my current location, to make `scp` easier.
````
pwd
````
My current location is:
````
/lustre/isaac/proj/UTK0318/final_project/analysis/kwood31/input 
````
Next, I opened another terminal with my location being on my computer `\Users\kdsav\Downloads` and entered the `scp` command.
````
 scp .\VITV*.0.protein.fasta kwood31@login.isaac.tennessee.edu:/lustre/isaac/proj/UTK0318/final_project/analysis/kwood31/input
````
I used the wildcard `*` to ensure I downloaded all the files I wanted in one go.
Note: Prior to using `scp` I did download all the files from [https://www.grapegenomics.com/pages/downloads.php](https://www.grapegenomics.com/pages/downloads.php).

##### Allocate Resources for NLRtracker
Next, I needed to allocate resources to run the NLR tracker. 
````
 salloc --account=isaac-utk0301 --nodes=1 --ntasks=32 --partition=condo-gshirsek --qos=condo --time=5-02:00:00
````
I wasn't sure how long it would take to run all 10 of the samples through the pipeline, so I request the resources for 5 days and 2 hours. It took about 20 hours to run.

Note: I am still in the nlr_tracker environment and I am in my project directory `/lustre/isaac/proj/UTK0318/final_project/analysis/kwood31`.

### NLRtracker
Now that I have the data and the software is installed, I'm ready to use NLR-Tracker. First, I downloaded the Github data found here: [https://github.com/slt666666/NLRtracker?tab=readme-ov-file](https://github.com/slt666666/NLRtracker?tab=readme-ov-file). I downloaded all of this using `wget` becuase they have sample data I used to test the pipeline prior to trying it out on my actual data. 
````
wget https://github.com/slt666666/NLRtracker?tab=readme-ov-file
````
Once that was installed, I used the sample code to test out the pipeline and work out any issues. 
````
./NLRtracker -s sample_data/sample.fasta -o out_dir
````
After some adjustments, it worked!

##### Run NLRtracker
Using the example on the NLRtracker GitHub, I created a for loop in the bin directory using Jupyter Notebook. My current location is `/lustre/isaac/proj/UTK0318/final_project/analysis/kwood31/bin`, so I used the following for loop to run the NLRtracker pipeline.
````
for file in ../input/VITV*.fasta
do
    #### Replace "*" ####
    #needed to remove "*" because InterProScan will not allow an "*" in the amino acid sequence.
    #replacing "*" at the end of the line in place with nothing at every place in the file (g=global).
    sed -i "s/\*$//g" ${file} 
    
    #### RUN NLRtracker ####
    # -c allows me to dictate how many CPUs to use for InterProScan because the default is 2.
    ../src/NLRtracker/NLRtracker.sh \
    -c 32 \
    -s "$file" \
    -o "../output/$(basename $file).output"
done
````
Once it was done, it saved all of the output files in the output directory for me to review. I was able to see how many NLRs were found for each sequence by using this for loop.
````
for file in ../output/VITV*.output/NLR.lst
do
wc -l $file
done
````

### Logging into Jupyter Notebook
I did use Jupyter notebook during this process, and I used the following method to login each time. To access Jupyter notebook, I logged into Isaac and moved into my working directory `/lustre/isaac/proj/UTK0318/final_project/analysis/kwood31`. I entered this command to start the notebook.
````
jupyter lab --no-browser --port=9512
````
This gave me the following link: `http://localhost:9512/lab?token=00ba257f8b8d6f07135d24aa65a9df39c2d8e492d53cafce`. Before I could use this link to open the kernel, I had to open a new terminal window and enter the following command from my computer home directory.
````
ssh -NL 9512:localhost:9512 telvladi
````
Once I was logged in there, I was able to enter the link in my web browser to open the Jupyter notebook.

##### Running Jupyter Notebook on Command Line
Once I was ready to run the command I created in Jupyter, I used the following command to run it.
````
jupyter execute NLRtracker.ipynb
````
I did try to open a screen to run this while I was away, but it kept getting shut off and would read as `(dead ???)` when I used `screen -ls`. So, I had to run it on the command line without opening a screen. This worked and ran the 10 sequences. 