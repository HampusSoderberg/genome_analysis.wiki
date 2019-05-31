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
The genome assembly needed to be indexed in order for the genome guided transcriptome assembly to work. This was done with the software "bowtie", the commands used for that can be seen here https://github.com/HampusSoderberg/genome_analysis/blob/master/bowtie.sh 

### 2.4.2 Preparing the transcriptomes
As mentioned previously most of the transcriptomes were already trimmed in the data that we had, but not all of them. This meant that the rest also had to be trimmed to ensure good quality. To do this "trimmomatic" was used. The commands used for that can be found here https://github.com/HampusSoderberg/genome_analysis/blob/master/trimmomatic_command.sh

When all the transcriptome sequences were trimmed the needed to be aligned to the genome assembly in order for the genome guided transciptome assembly to work properly, this was done with "tophat". The tophat script was submitted as an sbatch and the script can be seen here https://github.com/HampusSoderberg/genome_analysis/blob/master/tophat.sh

Two final steps needed to be done before the transcriptome files were ready. They needed to be merged into one, and then sorted. Both of these steps were done with "samtools" and also in the same script which was submitted as an sbatch. The script can be seen here https://github.com/HampusSoderberg/genome_analysis/blob/master/merge_and_sort.sh. In these steps only 4 of the transcriptome files were chosen to go forward with: SRR6040092 (leaf), SRR6040093 (roots), SRR6040096 (stem) and SRR6040097 (aril). This was done since there had been issues running trinity and this resolved some of those issues. The specific choices was made to represent each part of the fruit that we had a sequences for, i.e leaf, root, stem and aril.

### 2.4.3 Running the genome guided transcriptome assembly
At this stage everything is finally ready for the actual genome guided transcriptome assembly to be performed, which was done with "trinity". As stated before it uses both the genome assembly and the transcriptome as input. Trinity also requires a few more parameters and one in particular felt worth noting in this pipeline since it may be a source of errors, this flag is --genome_guided_max_intron which refers to the max length of introns. In this run it was set to 90000 based on "Theobroma cacao" (which is related to the durian fruit) had roughly a 90000 max intron length, which made it the best guess to be found. In the end it seems like this did not have a noteworthy impact, but since the number could be way off it felt worth mentioning anyway. The max intron length for "Theobroma cacao" was found here https://www.ncbi.nlm.nih.gov/genome/annotation_euk/Theobroma_cacao/100/. The script to run trinity was submitted as an sbatch and can be seen here: https://github.com/HampusSoderberg/genome_analysis/blob/master/trinity.sh

## 2.5 Genome annotation
With the transcriptome and genome assemblies done it was time to work on the genome annotation, for this "Maker2" would be used. The Maker pipeline used takes its inspiration here https://reslp.github.io/blog/My-MAKER-Pipeline/, although not everything in that pipeline was done. The pipeline goes in cycles of performing Maker, training with "snap", and again performing maker. This is explained in further detail below.

The maker runs and commands used between have their own directory in the code section. This directory at its current state only reflect the last maker run. Note that not all the files that are actually in that directory are on github, only the ones that felt relevant to upload. In the maker directory the sbatch run script, which has been the same for all maker runs, can be found. A direct link to that script: https://github.com/HampusSoderberg/genome_analysis/blob/master/maker/maker_run.sh. The file where settings changed is the "maker_opts.ctl" file.

An authors note is that I made a mistake here and forgot to save the "maker_opts.ctl" file from each individual run, so I only have the last version from the third maker run (which is the same as in the second run). However after each run of maker I did copy a backup of the output. So from that I have the "maker_opts.log" file, so I uploaded those to the github page and will link them at the appropriate times below. Those seem to contain all the relevant information except that the beginning of the paths are changed so they start with "/domus/h1/haso0365/..." instead of "/home/haso0365/" as I wrote. I do not know if that change is made by maker or UPPMAX, but hopefully that is fine.

### 2.5.1 The first Maker2 run
The first run begins with some set up. First the command seen below which creates all of the .ctl (control) files needed.

`maker -CTL`

The file that was altered for this specific maker run was the "maker_opts.ctl" file. As explained above I do not have that file anymore but I have the log file here: https://github.com/HampusSoderberg/genome_analysis/blob/master/maker_opts_first_run.log.

After making the relevant changes to the "maker_opts.ctl" file the first maker run was started using the run script linked above.

### 2.5.2 The second Maker2 run
Before being able to run maker for the second time some preparation needed to be done. The goal is to train the gene predictor SNAP to create an hmm model before the new run. To do that the results from the first run needed to be 
*Extracted 
*Files for snap generated *Validate said files 
*Remove potential errors and re-validate 
*Create remaining files for SNAP
*And finally train SNAP

Worth noting here is that the validation found 1052 genes, 323 warning, and 2 errors. The errors was removes so the re-validation found 1050 genes, 321 warnings, and 0 errors. All of the commands used for these steps can be found here: https://github.com/HampusSoderberg/genome_analysis/blob/master/maker/prepare_for_second_maker.sh.

With that done the "maker_opts.ctl" file was slightly altered and can be seen here: https://github.com/HampusSoderberg/genome_analysis/blob/master/maker_opts_second_run.log. After that maker was started again with the same run script as before.

### 2.5.3 The third, and final, Maker2 run
The preparation for this run was almost the exact same as the preparation for the second run with one exception. The validation of the result from the second run found 810 genes, 110 warnings, and 0 errors. This means that the commands to remove the errors, as seen below, was not used at all. But otherwise the commands are the same. 

`# Identify errors:`

`cat snap_validate_output.txt | grep "error"`

`# Remove errors:`

`grep -vwE "MODEL491" genome.ann > genome.ann2`

`grep -vwE "MODEL1046" genome.ann2 > genome.ann3`

`# See if errors are fixed:`

`fathom genome.ann3 genome.dna -validate`

`rm genome.ann2 genome.ann`

`mv genome.ann3 genome.ann`

After the preparation for the third run it was executed in the same manner as the second. The results of this run are what was used for further analysis in the rest of the pipeline. The validation of this result showed the same as the validation of the second run, i.e 810 genes, 110 warnings, and 0 errors.

## 2.6 Differential expression analysis
With the annotation complete it was time to move on to the differential gene expression. This consist of two steps, preparation and the actual execution. The preparation is to count all the reads, for this "htseq" was used. This checks how many mRNA reads that are mapped to every gene, i.e we can see how much they are expressed. And the second step is a more complex analysis that was performed in R with the "DESeq2" library.

### 2.6.1 Preparation
As mentioned above all the reads needed to be counted. To do this we needed the transcriptome sequences aligned to the genome assembly, i.e the tophat output, to be sorted. This had been done previously, but in a script that also merged they are not suppose to be here. So a new script was made to only sort these transcriptome sequences, again with "samtools", the script is seen here: https://github.com/HampusSoderberg/genome_analysis/blob/master/sort_tophat_output.sh.

We also needed the resulting annotation file from the third Maker2 run, in this case the .gff file, for "htseq" to be able to count. However we needed it in .gtf format so it was converted, at the moment I have misplaced this command but hopefully I have replaced this with the actual command by the deadline. 

With the annotated .gtf file as well as the aligned and sorted transcriptome files the "htseq" count could be performed, which was done with this script: https://github.com/HampusSoderberg/genome_analysis/blob/master/htseq.sh.

### 2.6.2 Executing the final differential expression analysis
As mentioned before this was done in R with the library "DESeq2". It required only the read counts from the previous step, the script is seen here: https://github.com/HampusSoderberg/genome_analysis/blob/master/plot.R.

## 2.7 Quality controls
Quality controls are of course an important step in any pipeline such as this one. One could argue that a few of the following controls should have been done much earlier in the pipeline, and I would probably agree. But with stress and inexperience a few mistake was made during this project, and this was one. Some quality controls were nonetheless performed, and they are represented below.

### 2.7.1  Quality control of the genome assembly
To assess the quality of the genome assembly it was uploaded to an online service called QUAST. It found a total of 744 contigs, where the original article states that it should only be 1. So there is a problem here. How big and how damning of a problem, I do not know. 

### 2.7.2 Quality comparison of the transcriptomes
A quality control of the transcriptomes was also performed. A comparison between the quality before trimming and after was performed on the pair that lacked trimming. The output looks mostly as expected, a noticeable quality improvement when trimming the reads. Although the quality of untrimmed was higher than I expected.

## 2.8 Biological conclusions
To try and draw some biological conclusions we needed to take a closer look on the amino acid sequences produced by "Maker2" and perform some functional annotation. This was done with the online software "eggNOG-mapper", which performs functional annotation based on fast orthology assignments using clusters and phylogenies.

The "eggNOG-mapper" also indirectly helped with making some biological conclusions. In the differential expression analysis a heatmap over the top 35 differentially expressed genes was created. With the results of the "eggNOG-mapper" it is possible to see which proteins are over- and underexpressed in the different parts of the fruit, which is further seen in the result section of this wiki. 
