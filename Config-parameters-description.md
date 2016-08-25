[DIRECTORIES]

1. Input directory

    `input_dir=/home/irri-bioinformatics/3kRG/irri/`

2. Reference genome

    `reference_dir=/home/irri-bioinformatics/3kRG/ref_genome/reference_genome.fa`

3. Software directory

    `software_dir=/home/irri-bioinformatics/3kRG/software`

4. Output directory

    `output_dir=/home/user.name/scratch2/output`

5. Analysis directory

    `analysis_dir=/home/user.name/scratch1/analysis`

6. Scripts directory

    `scripts_dir=/home/user.name/scratch1/scripts`

7. Temporary files directory

    `tmp_dir=/home/user.name/scratch2/tmp`

8. Disk number 

    `disk=10`

[SOFTWARE]

1. Picard tools directory

    `picard=/home/irri-bioinformatics/3kRG/software/picard-tools-1.119`

2. Complete path to the GATK jar file 

    `gatk=/home/irri-bioinformatics/3kRG/software/GenomeAnalysisTK-3.2-2/GenomeAnalysisTK.jar`

3. Samtools parameter for indexing

    `samtools=samtools faidx`

4. BWA 

    `bwa=bwa`

5. VCF file compression using bgzip

    `bgzip=bgzip`

6. Compressed VCF indexing using tabix

    `tabix=tabix`

[SLURM PARAMETERS]

1. The email address will receive notifications of job start, end and/or error messages.

    `email=username@irri.org`

2. The username is the ASTI account username.

    `username=user.name`

3. Partition depends on the server where job will be submitted. For Tux, use *batch* and for Duke, use *pool*. 

    `partition=batch`