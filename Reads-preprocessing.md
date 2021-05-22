### 1.	Software

The pre-processing of reads was performed using trimmomatic. Trimmomatic takes fastq data and clips reads if the quality falls below a certain threshold. It also removes sequences corresponding to illumina adapters from the reads. 

###  2.	Goal of analysis

The goal of the pre-processing was to remove adapters and low quality results from the sequences. It is necessary to trim the data as adapter sequences and low quality results can cause problems in downstream analysis as they do not represent the true sequences. 

###  3.	Method

The trimming was performed by running trimmomatic via the uppmax cluster on the raw RNA-seq data using the settings:

ILLUMINACLIP:/sw/bioinfo/trimmomatic/0.36/rackham/adatrimmomatic-0.36.jartrimmomatic-0.36.jarpters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36

The ILLUMINACLIP setting is used to trim away any illumine adapters that might be present in the sequence and includes a reference to the adapter sequences. The LEADING setting removes bases under a certain quality (in this case 3) in the beginning of the sequence and the TRAILING does the same at the end. SLIDINGWINDOW cuts out bases when the average quality in a window drops below a certain quality (in this case a 4-base window and a score of 15). The last setting MINLEN drops any reads that are shorter than the given length (36 bases) after the previous steps. These settings were used since they were recommended for paired end reads by the Trimmomatic manual.

###  4.	Results

The resulting files where fasta format RNA sequences and can be found in:
/home/mama5390/genome_analysis/genome_analysis/out_files/trimmomatic_rna_seq 

###  5.	Discussion

When the quality of the trimmed data was compared to the untrimmed data using FastQC there was no clear improvement of quality in the reads to be seen in the MultiQC report. This indicates either that the raw RNA reads were of high enough quality before trimming or that somehow the trimming failed in improving read quality. According to the MultiQC report the original reads already had an acceptable overall sequence quality and a low adapter content which indicates that the raw data was already good. The trimmed data also has an overall high sequence quality and low adapter content. If the results are due to the trimming not working properly this might be due to some of the setting using parameters not appropriate for this case, such as too low quality thresholds. 

###  6.	File references
**The script used:**

https://github.com/maxwelma/genome_analysis/tree/main/scripts/trim_rna

**The input files used:**

~/genome_analysis/data/raw_data/rna_seq/sel3_SRR1719266.1.fastq.gz , sel3_SRR1719266.2.fastq.gz