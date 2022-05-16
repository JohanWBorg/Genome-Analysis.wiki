Here information regarding the genome assembly can be found such as scripts and information about the used software, Canu

- _What information can you get from the plots and reports given by the assembler (if you get any)?_

Since canu was used for the assembly, there are no plots (although there is an evaluation using mummerplot that can be found [here](https://github.com/SirJohan/Genome-Analysis/wiki/Assembly-evaluation)). However, there is a [report](https://github.com/SirJohan/Genome-Analysis/blob/main/code/1_genome_assembly/canu/assembly_l_ferriphilum_03_30.report) available that is given from the software. In this report we can see the length of the different reads as well as different ranges as well as other more detailed specific information about certain steps such as the trimming of bases.

- _What intermediate steps generate informative output about the assembly?_

The software work in three main stages. The correction stage by which the files are analyzed and their correct lengths are estimated for passing to the next stage. This stage is called trimming by which the overlaps and reads from the first stage are trimmed to their corrected lengths. In order to perform this, the software try to locate unsupported regions and remove these in the overlaps. The third and final stage will create the best overlap graph based on the trimmed reads and try to identify sequencing errors in the reads before finalizing the contigs.

- _How many contigs do you expect? How many do you obtain?_

Given enough coverage and if all reads combined will cover the entire sequence of the to be assembled genome, then we would expect only a single contig which corresponds to the entire genomic sequence. This is often not the case and multiple contigs might (and often will) show up since the software cannot assemble them exactly as they are supposed to be. This could be due to a number of reasons such the the reads are of poor quality and therefore have been excluded or the sequences are troublesome with many repetitive sequences for example. This makes the assembly a lot harder to perform and can result in multiple contigs.

- _What is the difference between a ‘contig’ and a ‘unitig’?_

In (very) short words a unitig is a sort of contig but a contig is not _necessarily_ a contig. Both are made up of reads or fragments that are overlapping but a unitig is defined as being a unique result of such overlaps where there are no other possible internal overlaps where a contig is simply a set of overlapping reads.

- _What is the difference between a ‘contig’ and a ‘scaffold’?_

These are two different levels of the assembly where contigs consist of overlapping reads (without any gaps inside of them), but scaffolds will consist of contigs that are separated by larger or smaller gaps in the sequence. The lowest level, i.e the reads build up the contigs through overlaps in the sequences which in turn are structured into scaffold of gap separated contigs.

- _What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?_

If the sequence of a read is thought of as a string then k-mers will be a substring of joined characters in that string. In short, it is a smaller part of the read or sequence. The k stands for the number of characters in that substring, such as a 4-mer for example will have 4 characters in its substring. These can (of course) be of different lengths and shorter or longer k-mers will have advantages and disadvantages. When assembling, one looks at all possible k-mers from different reads and find overlaps through these. With shorter k-mers this directly implies more data to analyze since the longer the k-mer the fewer can exist. So in order to reduce the complexity of the data, it is beneficial to use longer k-mers. The longer k-mers also hold more infromation than the shorter ones since an overlap of 10 bases is more informative than 3. The smaller k-mers will however also increase the chance of having an overlap which is needed in order to assemble (genome) sequence.

- _Some assemblers can include a read-correction step before doing the assembly. What is this step doing?_

This step, which is also included in the canu software, will find overlaps with high errors and try to correct this bases for the later assembly. Some reads can also be trimmed during this step

- _How different do different assemblers perform for the same data?_

Different assemblers can perform differently on the same data based around the structure and workflow of the different assemblers.

- _Can you see any other letter apart from AGTC in your assembly? If so, what are those?_

It is true that the sequence should only contain the four letters AGCT since these are the four nucleotides of DNA. However, when sequencing, there are sometimes uncertainties on which of the nucleotides a position has but one or more can be excluded. This brings up the need for new letters that corresponds to two or more of the bases. Such as:
    - W : A or T
    - S : G or C
    - M : A or C
    - K : G or T
    - R : A or G
    - Y : C or T
    - B : Not A
    - D : Not C
    - H : Not G
    - V : Not T
    - N : Any of the bases
