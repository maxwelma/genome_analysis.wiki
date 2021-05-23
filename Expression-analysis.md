### 1.	Software

The expression analysis was performed using HTSeq and the DeSeq2 R library. HTSeq was used to count the reads. HTSeq is python based and the script htseq-count is used to count how many reads correspond to each gene. Reads that overlap with more than one gene or map to multiple positions are disregarded in the counting as these reads are not of interest in a differential expression analysis. (Anders _et al._ 2015). The count information from HTSeq is used in DESeq2 to test for differential expression. (Love _et al._ 2021)

###  2.	Goal of analysis

The differential expression analysis is the final step of the project and the aim of the analysis is to investigate if any of the genes found in the sequences are being expressed at different rates in the different samples. This is done by comparing read counts corresponding to the different genes between the different samples. In this step two replicates each from hind- and forelimb were used, all samples were from one developmental stage (CS15). 

###  3.	Method

HTSeq was run through Uppmax using the htseq-count command from the htseq module with the id set to the attribute gene. The resulting table of genes and corresponding counts was separated into one file for each sample in order for DESeq2 to take them as input files. DESeq2 was then used in R to perform the expression analysis. The results were visualized as a MA-Plot of the genes log fold changes, a heat map of the genes and their expression for each sample as well as a PCA clustering the samples.

###  4.	Results
The resulting HTSeq count file can be found in: 

home/mama5390/genome_analysis/genome_analysis/out_files/htseq/htseq_out

The resulting plots from DESeq2 can be found in:

https://github.com/maxwelma/genome_analysis/tree/main/DESeq2

###  5.	Discussion

The results from DESeq2 show that there are 52 deferentially expressed of which 12 can be considered statistically significant (p<0.05). When looking at the heat map of the significant genes there are at least a couple of genes that are quite clearly expressed positively in one group and negatively in the other. The PCA also tells us that the samples can be grouped into their corresponding origin (forelimb vs hindlimb), this tells us that there is a trend in the data of similar expression within these groups and different expression patterns in between the two groups. These results correspond to what we expect. The biological significance of the results as well as their correspondence to the paper by Eckelbar _et al._ is discuss further in the Home section.

###  6.	File references

**The scripts used:**
 
https://github.com/maxwelma/genome_analysis/blob/main/scripts/htseq

https://github.com/maxwelma/genome_analysis/blob/main/scripts/deseq2.R 

**The input files used:**

/home/mama5390/genome_analysis/genome_analysis/out_files/star_alignment/new/star_alignment_new_sel3_SRR1719014Aligned.out.sam , star_alignment_new_sel3_SRR1719015Aligned.out.sam , star_alignment_new_sel3_SRR1719016Aligned.out.sam , star_alignment_new_sel3_SRR1719017Aligned.out.sam
