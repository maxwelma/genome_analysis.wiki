### 1.	Software

The genome assembly was performed using the SOAPdenovo software. SOAPdenovo is a software used to assemble Illumina short read sequences into a complete genome. SOAPdenovo uses de Bruijn graph assembly, how this works is explained in _Why are de Bruijn graphs useful for genome assembly?_ (Compeau _et al._ 2011). Shortly it means that a candidate assembly is given by creating a graph that uses the k-mers (subsets of the reads if length k) as the nodes and the overlaps as edges and determining the path of the graph. The graph construction is done by first constructing hash tables of the k-mers for the reads in order to find read overlaps. After constructing the graph reads with errors will case “bulges” in the graph, giving faulty pahs. These bulges need to be removed to give the correct path, therefore the path with the highest number of reads corresponding to it is chosen as the correct alternative. The final Eulerian path through the graph gives the candidate assembly of the genome. 

###  2.	Goal of analysis

Genome assembly is done in order to have a complete genome to use as reference when doing RNA alignment and structural annotation. The goal is to combine the separate reads into one continuous sequence. 

###  3.	Method

SOAPdenovo also ran through Uppmax on the trimmed wgs data. All files and their corresponding settings were specified in the config_file. The parameters for the different setting were defined based on the average insert size which in turn was based on the run information available on ncbi.

###  4.	Results

The resulting assembly files can be found in:
/home/mama5390/genome_analysis/genome_analysis/out_files/assemble_wgs/

###  5.	Discussion

The resulting file from the assembly includes a high amount of contigs, this is discussed further in the section assembly evaluation. This indicates that something has failed during the assembly since the genome is still very fragmented. It is possible that these failures are due to some issues with the settings in the config file or that too small contigs were included in the assembly. The outputted sequence also includes alot of 'N' indicating that alot of gaps have been introduced into the genome that might need to be closed. Due to time limitations the following steps in the pipeline used the reference genome but issues might have been solvable by for example gap closing.

###  6.	File references
**The scripts used:

https://github.com/maxwelma/genome_analysis/tree/main/scripts/assemble_wgs.sh

**The input files used:**

home/mama5390/genome_analysis/data/raw_data/wgs/*.fastq.gz