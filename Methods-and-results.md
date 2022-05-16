# Purpose and initial data

The purpose of this project was to assemble the genome of `Leptospirillum ferriphillum` which is a bacteria known to be able to oxidize heavy metals and is usually found in mines. This project aims to replicate that of the article [Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilum](https://journals.asm.org/doi/full/10.1128/AEM.02091-17) and thus have the same original data. These are divided in two classes; DNA and RNA. The DNA is in the form of long-reads from PacBio which will be used in order to assemble the genome. The RNA data is used in order to analyze the expression between cultures that have been been continuously grown and those grown on specific minerals to see if there is any difference in their gene expression.


# Canu
An assembly of the genome of `Leptospirillum ferriphillum` was performed with the [Canu software](https://canu.readthedocs.io/en/latest/quick-start.html). This is a popular assembler with a workflow that can be divided into three main phases.
1. Correction - In the initial phase, the DNA reads are overlapped in order to find overlaps with high errors and correct this for the later trimming stage. However, during this step, the longest reads are mainly used.

2. Trimming - This phase will trim the reads so that only the higher quality overlaps are being used for the assembly itself as well as removing regions that may be part of a SMARTbell adapter.

3. Assembly - This is the last step and here the reads from the trimming phase will be ordered into overlapping contigs and a consensus sequence will be generated.


# Prokka


# Blastn


# FastQC


# Trimmomatic


# BWA


# HtSeq


# DeSeq2