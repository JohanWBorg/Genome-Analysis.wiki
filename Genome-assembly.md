Here information regarding the genome assembly can be found such as scripts and information about the used software, Canu

- What information can you get from the plots and reports given by the assembler (if you get any)?


- What intermediate steps generate informative output about the assembly?


- How many contigs do you expect? How many do you obtain?
Given enough coverage and if all reads combined will cover the entire sequence of the to be assembled genome, then we would expect only a single contig which corresponds to the entire genomic sequence. This is often not the case and multiple contigs might (and often will) show up since the software cannot assemble them exactly as they are supposed to be. This could be due to a number of reasons such the the reads are of poor quality and therefore have been excluded or the sequences are troublesome with many repetetive sequences for example. This makes the assembly a lot harder to perform and can result in multiple contigs.

- What is the difference between a ‘contig’ and a ‘unitig’?
In (very) short words a unitig is a sort of contig but a contig is not _necessarily_ a contig. Both are made up of reads or fragments that are overlapping but a unitig is defined as being a unique result of such overlaps where there are no other possible internal overlaps where a contig is simply a set of overlapping reads.

- What is the difference between a ‘contig’ and a ‘scaffold’?
These are two different levels of the assembly where contigs consist of overlapping reads (without any gaps inside of them), but scaffolds will consist of contigs that are separated by larger or smaller gaps in the sequence. The lowest level, i.e the reads build up the contigs through overlaps in the sequences which in turn are structured into scaffold of gap separated contigs.

- What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?


- Some assemblers can include a read-correction step before doing the assembly. What is this step doing?


- How different do different assemblers perform for the same data?


- Can you see any other letter apart from AGTC in your assembly? If so, what are those?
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
