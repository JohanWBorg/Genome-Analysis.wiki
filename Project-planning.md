This project is based around the article [Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilum](https://journals.asm.org/doi/full/10.1128/AEM.02091-17) and will aim to somewhat replicate the results from this study. Through this the main goals of this project is:

* To assemble an entire genom of L. ferriphilum (type strain) from sequence data from PacBio SMRT sequencing and a quality assesment performed.
* To annotate the newly assembled genome
* Synteny comparison of the genome with closley related genomes (different strains of the same bacteria)
* Perform a differential expression analysis based on two differently cultures of L. ferriphilum grown in different environments. One is grown in continuous Fe2+ and on is grown with chalcopyrite). This from RNA transcript data as well as proteomic data.
* If time allows it, additional analysis and goals might also be performed. Some examples of such analysis are, but not limited to the following
    * Refine the assembly by comparing different assemblies from different software
    * Identification of other regions of the genome such as promotors, repeats and important, non-coding regions

Through these goals, two main questions will be answered. The first being what does the entire genome of this (strain of) L. ferriphilum look like? The second being how this strain manages to survive in such an acid and heavy metal rich environment? These questions can will be answered by following the above stated goals.

***

The goals are mainly analyses which need to be performed based on the same genomic, transcriptomic and proteomic data from the research study. The first step to perform is to assemble the entire genome from the PacBio SMRT sequencing data. This will take the reads from PacBio and create and entire genome based on these reads by overlapping them. Perhaps the data needs to be cleaned up but due to the given method (PacBio SMRT) this might not be needed.
* Canu - Should take around 11.5 hours given that two cores are allocated for the software

The genome will later need to be assesed based on the quality of the assembly which is also performed with some software. Here are multiple different which can be compared against one another since they are quite fast. These will look at the assembled genome and estimate the quality based on the reads themselves or by comparison to a reference genome.
* Quast - Should take less than 15 min with one allocated core
* MUMmerplot - Should take less than 5 min with one allocated core

After assembly, the genome can be annotated in order to find coding and functional regions. This can be done using multiple different softwares as well which will
