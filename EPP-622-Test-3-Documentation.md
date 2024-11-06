# Test 3 Documentation for Question 2: Structural Variants

*Before I got started, I logged into Isaac and used `cd` to move into the `lustre/isaac/proj/UTK0318/test3/analysis`.*

### Make a new Directory
I used `mkdir` to make a directory called `2_minimap2`. 
````
mkdir 2_minimap2
````
Then I used `cd` to move into it.

### Symbolically Link Data
I used `ln -s` to symbolically link the data I will be using from the dogwood genome. This will allow me to use the data without taking up more memory.
````
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/CherBrave_Run1_m64310e_211208_183918.fastq.gz
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr11* .
````
I used `ls` to ensure it was there, and it was.

### Install minimap2
If minimap2 is not already installed, you'll need to install it. I already had it installed, so I didn't need to install it again.
````
conda create -n minimap2 bioconda::minimap2
conda activate minimap2
````
- `conda create -n minimap2` creates an environemnt called `minimap2` and `bioconda::minimap2` installs `minimap2`
- `conda activate minimap2` opens the environment I just created.

### Create a Nano Script
I created a nano script in preparation to run the `sbatch` for read mapping.
````
nano 2_minimap2.qsh
````
Once I was in the nano script I added the following text:
````
#!/bin/bash
#SBATCH -J minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=kwood31@utk.edu

eval "$(conda shell.bash hook)"
conda activate minimap2
minimap2 -ax map-hifi -t 47 AppSpring_1.0.0_Hap1.Chr11.mmi CherBrave_Run1_m64310e_211208_183918.fastq.gz > CherBrave_Run1.sam
````
*Note: the index files are already created for me to use in this step.
#### Code Break down:
- `#!/bin/bash` aka Shebang indicates the script needs to be executed in Bash.
- `#sbatch -j` indicates the job name needs to minimap2.
- `#sbatch --node` indicates how many nodes are requested.
- `#sbatch --cpus-per-task` indicates the number of CPUs to allocate for each task.
- `#sbatch -A ISAAC-UTK0318` indicates the account it should be under.
- `#sbatch -p` indicates the partition queue where it will be submitted.
- `#sbatch -q`  indicates the quality of the job.
- `#sbatch -t` indicates allotted time.
- `#sbatch --mail-type=END #sbatch --mail` indicates I want an email when the job has eneded.
- `eval` and `conda activate minimap2` are setting up the environment.
- minimap2` has a couple of parameters: `-ax map-hihi` indicates HIFI reads for the mapping algorithm.
- `t 47` indicates the threads minimap2 should be using for processing.

### Run the Read Mapping Script
I ran the read mapping on isaac using `sbatch`. 
````
sbatch 2_minimap2.qsh
````
I recieved a `Submitted batch job 2648582` messages, which was a good sign! I double checked it was running with `squeue -u kwood31`, and thankfulling saw it was runnning!

### Create a Nano Script
I created a nano script in preparation to run the `sbatch` for converting sam to bam.
````
nano samtools.qsh
````
Once I was in the nano script I added the following text:
````
#!/bin/bash
#SBATCH -J samtools
#SBATCH --nodes=1
#SBATCH --cpus-per-task=7
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 00:30:00
#SBATCH --mem=28G
#SBATCH --mail-type=END
#SBATCH --mail-user=kwood31@utk.edu

module load samtools
samtools sort -m 4G -@ 6 -o CherBrave_Run1.bam CherBrave_Run1.sam
samtools flagstat CherBrave_Run1.bam > CherBrave_Run1.stats
samtools index -@ 6 CherBrave_Run1.bam
````
### Convert Sam to Bam
To run the nano script I used `sbatch` along with the nano script name.
````
sbatch samtools.qsh
````
The nano script was set up to send me an email when it was done, so once I got that email I checked to ensure that the files were there by using `ls`.

*Note: once this is complete I checked the bam to make sure there's data in it with `ls -lh *am`. Now that I know that the conversion worked, I am going to delete the sam file with `rm CherBrave_Run1.sam`.

### Create a Nano Script
I created a nano script in preparation to run the `sbatch` to run qualimap.
````
nano qualimap.qsh
````
Once I was in the nano script I added the following text:
````
#!/bin/bash
#SBATCH -J qualimap
#SBATCH --nodes=1
#SBATCH --cpus-per-task=3
#SBATCH -A ISAAC-UTK0318
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 00:30:00
#SBATCH --mem=12G

eval "$(conda shell.bash hook)"
conda activate qualimap
qualimap bamqc -bam CherBrave_Run1.bam -outdir bamstats -nt 3 --java-mem-si$
````

### Run qualimap
Run qualimap with `sbatch` to get a `bamstats` document.
````
sbatch qualimap.qsh
````

## Find Structural Variants with Sniffles

### Create a Sniffles Directory
From `/lustre/isaac/proj/UTK0318/test3/analysis/kwood31` I used `mkdir` to create a directory to complete the structural variant analysis.
````
mkdir 3_sniffles
````
Then, I moved into that directory using `cd` followed by the directory name.
````
cd 3_sniffles
````

### Symbolically Link Files
I used `ln -s` to symbolically link the bam files and the reference genome because they'll be needed to run sniffles.
````
ln -s ../2_minimap2/CherBrave_Run1.bam
ln -s ../2_minimap2/CherBrave_Run1.bam.bai
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr11.fasta
````

### Install Sniffles
In order to use sniffles, I had to install. I also created an environment at the same time, so I could easily use it to complete the analysis.
````
 conda create -n sniffles bioconda::sniffles
````
Once that was completed and installed, I activated the sniffles environment.
````
conda activate sniffles
````

### Create a Nano Script
I created a nano script in preparation to run the `sbatch` for sniffles.
````
nano sniffles.qsh
````
Once I was in the nano script I added the following text:
````
#!/bin/bash
#SBATCH -J sniffles
#SBATCH --nodes=1
#SBATCH --cpus-per-task=11
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 01:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=kwood31@utk.edu

eval "$(conda shell.bash hook)"
conda activate sniffles

sniffles \
--input CherBrave_Run1.bam \
--vcf CherBrave_Run1.gt.vcf \
--reference AppSpring_1.0.0_Hap1.Chr11.fasta
````
#### Code Break down:
- --input is the input file.
- --vcf is the output file that will be created.
- --reference is the reference genome

*Note: in the code I activated sniffles, but if sniffles is already activated you can remove the `conda activate sniffles` command.*

### Run Sniffles
I used `sbatch` to run sniffles to find the structural variants.
````
sbatch sniffles.qsh
````
It sent me an email once it was done, so I knew I could start the next part.

### Install SURVIVOR
I already had SURVIVOR installed and created an environment for it, so I didn't need to do this step. However, I used the code below to download it the first time.
````
Conda create -n survivor bioconda::survivor
conda activate survivor
````

### Get Stats with Survivor
I used SURVIVOR to evaluate the structural variants to calculate deletions, duplications, inversions, insertions, translocations, and unknowns.
````
survivor stats
survivor stats CherBrave_Run1.gt.vcf -1 -1 -1 CherBrave_Run1.gt.vcf.stats
````
Once that was completed I used `cat` to read the stats file.
````
cat CherBrave_Run1.gt.vcf.stats
````
This broke down the structural variants for different blocks of base pairs.