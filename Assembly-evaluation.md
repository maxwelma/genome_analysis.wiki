### 1.	Software

The genome assembly given by SOAPdenovo was evalueated for quality using QUAST. QUAST computes metrics for evaluation such as N50, nr of contigs, mismatches etc.  

###  2.	Goal of analysis

The goal of QUAST was to see if the SOAPdenovo had succeeded in giving an assembled genome that can be used in further analysis. 

###  3.	Method

QUAST was run by inputting the sequence given by SOAPdenovo into the online interphase. A minimum contig length of 500 bp was chosen to ignore to short sequences. QUAST was also run on the reference genome as comparison.

###  4.	Results

The resulting report can be found in: 
https://github.com/maxwelma/genome_analysis/tree/main/out_files/Quast_report/report_wgs.html

###  5.	Discussion

When running QUAST we could see that the genome assembly had probably not succeeded. The report tells us that the assembly included 28 731 contigs which is a very high amount, the largest contig was 21 245 bases long while the total assembly length was ~39 million meaning that the largest contig is inly a fraction in length of the whole assembly, and the N50 value is 1323 meaning that the median contig length is short. These results indicate that the assembly was not successful in combining the contigs to a continuous genome sequence.  

###  6.	File references
**The scripts used:**

**The input files used:**

/home/mama5390/genome_analysis/genome_analysis/out_files/assemble_wgs/graph_prefix.scafSeq
