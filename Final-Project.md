## Annotation of NLR Genes in Grapevines and _Arabidopsis thaliana_

### create new env for NLR tracker
In order to use all of the programs we need for the NLR-Tracker, we need to create an environment for them.
````
conda create -n nlr_tracker
````
Once the environment is created, I activated it with `conda activate nlr_tracker` so I could install the required data. 

### Install Required Software
I installed the required software per the instructions outlined here: https://github.com/slt666666/NLRtracker?tab=readme-ov-file. 

##### Install [InterProScan](https://www.ebi.ac.uk/interpro/download/)
````
conda install bioconda::interproscan
````
When asked if I would like to install the following packages I entered `y` to continue installing. 

##### Install HMMER v3.3.2
````
conda install -c biocore hmmer
````
When asked if I would like to install the following packages I entered `y` to continue installing.

##### Install R version 4.1.0 or higher and Packages
I decided to install R using `r-base` first and then `r-essentials` because it installs R and the packages we'll need like `Tidyverse` `Bioconductor` and `Biostrings`.
````
conda install conda--forge::r-base
conda install r::r-essentials
````
When asked if I would like to install the following packages I entered `y` to continue installing after checking to make sure that a version greater than or equal to 4.1.0 will be installed.

##### Install MEME
In order to install MEME, we needed to use conda again because `wget` did not work.
````
conda install bioconda::meme
````
### Get Data
Now that I have all of the software installed and ready to use, I can gather my data in one place.

##### Create Directories
From the `/lustre/isaac/proj/UTK0318/final_project/analysis` directory, I made a new directory called `kwood31` to store to work in and store my files in for the final project.
````
mkdir kwood31
````
Now that I have my own directory to work in, I need some additional directories to store the data in. I used `cd kwood31` to move into the new directory.
````
mkdir raw_daw_vitis
mkdir analysis
````
I made two additional directories where I could store my raw data and the analysis data.

##### Link Data
I moved into the `raw_data_vitis` directory to store the data in.
````
cd raw_data_vitis
````
Now, I can symbolically link the data I need to analyse.
````
ln -s 
````

### Create NLR Script
Now that I have the data and the software is installed, I'm ready to use NLR-Tracker. First, I created a script in nano using the script outlined here: [https://github.com/slt666666/NLRtracker?tab=readme-ov-file](https://github.com/slt666666/NLRtracker?tab=readme-ov-file).
````
nano NLR.script
Usage: NLRtracker.sh [OPTION]...
  -h               Display help
  (required)
  -s Filepath      File path to amino acid seqence file (.fasta)
  -o String        Directory name to save output

  (optional)
  -i Filepath      Result of Interproscan (.gff3)
  -f Filepath      Result of FIMO (.gff)
  -c Integer       Number of CPUs for interproscan
                   Default: 2
  -m Filepath      meme.xml for use with FIMO
                   Default: module/meme.xml (from NLR Annotator)
  -x Filepath      hmm for use with HMMER
                   Default: module/abe3069_Data_S1.hmm (from Ma et al., 202$  -d Filepath      Description of Interproscan
                   Default: module/InterProScan 5.51-85.0.list
````

 salloc --account=isaac-utk0301 --nodes=1 --ntasks=8 --partition=condo-gshirsek --qos=condo --time=02:00:00

salloc --account=isaac-utk0301 --nodes=1 --ntasks=8 --partition=condo-gshirsek --qos=condo --time=02:00:00
cd /lustre/isaac/proj/UTK0318/final_project/analysis/kwood31
jupyter lab --no-browser --port=9512
ssh -t isaac -NL 9512:localhost:9512 telvladi
