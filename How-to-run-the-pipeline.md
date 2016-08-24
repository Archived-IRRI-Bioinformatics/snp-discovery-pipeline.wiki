1. Clone the repository

    `$ git clone https://github.com/IRRI-Bioinformatics/snp-discovery-pipeline.git`

2. On your working directory, go to the snp-discovery-pipeline directory. Then modify user executable permission.

    `$ cd snp-discovery-pipeline`   
    `$ chmod u+x *.pl *.py *.sh`

3. Copy the sample.config as "config" file. Modify the parameters accordingly using a text editor (eg. vim). Assign partition=batch using the Tux server while partition=pool using the Duke server.

    `$ cp sample.config config`    
    `$ vi config`

4. After editing config file, create input information file input.info using createInput.sh. The createInput.sh will read the config file for the directory of input files. Check the output file input.info and see if there are extra rows and delete unnecessary rows. Note: The input fastq files are located at /home/irri-bioinformatics/3kRG/irri containing 10 disks. It is recommended to run the pipeline per disk due to the 7-day limit of the job scheduler. 

    `$ ./createInput.sh`

5. Run the pipeline by submitting through the job scheduler the script snp.sh.

    `$ sbatch snp.sh`  

6. Check the queue. The initial script creates the output directories, then check for the formatted reference before proceeding with the alignment.

    `$ squeue -u user.name`


