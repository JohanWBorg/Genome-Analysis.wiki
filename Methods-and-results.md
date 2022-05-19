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

In general, these results are what is expected and they are very similar to that of the original published results. However, worth noting is that I, as well as the original article found 2 contigs even though only 1 is expected. As stated in the article, they believe that a virus of some sort have gotten mixed up with the sample due to the small size of that contig (20787bp).

**Command**
quast.py -o OUTPUT_DIRECTORY CANU_CONTIG_FILE

## Mummer / mummerplot
In order to compare the genome to that of the reference genome (the one found in the original article) mummerplot was used. This gave rise to the figure seen below where the X-axis represent the positions on the reference genome and the Y-axis represent the positions in my assembled genome. A pure linear line would indicate that the genome is identical and we can see that this is almost the case here. Although we would like the see a line from the bottom left to the top right, having a line from the top left to the bottom right simply means that the alignment has been between a forward and reversed strand. The cut in the blue line comes from the way prokaryotic DNA is defined. Since it is circular, the genome does not have a strictly defined starting point and if I where to shift the starting point somewhat, the alignment would instead be an unbroken blue line.

![image](https://user-images.githubusercontent.com/82644958/168055197-af891762-f2ba-475f-ae6c-b6139db8b11d.png)

**Command**

mummer -mum -b -c $reference $genome > ref_match.mums

mummerplot --prefix=ref_match ref_match.mums

gnuplot ref_match.mums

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

**Command**
prokka --outdir OUTPUT_DIRECTORY --force CANU_CONTIGS_FILE

# Blastn
With a finished genome, we can use this to compare the genome of _Leptospirillum ferriphillum_ and other species within the same family. In my case, I compared the genome to that of _Leptospirillum ferrooxidans_ taken from [here](https://www.ncbi.nlm.nih.gov/nuccore/AP012342). After the comparison, the output comparison file was viewed with artemis comparison tool (ACT) which gave rise to the figure seen below.

![act](https://user-images.githubusercontent.com/82644958/168048198-ca16b62d-555b-4cc0-8c8a-79fe221a8207.png)

In this image, we can see _Leptospirillum ferriphillum_ (my assembly) at the top and the genome of _Leptospirillum ferrooxidans_ on the bottom. The blue lines indicate regions that have been inversed while the red lines indicate regions that might have moved around but the orientation remains the same. From the image we can see that a lot of the genome is shared but is has been moved around quite a bit.

**Command**
blastn -task blastn -query CANU_CONTIG_FILE -subject $l_ferrooxidans -outfmt 6 > $result_folder/comparison.crunch

* -task : decides what kind of comparison to make, in this case blastn for nucleotide comparison.
* -query : gives the sequence we wish to compare to the subject
* -subject : gives the "database" we wish to compare the query to, in this case, the other species.
* -outfmt : decides the output format. Since this would be read by artemis at a later step, I chose 6 which stands for tabular. This gives 12 columns with information regarding each overlap in sequences.

# FastQC
Before starting to process the RNA reads that are used for the differential expression analysis, we need to analyze the quality of said reads. This was built into the DNA assembler (canu) and was hence not needed. Nevertheless, fastqc is a software that will analyze .fastq files and give out informative metrics about the reads. This is usually done before and after trimming (which is the next step). The fastq files have a well defined structure of with the sequence along with a score for the quality of each of the bases.

### Before trimming
<p float="left">
  <img src="https://user-images.githubusercontent.com/82644958/168801041-8419a26c-a296-43d1-adee-7c542373200b.png" width="400" />
  <img src="https://user-images.githubusercontent.com/82644958/168801203-47052e41-d08b-48ff-b4a5-e6cfcac587a1.png" width="400" />
</p>

### After trimming
<p float="left">
  <img src="https://user-images.githubusercontent.com/82644958/168801407-4264c041-3c7b-4d01-9a13-0363c31f5e1d.png" width="400" />
  <img src="https://user-images.githubusercontent.com/82644958/168801475-8e2d166c-ba71-42c8-872d-681d97594959.png" width="400" />
</p>

Among other figures, these are two of the more informative ones. To the left, the sequence length distribution is obtained and to the right we can see the general quality for each of the positions in the reads. As can be seen, before trimming we have quite the distinct sequence length distribution with length being within 2 nucleotides from one another. This could probably be exaplained by them coming directly from the Illumina sequencing technology and therefor they are sequenced to a specific length. When looking at the quality report we can see that the further along the sequence, the poorer the quality. This is however rather expected before trimming the sequences where the poorer quality is removed along with adapters and such. If we compare these figures to those after trimming, we can see that the sequence distribution is quite drastically changed. We now have reads ranging from ~40 bp to ~120 bp which could be explained by removing the longer reads with poorer quality. This is also seen in the quality figure where the quality of the bases in the end of a sequence have been drastically increased.

**Command**
fastqc -t 2 INPUT_FILES -o OUTPUT_DIRECTORY

# Trimmomatic
As explained for the fastqc software, the raw RNA reads are often of suboptimal quality along with having adapters bound to them. Trimmomatic is a software which will remove these reads and make sure that the analysis is performed on reads of higher quality. The program takes in a lot of parameters deciding on how and what kind of bases that are supposed to be removed. The parameters that where used can be seen below and as seen in the figures above, the trimming lead to a more even distribution of sequence lengths as well as a overall high quality for each position in the reads.

**Command**
trimmomatic PE -phred33 FORWARD_SEQ REVERSE_SEQ
FORWARD_PAIRED FORWARD_UNPAIRED REVERSE_PAIRED REVERSE_UNPAIRED
ILLUMINACLIP:ADPATER:2:30:10 SLIDINGWINDOW:4:15 LEADING:3 TRAILING:3 MINLEN:40 MAXINFO:40:0.5

* PE : Tells the software to run in paired end mode
* -phred33 : Tells which quality encoding to use for the quality values.
* ILLUMINACLIP : Cuts adapters and other sequences that are specific to illumina. The adapter argument species a fastafile with the adapters that are being used (found internally within trimmomatic). The following numbers are, in order: seed_mismatches which gives the number of accepted mismatches to still be classified as a match. Secondly, palindrome_clip_threshold specifies the accuracy needed for adapter ligated reads for PE palindrome read alignment. Lastly, simple_clip_threshold specifies accuracy needed for a match between an adapter and a read.

# BWA
After the RNA reads have been trimmed it is time for them to be mapped back onto the assembled genome. This was performed using BWA. Using the genome created by canu along with the paired reads created by trimmomatic, the RNA reads are mapped onto the genome. This is the basis of the differential expression analysis by which the number of reads that are mapped to each feature of the genome is analyzed. At first, a .sam (sequence alignment map) file is created to store this information but these files are rather large so in order to save space, bwa command is piped into a samtools command by which this file is transformed into a .bam file which is the binary version of the same kind of file.

**Command**
bwa index CANU_GENOME
bwa mem -t 4 CANU_GENOME FORWARD_PAIRED_READ REVERSE_PAIRED_READ | samtools sort -@ 4 -o OUTPUT_FILE.bam

At first the assembled (reference) genome is indexed following the actual alignment.
* mem : was used since the reads in question are ~100bp and outperformed the backtrack version of the software.
* -t / -@ : Gives the number of cores that are to be used by the program
* -o : Decides the output file

# HtSeq
HtSeq comes in after we have aligned each read to the genome that was assembled in the beginning. Now we wish to count how many reads that where assigned to each and every feature in the genome. For this we cannot use the standard contig file with the genomic sequence but rather the annotated .gff file along with the previously created bam files. This will give rise to a tabular file with the number of counted reads for each feature for each sample taken. In my case there will be five different samples and a subset of the file can be seen in the figure below.

![image](https://user-images.githubusercontent.com/82644958/168822224-2d1a6879-ec2d-44b6-80bb-d6ca5e0b60d1.png)

**Command**
htseq-count -r pos -i ID -s no -t CDS  -f bam BAM_FILES GFF_FILE > OUTPUT_FILE

* -r : Gives input on how the bam files are sorted, in this case they where sorted by position
* -i : Gives the feature ID from the .gff file. The ID was used to uniquely identify these features
* -s : Whether or not a feature is specific to a strand or not. In this case, if there is a match on any of the strands relating to a specific feature, these will be included.
* -t : Decides the feature type that will be analyzed. Coding sequences are used since they give rise to these RNA reads and can be compared between the samples.
* -f : Format of the input data

# DeSeq2
The last step of this workflow is the differential expression analysis which is based around the number of reads that where mapped to the genomic features. This is performed using a software called DeSeq2 which is a module built into R. This package will statistically perform the differential expression analysis based on the counts given from HtSeq and compare the two different cultures of _Leptospirillum ferriphillum_ (one grown continuously and one grown on minerals). The software then compares the expression levels of the cultures as a log2 fold change of log2(minerals/continuous).

<p float="left">
  <img src="https://user-images.githubusercontent.com/82644958/168262971-9ca5261d-7fdf-49e9-a62b-1e670eb40add.png" width="400" />
  <img src="https://user-images.githubusercontent.com/82644958/168262963-be96de7e-0fec-4cc3-b1e7-0810f62532d2.png" width="400" /> 
</p>

The resulting figures can be seen above. On the X-axis we can see the mean number of reads that where mapped to the corresponding feature. On the Y-axis we can see the log2 fold change and as indicated, this is on the form log2(mineral/continuous). This means that a positive value indicates that the feature is expressed more in the **mineral** culture and a negative indicates that the feature is expressed more in the **continuous** culture. The blue spots indicate that the data point is statistically significant in that the p-value for that specific point is less than 0.01. Grey points indicate that the p-value is higher than 0.01. The difference between the left and right figure is that the right figure shows a log fold shrinkage by which the lower counted genes have been reduced since genes with a lower expression can have a higher relative log fold change.

However, as can be seen in the images, we can conclude that there most certainly is a statistically significant difference between the two cultures regarding how much certain genes are expressed. Therefore we can conclude that the bacteria is reacting to its environment. Nevertheless, without further analysis, we do not know which these genes are and what kind of effect the different expression levels has one the bacteria itself. Along with this, since the cultures are normalized to themselves (rather than to a control group) we cannot know if the mineral-grown culture has increased expression of a gene or if the continuously grown culture has decreased its expression. This is due to the change being relative to one another. What is certain however, is the fact that the cultures are expressing themselves differently and that this difference is statistically significant.

![plot_counts](https://user-images.githubusercontent.com/82644958/168262970-4f3b16b1-f6c5-4eb3-896d-7eb140944c24.png)

In the last image we can see an example of one of the features with the lowest available p-value. As can be seen, this specific feature has a rather high count for the mineral group but a low value for the continuously grown culture. A similar figure could be made for every single data point in the two figures above.

# Result and conclusion
in conclusion the entire pipeline works as expected and initial goals have been met. A de novo fully annotated genome of _Leptospirillum ferriphillum_ has been created and its quality metrics show similar values to that of the original published article. After the genome had been assembled a synteny comparison was made, comparing the genome to that of _Leptospirillum ferrooxidans_ which showed a high level of similarity as can be seen above. The RNA reads were also quality controlled and trimmed as well as mapped onto the newly created genome and each step along the way showed promising results. The following differential expression analysis showed, as presumed, that the differently grown cultures did in fact also have a significantly different expression pattern of the identified features.


The two main questions that were stated in the project plan can hence be answered.
* What does the entire genome of this (strain of) L. ferriphilum look like?

The entire genome was created as well as annotated and can be found [here](https://github.com/SirJohan/Genome-Analysis/blob/main/code/3_genome_annotation/prokka/PROKKA_04052022.gff) but it is too large to view here in github.
* How this bacteria manages to survive in such an acid and heavy metal rich environment? These questions can will be answered by following the above stated goals.

How _exactly_ the bacteria manages to survive in this kind of environment is not fully understood from this project. This would require further analysis. However, we can conclude that the species does have the adaptability within its genome to change the expression level of certain genes (increase or decrease) in order to adapt and thrive.

