1. Clone the repository on your working directory for variant calling.

    `$ git clone https://github.com/IRRI-Bioinformatics/snp-discovery-pipeline.git`

2. Go to the snp-discovery-pipeline directory and modify permission.

    `$ cd snp-discovery-pipeline`   
    `$ chmod a+x *.pl *.py *.sh`

3. Copy the **sample.config** as **config** file. 

    `$ cp sample.config config`   

4. Open **config** using a text editor and modify the parameters accordingly. See [Config Parameter Descriptions](https://github.com/IRRI-Bioinformatics/snp-discovery-pipeline/wiki/Config-parameters-description) page.
 
    `$ vi config`

5. Run createInput.sh. 

    `$ ./createInput.sh`

6. Check file **input.info**. It should only contain a sample name and the number of fastq files. For example: IRIS_313-8771:12. Remove the rows that do not fit the description. 

7. Run the pipeline by submitting the script **snp.sh** through the job scheduler.

    `$ sbatch snp.sh`  

8. Check the queue. The initial script creates the output directories, then check for the formatted reference before proceeding with the alignment.

    `$ squeue -u user.name`




