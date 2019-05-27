# 1. Introduction
This project had the goal of assembling a draft genome for the Durian fruit (Durio zibethinus), which originates from southeast Asia and is known for its sulfur and onion like odor. The fruit carries quite a significant economical value and further study of the plant, its genome and causes of its very distinct odor and smell is definitely warranted.

# 2. Pipeline
## 2.1 Short overview
This pipeline consist of quite a few steps that will be summarized here and further explained later. The data the project had to work with was 
* Pacbio sequences, i.e long reads
* Illumina paired end sequences, i.e short reads
* Illumina paired end transcriptome sequences. Most of the transcriptome reads was trimmed at the start, but one pair of reads was untrimmed and therefor needed trimming. 

## 2.2 Working environment
Before explaining and reviewing these steps it is worth noting the working environment. The project was mostly performed on UPPMAX servers, provided by Uppsala University. The data, code, and most of the results and files are stored on these servers. The UPPMAX servers also provides, in addition to storage, the computational power to run all of the analyses.

The code written and used in this project can also be found on this github page. This was used to handle version control in an easy way since work was done on remote servers as well as locally. Also this provided a good backup of all code since working on remote servers, such as UPPMAX, you can never be to careful in case some crash occurs and files are lost.

## 2.3 Step 1. Genome assembly
The first step for this project is the genome assembly, it's the basis of the research and is needed for most of the other analyses.

### 2.3.1 Genome assembly with "Canu"
To do the genome assembly a _de novo_ whole-genome shotgun assembly was performed with the software "Canu". The sbatch script for this can be found in the code section or here: https://github.com/HampusSoderberg/genome_analysis/blob/master/canu_batch_script.sh 

### 2.3.2 Correcting the genome assembly
Since the genome assembly are based on long reads from Pacbio, it is quite safe to assume that the quality is lacking. So to resolve that issue the genome assembly was corrected, which required two different steps.

First the genome assembly from the previous step was aligned to the short paired end Illumina reads, since these have a better quality. This was done using the software "bwa" and the sbatch script for that can be found in the code section or here: https://github.com/HampusSoderberg/genome_analysis/blob/master/bwa_alignment.sh 

Secondly, and finally, the software "Pilon" was used to improve the quality of the assembly. Pilon is a software that improves assemblies with the help of alignments to the assembly. It improves single base differences, small indels, larger indels or block substitution events, gap filling, and identifies local missassemblies. 

However before Pilon could be used the output of the bwa alignment, which is a .sam file, needed to be prepared. The first step was to convert it into a .bam file, which was done with "samtools".

`samtools view -S -b bwa_output.sam > bwa_output.bam`

It then needed to be sorted, again using "samtools".

`samtools sort bwa_output.bam > bwa_output_sorted.bam`

And lastly it needed to be indexed, again using "samtools".

`samtools index bwa_output_sorted.bam`

(A quick authors note: These oneliners are saved in a script on my code page, however for some reason i had the (quite dumb) idea of writing it in a general way, i.e with "filename.sam" and such instead of my specific file names. From a note in my pilon commands script I do think that this is because I forgot to save these commands at the time I did them, and then later added them as general "this is how you do it" lines. For this pipeline I looked at my file structure to write them as they should be.)

With that done everything is ready to be improved with pilon, which was done with the following command: https://github.com/HampusSoderberg/genome_analysis/blob/master/pilon_command.sh

Now the genome assembly is finished.

## 2.4 Step 2.Transcriptome assembly
To be able to analyze the transcriptome a transcriptome assembly needs to be done. Since the genome assembly had already been done it was decided to do a genome guided transcriptome assembly. For this to be possible both the genome assembly and the transcriptome needed some preparation.

### 2.4.1 Preparing the genome assembly
The genome assembly needed to be indexed in order for the genome guided transcriptome assembly to work. This was done with the software "bowtie", the commands used for that them were as follows:

`module load bioinfo-tools`
`module load bowtie2`

`bowtie2-build \`
	`/home/haso0365/analysis/genome_assembly/pilon/pilon_output.fasta \`
`indexed_genome`