# Purpose and initial data

The purpose of this project was to assemble the genome of `Leptospirillum ferriphillum` which is a bacteria known to be able to oxidize heavy metals and is usually found in mines. This project aims to replicate that of the article [Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilum](https://journals.asm.org/doi/full/10.1128/AEM.02091-17) and thus have the same original data. These are divided in two classes; DNA and RNA. The DNA is in the form of long-reads from PacBio which will be used in order to assemble the genome. The RNA data is used in order to analyze the expression between cultures that have been been continuously grown and those grown on specific minerals to see if there is any difference in their gene expression.


# Canu
An assembly of the genome of `Leptospirillum ferriphillum` was performed with the [Canu software](https://canu.readthedocs.io/en/latest/quick-start.html). This is a popular assembler with a workflow that can be divided into three main phases.
1. Correction - In the initial phase, the DNA reads are overlapped in order to find overlaps with high errors and correct this for the later trimming stage. However, during this step, the longest reads are mainly used.

2. Trimming - This phase will trim the reads so that only the higher quality overlaps are being used for the assembly itself as well as removing regions that may be part of a SMARTbell adapter.

3. Assembly - This is the last step and here the reads from the trimming phase will be ordered into overlapping contigs and a consensus sequence will be generated.

**Command**
canu -p assembly_l_ferriphilum_03_30 -d OUTPUT_DIRECTORY genomeSize=2.4m -useGrid=FALSE -maxThreads=4 -pacbio INPUT_FILES

Above we can see the command used for the assembly
* -p gives the name of the assembly
* -d specifies the output directory of the files created by the software.
* genomeSize gives the approximate size of the genome. This size was taken from the original article.
* useGrid is defined as false in order for the software to be able to run as a batch job on uppmax
* -maxThreads defines the number of cores to be used by the software
* -pacbio tells the software that the reads found in all input files are from PacBio

# QUAST
When the genome has been assembled it needs to be evaluated. This is not entirely performed within the assembler but rather uses another software. In this project, QUAST (QUality ASsessment Tool) was used. This software will give information about the assembly through a number of metrics. Among others found in the [report](https://github.com/SirJohan/Genome-Analysis/blob/main/code/2_genome_evaluation/quast/report.txt), these are a few of greater importance

* Contigs : 2
* Contig length : 2562976 (as compared to 2,569,357 as found in the original article)
* N50 : 2562976
* GC (%) : 54.22 (as compared to 54.19 as found in the original article)

In general, these results are what is expected and they are very similar to that of the original published results.

** Command **
quast.py -o OUTPUT_DIRECTORY CANU_CONTIG_FILE

# Prokka
With an evaluated and assembled genome, the next step is to annotate it. This is performed using PROKKA which is an annotation tool used for annotating prokaryotic, archeal and viral genomes (i.e genomes without introns). With this software we can find multiple features of interest by using multiple different softwares in one. In general, prokka first try to find genes inside of the genome and then, these genes are searched for in databases in order to find their function.

* contigs: 2
* bases: 2583763
* CDS: 2628
* CRISPR: 1
* rRNA: 12
* tRNA: 52
* tmRNA: 1

As can be seen, the software did find quite a lot of coding sequences of various functions along with a few other features. The main outcome from this software however, is to find the CDS regions which it succeeds at doing. In the original article they found 2,541 total number of genes (by using PROKKA as well) which a similar amount. The differences can come from the genome assembly itself being different, through the use of different parameters and software.

** Command **
prokka --outdir OUTPUT_DIRECTORY --force CANU_CONTIGS_FILE

# Blastn


# FastQC


# Trimmomatic


# BWA


# HtSeq


# DeSeq2