### 1.	Software

To do the structural annotation BRAKER was used, braker is a combination of gene prediction softwares Gene-Mark-ET and AUGUSTUS and uses genomic data together with RNA-seq data to generate structural annotations (genes, mrna, exons etc) for genomes. BRAKER uses Gene-Mark to predic protein coding genes and uses a set of these to train AUGUSTUS. Both of these softwares need to be trained to get the ideal parameters for the species of interest, Gene-Mark generates its parameters through unsupervised training and does therefore not need a curated training set to run. AUGUSTUS on the other hand uses supervised training and requires a set of gene structures to be trained but is more accurate at predicting genes. Therefore the principle of BRAKER is to generate a first set of predicted genes, clean up the set, and translate it into proteins and use this dataset to train AUGUSTUS. This way AUGUSTUS can be used without prior knowledge about the genome. The BRAKER pipeline is explained in further detail in _Whole-Genome Annotation with BRAKER_ (Hoff _et al._ 2019).

###  2.	Goal of analysis

The goal of the structural annotation is to predict what features are in the genome. This needs to be done in order to know what genes the different RNA-seq reads correspond to on the genome and not only the location on the genome. The information from the structural annotation is then used to perform both the functional annotation and the differential expression analysis. 

###  3.	Method

BRAKER ran via UPPMAX and was performed by loading the BEAKER module, copying the AUGUSTUS config directory into the home path, creating a directory for _M. Natalensis_ in the directory, and running BRAKER using the reference genome and the BAM files from STAR alignment.

###  4.	Results

BRAKER never managed to run during this project so there are no result files from this step.

###  5.	Discussion

During this project a lot of time was spent on trying to run BRAKER, unfortunately BRAKER never managed to run successfully as there were continuously issues with running the command that we were not able to resolve. 
It is unclear what the errors were due to and several approaches were tried to resolve it, the first thing we did was to use the reference data instead of the data from our genome assembly. This was done in case these did not contain enough information for the pipeline or in case they were of too poor quality to be used. We also tried downloading the Gene-Mark key from the internet instead of using the available one from Uppmax. We also tried redoing the RNA-alignment using the reference genome for the genome index instead of our assembly in case this was affecting the quality of the alignment. We also tried playing around with settings, file types, and modules but none of this helped resolve the issues. Due to this the results of the structural annotation cannot be discussed and we moved on to the expression analysis and functional annotation using the gff-file given in additional data. 

###  6.	File references

**The scripts used:**

https://github.com/maxwelma/genome_analysis/blob/main/scripts/annotation 

**The input files used:**

Genome: home/mama5390/genome_analysis/data/raw_data/wgs/sel3_NW_015504249.fna

RNA: home/mama5390/genome_analysis/genome_analysis/out_files/star_alignment/new/bam/*.bam
