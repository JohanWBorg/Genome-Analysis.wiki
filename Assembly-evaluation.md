
![image](https://user-images.githubusercontent.com/82644958/168055197-af891762-f2ba-475f-ae6c-b6139db8b11d.png)

- What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

The N50/N90 are corresponding to the length of the smallest contig where, combined with contigs of the same or longer length, will make up at least 50% of the entire genome length. In the case of N90 the percentage is instead 90% (as compared to 50% for N50). The value of N50/N90 can therefor give an indication of the contiguity of the assembly and higher values indicate higher quality since a smaller amount make up a large part of the genome. Different measurements give different indications of the quality and a combined analysis of multiple will give the best view.

- How does your assembly compare with the reference assembly? What can have caused the differences?

For this a mummerplot have to be performed

- Why do you think your assembly is better/worse than the public one?

Different assemblers have been made as well as assumptions of the quality of the reads in question. Since we do not have first hand access to the reads nor when they where sequenced.

- When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?