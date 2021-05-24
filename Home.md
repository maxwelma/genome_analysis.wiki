
***
Welcome to the genome_analysis wiki!

### Project introduction

**Aim of the project**

The aim of this project was to develop an understanding of how bioinformatics can be used to analyse sequencing data in research. This was done by trying to re-create an analysis from a scientific paper using a subset of the same genome and expression data that was used in the paper. 

**Paper**

The paper that this project was based on was “Transcriptomic and epigenomic characterization of the developing bat wing” by Eckalbar et al. This paper aims to research the genetic determinants involved in the formation of wings in bats. They did this by studying the differences in embryonic development between hindlimb and forelimb of bats to locate what pathways are involved in driving wing formation. The study was conducted on the bat species Miniopterus natalensis for which a genome was generated and on which RNA-seq and ChIP-seq analyses where performed (Eckalbar _et al._ 2016). In this project the steps in this paper leading up to the RNA-seq differential analysis were recreated. 

### Project method

![Untitled Diagram (3)](https://user-images.githubusercontent.com/61698250/119273882-41d4e480-bc0d-11eb-852d-ec328c1cd356.png)

The steps of the project were done by performing the different analysis as they are showed in the flow chart above. The final step of the analysis was the differential expression analysis in DESeq2 from which the results in the following section have been acquired. Deeper explanation of software and methods for each analysis can be found in their corresponding section in this wiki.

### Results of project analysis

The results from each separate step of the pipeline are presented and discuss in their corresponding sections. The following are the results from the final step of the pipeline, the differential expression analysis.

<img src="https://user-images.githubusercontent.com/61698250/119322532-00305200-bc7e-11eb-8df1-7dff6b015f60.png" width="700" class="center">

Fig 1. MA-plot of all genes and their log fold change with applied effect size shrinkage. The blue dots represent the significant genes.


<img src="https://user-images.githubusercontent.com/61698250/119322198-b6476c00-bc7d-11eb-9f86-950c3ffc243d.png" width="700" class="center">

Fig 2. Heatmap showing up/down regulation of significant genes (p<0.05) for each sample. 

<img src="https://user-images.githubusercontent.com/61698250/119322616-10e0c800-bc7e-11eb-82a3-7202a06fa02a.png" width="900" class="center">

Fig 3. PCA of samples with hindlimb and forelimb clusters.

Table 1. Genes identified as significant (p<0.05), their corresponding protein and function of the human ortholog. 

<img src="https://user-images.githubusercontent.com/61698250/119327346-299fac80-bc83-11eb-8cb6-9414fe04c51f.png" width="600" class="center">


### Discussion

Out of the 12 genes that were considered significant 2 are also mentioned in the paper to be involved in limb differentiation. These 2 are SMAD5 and PITX1. SMAD5 is mentioned to be more highly expressed in the forelimb at developmental stage CS15 and a part of the Bmp signalling pathway. This is a pathway that regulates bone formation and interdigit tissue regression (Eckalbar _et al._ 2016). According to Uniprot the human ortholog SMAD5 is a transcriptional modulator activated by bone morphogenetic proteins, which supports this gene as a candidate gene involved in limb differentiation (https://www.uniprot.org/). From the heatmap above (fig. 2) we can also see thet there is a clear trend towards SMAD5 being upregulated in forelimb and downregulated in hindlimb. 

The other gene mentioned in the paper was PITX1. It is said to be one of the genes involved in DNA binding and transcriptional regulation. According to the paper this gene was already known to be specifically expressed in hindlimb (Eckalbar _et al._ 2016). The heatmap (fig. 2) also shows an upregulation of PITX1 in hindlimb vs forelimb. The Uniprot entry says about the human ortholog PITX1 that it may play a role development of structures in the front of the body and in specifying the structure of hindlimb (https://www.uniprot.org/). These findings also strongly support the gene as a gene involved in limb differentiation. 

Apart from the two genes that are also mentioned in the paper 10 more genes were identified as significant. Out of these 3 where identified as pseudogenes (LOC107525405, LOC107525410, LOC107525427), one did not have an identified function (LOC107525399), and 2 were discarded as being irrelevant to limb formation mechanisms (SEC24A, PPP2CA). That leaves 4 genes that might be involved in limb differentiation. These are ZCCHC10, UBE2B, TGFBI, and AFF4. All of these genes are somehow involved in transcription or growth, mechanisms that are relevant to limb formation but may not be directly associated with limb differentiation.     

In conclusion the pipeline was successful in finding some genes that are differentially expressed between the different limbs and some that also seem to be relevant to limb differentiation. Since only a portion of the genome was used to perform the analysis only a few genes out of all that are mentioned in the paper were identified. 

### Github layout

...
