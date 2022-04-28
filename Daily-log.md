28/3
> Finished working on the project plan and got more understanding on how the different parts of the project are (and should be) connected. Also gained more understanding for the timeframe of the project

30/3
> Sent out a batch job for the genome assembly using canu after some errors regarding the software. The later version (2.2) could not send out batch jobs itself on uppmax and due to this canu v2.0 is used instead. Also started to look into trimmomatic for the preprocessing of the RNA reads.
Later in the evening the assembly finished after ~3h (which was a lot less than expected)

1/4
> Fixed and sent out the RNA preprocessing job using trimmomatic.

5/4
> Created batch job for and executed quast followed by the same for prokka. This was done for the contigs created by canu in the genome assembly.

7/4
> Updated the figure showing the pipeline in the project plan as well as added information regarding the user of FastQC as a quality control. Also updated the repository by removing some of the folders and only keeping information regarding the scripts and some results. Also started to describe the assembly, evaluation and annotation in the wiki page by answering the question regarding those analyses.

8/4
> Worked on the mapping the trimmed RNA reads to the genome created by canu. Sent out the script at about 15 and awaits response but hopefully it works.

19/4
> Sent out Blast comparison between L.ferriphilum and L.ferrooxidans.

21/4
> Started to work with the HtSeq software but could not manage to get it working. Will continue next time.

27/4
> Continued with HtSeq and managed to send out a (hopefully) working job after contact with the lab assistants

28/4
> The HtSeq result was fine and does indeed show the aligned reads per file. Continued work with the differential expression analysis but did not manage to fix this in its entirety