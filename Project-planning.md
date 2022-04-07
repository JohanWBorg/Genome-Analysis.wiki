### Aim and focus questions

This project is based around the article [Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilum](https://journals.asm.org/doi/full/10.1128/AEM.02091-17) and will aim to somewhat replicate the results from this study. Through this the main goals of this project is:

* To assemble an entire genom of L. ferriphilum (type strain) from sequence data from PacBio SMRT sequencing and a quality assesment performed.
* To annotate the newly assembled genome
* Synteny comparison of the genome with closley related genomes (different strains of the same bacteria)
* Perform a differential expression analysis based on two differently cultures of L. ferriphilum grown in different environments. One is grown in continuous Fe2+ and on is grown with chalcopyrite). This from RNA transcript data as well as proteomic data.
* If time allows it, additional analysis and goals might also be performed. Some examples of such analysis are, but not limited to the following
    * Refine the assembly by comparing different assemblies from different software
    * Identification of other regions of the genome such as promotors, repeats and important, non-coding regions

Through these goals, two main questions will be answered.
* What does the entire genome of this (strain of) L. ferriphilum look like? 
* How this bacteria manages to survive in such an acid and heavy metal rich environment? These questions can will be answered by following the above stated goals.

***

### Analyses and software

Below follows a description of the main pipeline, in order, and what software will be used.

**DNA assembly**
The goals are mainly analyses which need to be performed based on the same genomic, transcriptomic and proteomic data from the research study. The first step to perform is to assemble the entire genome from the PacBio SMRT sequencing data. This will take the reads from PacBio and create and entire genome based on these reads by overlapping them. The specified software, Canu, will also analyze the quality of the sample.
* Canu - Should take around **11.5** hours given that two cores are allocated for the software

**Assembly evaluation**
The genome will later need to be assessed based on the quality of the assembly which is also performed with some software. These will look at the assembled genome and estimate the quality based on the reads themselves or by comparison to a reference genome. Quest works both with and without a reference genome and will be the software used in this project to evaluate the assembly. A reference genome can be used if wanted adn to be compared to but initially a de novo assembly will be performed and hence no reference genome will be used.
* Quast - Should take **less than 15 min** with one allocated core

**Genome annotation**
After assembly, the genome can be annotated in order to find coding and functional regions. In other words we want to predict some functional elements that is encoded inside of the genome. This can be done using multiple different software as well which will use different methods in order to correctly annotate genomic elements. The one used in this project will be Prokka which combines multiple tools into an automated one by combining structural annotation (finding the elements within the sequence) and functional annotation (assigning functions to said structural elements). This by an internal
* Prokka - Should take less than **5 min** with a single core allocated

**Comparative genomics**
Through the goals, a synteny comparison between sequences will also be needed which can be performed using the local alignment tool BLAST by which the newly generated genome can be aligned and compared to that of already existing genomes for other strains of L. ferriphilum. This is done on a nucleotide level by comparing the sequences of the entire genome against one another.
* Blastn - Uncertain timeframe

**RNA quality control**
Before and after the trimming a software for controlling the quality of the samples can and will be used in order to find out if something is wrong in the data or if special measurements need to be taken. This can be done with a software called FastQC which will control the quality of the reads.
* FastQC

**RNA preprocessing**
The RNA reads from illumina will need to be trimmed and processed which can be done using trimmomatic which can both trim away adapters as well as check for the quality of the reads in order to remove reads that are not of high enough quality for accurate analysis.
* Trimmomatic - About **15 min per file** given two allocated cores

**RNA reads alignment**
After the genome is created and correctly evaluated, we want to align the RNA data onto the genome in order to find where the reads belong and what genes have been expressed. Since the organism in question is prokaryotic, the software will need to be adapted to the lack of introns and splice junctions. For this purpose, the software BWA will be used which is can map the low divergent sequences to the newly created reference genome.
* BWA - Should take around **5 h** with two allocated cores

**Differential expression analysis**
Lastly, we want to perform a differential expression analysis which will determine how much or less the observed genes are expressed between the two different cultures grown in different environments. In order to perform this, the first step is to count the number of reads relating to a specific position (sequence element) in the genome. HTSeq does exactly this by mapping reads to genomic features
* HTSeq - Should take around **8 hours**

This is then followed by the actual differential expression analysis which uses the output from HTSeq by counting the number of reads mapped to each gene and determining the differences between two different samples. In our case the continuously grown culture vs the one grown with chalcopyrite. The software DESeq2 will then be used to estimate the variance and differences in the counted reads against the genomic features between the samples and perform statistical analysis between them.
* DESeq2 - Uncertain timeframe

Above is the main order of analysis that will be performed but in addition to this other software can be used for further analysis. 

![PIPELINE](https://user-images.githubusercontent.com/82644958/162178343-adc17542-122a-4ef0-b43e-c7abc7c55fc9.png)

***

### Time frame and checkpoints
As can be seen above some of the software will take quite a lot of time such as the genome assembly as well as the differential expression analysis. Time will hence be needed to be allocated to these steps in order to make sure that they are performed as planned. This is done by following the main time schedule as seen below.

29/3 - Project plan established and finished

19/4 - Genome assembly and annotation should be finished. This gives about two weeks (plus one week break) of time for the most time consuming part of the analysis
* Canu
* Quast
* Prokka

27/4 - Comparative genomics between the constructed genome and existing ones
* BLAST

11/5 - RNA mapping and differential expression analysis
* Trimmomatic
* BWA
* HTSeq
* DESeq2

18/5 - Project should be finished and handed in 

***

### Data types and storage

For this project the data that will be worked on will mainly be that of DNA and RNA sequences. Through this the different files will mainly be of FASTA, FASTQ, sam or gff files. Due to the rather large size of this data and the large size of the files, it could pose an issue when creating a large number of files. During the course of the project it will be important to keep this in mind and not create or keep unnecessary files in order to keep the total size of the files below 32GB.

***

### Project organization

For information regarding the organization and the general structure of file handling, see [folder structure](https://github.com/SirJohan/Genome-Analysis/wiki/Folder-structure)

