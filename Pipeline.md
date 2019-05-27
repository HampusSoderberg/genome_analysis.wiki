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
To do the genome assembly a _de novo_ whole-genome shotgun assembly was performed with the software "Canu". The script for this can be found in the code section or here: https://github.com/HampusSoderberg/genome_analysis/blob/master/canu_batch_script.sh

canu, align short read BWA, pilon