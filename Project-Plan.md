# Project Plan
## What is the aim of the project? What question do I wish to answer?
The aim of this project is to analyze the genome of the durian fruit. The fruit has quite a bit of commercial value and the goal is to further understand the fruits evolution, genetic functions and possibly find the reason for it's very distinct smell and taste. Which will be done by creating a draft whole-genome assembly.

## What type of analyses will be used, by what software, and in what order? Do any of them create a potential time bottleneck? 

### 1. Genome assembly
The genome assembly will be done with Pacbio data and the software Canu (17h, 4 cores). Since Pacbio tends to have a high rate of error the reads will be corrected using Illumina reads with the software Pilon (30 min, 2 cores). Further quality assessment will be done by using the software Trimmomatic, but only on one sample, and the quality of reads will be compared before and after Trimmomatic.

The genome assembly will be aligned with BWA.

## Assembly evaluation
We will evaluate the assembly with BCFtools and MUMmerplot.

### 2. Transcriptome assembly
The transcriptome assembly will be done with the software Trinity (5.5h, 4 cores).

### 3. Genome annotation and RNA mapping
Will use the software Maker2 (12h with 4 cores, 6h with 4 cores (typo in manual?)). Possibly twice?

### Potential time bottlenecks
All the planned runs in this project takes a quite reasonable time. The biggest potential bottleneck is the Genome assembly with Canu in the beginning, which will take ~17h. So need to be careful about getting that up and running asap when the work begins. 

The annotation with Maker2 could also take quit a bit of time. Luckily this is at the end of the practical part of the project so as long as I make sure to follow the time plan it should not be an issue.

## Time plan
To make sure I manage my time properly I plan to at least follow the deadlines suggested in the lab manual. If something gets done earlier than great, but I will make sure not to fall behind that to ensure that I have enough time for the analysis. Which leaves me with the following deadlines:

* 4/4-19: Finish the project plan
* 12/4-19: Be done with the genome assembly
* 24/4-19: Finish the transcriptome assembly
* 2/5-19: Finish the genome annotation
* 7/5-19: Finish the RNA mapping
* End of course: Be done with the analysis and submit the entire project.

## What types of data will I be handling and how?
At the time of writing this I do not know the size of the data, except that it will be large. The data will be DNA and RNA sequences, these will mostly be stored on a virtual machine on uppmax and some data might be temporarily stored on my personal computer if it's not to large and I want to do some work from home. The code I write and use will be stored on this github, where the version control will also occur. 

## Organization of data
Keeping the data organized will be a high priority during this project since it makes everything go a lot easier and smoother. Everything will be carefully named in a clear way. Metadata will be stored in a libreoffice spreadsheet, probably on my own computer for the most part. All the raw data and analysis data will for the most part be stored on a virtual machine from uppmax, with a carefully designed and often "cleaned up" file structure. All code and the codes version control will be done with github. 