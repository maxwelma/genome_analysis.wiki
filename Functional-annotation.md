### 1.	Software

The functional annotation was performed using eggNOG-mapper. EggNOG uses a database of orthology relationships to determine functional information about a novel sequence. EggNOG works by either using HMMER or DIAMOND. HMMER searches a database for sequence orthologs using hidden markov models and gives a first functional annotation. This first annotation is then used to infer other orthologs. All hits are then filtered based on taxonomic criteria giving a final annotation. DIAMOND is a faster algorithm than HMMER and uses indexing to speed up computation. How EggNOG- mapper works in detail is explained in _Fast Genome-Wide Functional Annotation through Orthology Assignment by eggNOG-Mapper_. (Huerta-Cepas _et al._ 2017). To perform EggNOG-mapper the GFF-file first had to be converted to genomic fasta using Cufflinks gffread module, which then had to be converted to protein fasta using EMBOSS Transeq which translated nucleic acid to peptide sequence.

###  2.	Goal of analysis

The goal of the functional annotation is simply to get information about what information is encoded in the genes. We are also interested in the function of the proteins that are found to be differentially expressed during the expression analysis in order to know if they are relevant to the formation of the bat wing. 

###  3.	Method

EggNOG-mapper was ran through the online interphase. In order to do that the gff file first had to be turned into genomic fasta sequence, this was done using the cufflinks gffread command on the part of the gff read corresponding to scaffold 3. The fasta file was then converted to protein sequence using EMBOSS Transeq online. It was ran using all six reading frames and the standard codon table. The resulting file was used as the imput in EggNOG-mapper which was ran using default settings.  

###  4.	Results

The resulting transcript from EggNOG can be found in: 

https://github.com/maxwelma/genome_analysis/tree/main/out_files/job_MM_tux2sy_x_annotations.tsv

###  5.	Discussion

…

###  6.	File references

**The scripts used:**

https://github.com/maxwelma/genome_analysis/tree/main/scripts/cufflinks

**The input files used:**

home/mama5390/genome_analysis/data/raw_data/gff/GCF_001595765.1_Mnat.v1_genomic.gff

