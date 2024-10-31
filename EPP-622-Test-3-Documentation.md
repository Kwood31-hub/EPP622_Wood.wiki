# Test 3 Documentation for Question 2: Structural Variants

*Before I got started, I logged into Isaac and used `cd` to move into the `lustre/isaac/proj/UTK0318/test3/analysis`.*

### Make a new Direcotry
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

### Run the Read Mapping Script
I ran the read mapping on isaac using `sbatch`. 
````
sbatch 2_minimap2.qsh
````
I recieved a `Submitted batch job 2648582` messages, which was a good sign! I double checked it was running with `squeue -u kwood31`, and thankfulling saw it was runnning!

###
pwd: /lustre/isaac/proj/UTK0318/test3/analysis/kwood31/2_minimap2
