### 1.	Software

The mapping was performed using STAR aligner. STAR is generally performed in two steps, genome indexing and read mapping. The basic theory of how the STAR algorithm works is explained in _STAR: ultrafast universal RNA-seq aligner_ (Dobin _et al._ 2013) and the online STAR tutorial _Introduction to RNA-Seq using high-performance computing_ (Piper 2017). It can be shortly summarised as following. For every read given to STAR it will search through the read for the longest sequence that has a matching sequence on the reference genome and map the read sequence to this location in the genome. If there is a portion of the read left that did not get mapped STAR will perform the same steps again on that portion and map the longest sequence of the second portion to wherever it is located in the genome and so on. If star runs into mismatches or other base differences giving a non-exact match it tries extending the portion of the read, if that does not give a good match it will drop the part of the read that has no match in the genome. After mapping the whole read the portions of the read that have been separated are stitched together assuming that transcription has been linear. 

###  2.	Goal of analysis

When all the raw reads have been processed the reads need to be aligned so that they correspond to a reference, this is called mapping. Here the RNA-seq reads were mapped to a genome index. The genome is indexed in order to make the mapping more computationally efficient. After mapping the reads to the genome index we are given information about where each read originates from on the genome which is information needed to perform the structural annotation and differential expression analysis (read counting).  

###  3.	Method
STAR was run via Uppmax using two main commands, STAR –runMode genomeGenerate to create the genome index based on the reference genome file from additional data (the reference dataset was used instead of the assembled one from SOAPdenovo due to quality issues which are discussed under **Assembly evaluation**). The second command was used for the alignment step and performed file for file for all the trimmed reads from additional data. 

###  4.	Results
The results are the genome index and the BAM and SAM files that can be found in the following directories respectively: 

home/mama5390/genome_analysis/genome_analysis/out_files/assembled_genome_index_ref
/home/mama5390/genome_analysis/genome_analysis/out_files/star_alignment/new/bam/
/home/mama5390/genome_analysis/genome_analysis/out_files/star_alignment/new/

###  5.	Discussion

The results consist of one SAM/BAM type file corresponding to each input file. There was no quality control of the STAR outputs so it was assumed that the mapping had succeeded. Since the steps following STAR that implemented the BAM and SAM output files succeeded it is unlikely that STAR produced faulty outputs. 

###  6.	File references
**The scripts used:**
 
https://github.com/maxwelma/genome_analysis/tree/main/scripts/star_alignment

**The input files used:**

home/mama5390/genome_analysis/data/raw_data/wgs/sel3_NW_015504249.fa
/home/mama5390/genome_analysis/data/raw_data/rna_seq/trimmed/*.fastq.gz

