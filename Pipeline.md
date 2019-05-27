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
To do the genome assembly a _de novo_ whole-genome shotgun assembly was performed with the software "Canu". 

`#!/bin/bash -l`

`#SBATCH -A g2019003`
`#SBATCH -p core`
`#SBATCH -n 4`
`#SBATCH -t 20:00:00`
`#SBATCH -J canu_alignment`
`#SBATCH --mail-type=ALL`
`#SBATCH --mail-user hampus.soderberg.0361@student.uu.se`

`# Load modules`
`module load bioinfo-tools`
`module load canu/1.7`

`# Commands`
`canu \`
`	-p canu_genome_assembly \`
`	-d /home/haso0365/analysis/genome_assembly/canu \`
`	genomeSize=36M \`
`-pacbio-raw /home/haso0365/data/raw_data/pacbio/SRR6037732_scaffold_11.fq.gz`

canu, align short read BWA, pilon