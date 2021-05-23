### 1.	Software
The software used in this step was FastQC for the quality control and MultiQC to generate a single report from the multiple outputs. FastQC is a software developed to perform quality checks on sequence data from high throuput sequencing pipelines. It gives the user an indication of whether there are issues with he data that need to be fixed before further analysis. 

###  2.	Goal of analysis
The quality control was the first step of the project and was done to assess the quality of the raw data before doing further analysis. It was also performed after the trimming to ensure that the trimming resulted in reads of good quality.  

###  3.	Method
FastQC was performed by loading module “FastQC” and running the command “fastqc” on the raw sequence data and the Multiqc reports where done by loading the MultiQC module and running the command “multiqc .” in the output directory of the fastqc reports. FastQC was ran on the given wgs data (which was already trimmed), the given raw rna seq data and the trimmed rna seq data (post trimmomatic). 

###  4.	Results
The results can be fount in the multiqc reports in: https://github.com/maxwelma/genome_analysis/tree/main/out_files

###  5.	Discussion

The MultiQC reports showed that the WGS data was of an overall good quality, this was expected since it had already been trimmed. The RNA data also seems to be of overall good quality both before and after trimming although the overall quality differs slightly between these two datasets, this is dusciussed further in the reads preprocessing section.

###  6.	File references
**The scripts used:**
 
RNA seq: https://github.com/maxwelma/genome_analysis/tree/main/scripts/q_control_rna

WGS: https://github.com/maxwelma/genome_analysis/tree/main/scripts/q_control_wgs

**The input files used:**

RNA seq: /home/mama5390/genome_analysis/data/raw_data/rna_seq/sel3_SRR1719266.1.fastq.gz , sel3_SRR1719266.2.fastq.gz 

RNA seq trimmed: /home/mama5390/genome_analysis/genome_analysis/out_files/trimmomatic_rna_seq/ sel3_SRR1719266_1P.fq.gz , sel3_SRR1719266_1U.fq.gz , sel3_SRR1719266_2P.fq.gz , sel3_SRR1719266_2U.fq.gz

WGS: /home/mama5390/genome_analysis/data/raw_data/wgs/sel3_SRR5819794.trim*