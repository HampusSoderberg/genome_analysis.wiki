# 5/4-19
Set up my file structure, at least preliminary version. Got familiar with how to work on uppmax. Did a test run for genome assembly of the first 16 rows of pacbio raw data, which when well so lastly I started a full genome assembly on all the pacbio data.

# 10/4-19
Submitted the scripts made to github and started using git properly. Created index for the alignment with illumina using BWA. Wrote a bashscript to run my BWA and submitted it.

# 11/4-19
Prepared the bwa output for use in pilon, see scripts. Ran the pilon with the alignment from canu and the prepared bwa output.

# 12/4-19
Had all files in the transcriptome data instead of just the relevant ones. Removed the symbolic link and redid it to only have data relevant to my project. Prepared bash script for running "trimmomatic" and ran it to trim the scaffolds that needed to be trimmed. 

# 25/4-19
Planned out what need to be done to finish the transcriptome assembly, which is: "bowtie" to index the genome sequence from pilon,  "tophat" to align it to the genome sequence, then merge and sort with samtools and finally use "trinity" to get a genome guided transcriptome assembly (since it's align to the genome with "tophat"). Note that all those steps should have been completed by yesterday to follow the plan so some intense work to catch up needs to be done.

# 2/5-19
Wrote a functioning script to run bowtie which indexed the genome sequence acquired from pilon.

# 21/5-19
Wrote a script to run tophat to align the trimmed transciptome files to the indexed genome assembly, and submitted it.

# 22/5-19
Wrote and submitted a script for running samtools to merge and sort the aligned transciptome files from tophat in order to prepare them for trinity. Based on instructions given to us in class I merged the SRR6040092, SRR6040093, SRR6040096 and SRR6040097 scaffolds and left the others out. They were chosen to get one from leaf, roots, stem and aril(seed). 

Also worked on a script to run trinity to perform the transcriptome assembly. I used --max_memory 15G from a recommendation I found stating that you should use the minimum 15-20G if you're sharing memory with others and don't want to use up to much resources. I decided to guess the maximum intron length as 90000 based on the original paper mentioning "Theobroma cacao" as a relative of the durian fruit and I found that according to "NCBI Theobroma cacao Annotation Release 100" (https://www.ncbi.nlm.nih.gov/genome/annotation_euk/Theobroma_cacao/100/) it has a maximum intron length of just about 90000.

# 23/5-19
Trinity was finished so in order to do the genome annotation I started the process of running "Maker". The run script was finished and the batch job submitted.

# 24/5-19
Prepared the output from the first maker run for the second maker run by training the hmm with SNAP. Started a new maker run again. All commands used can be found in the maker folder among the code. 

In the mean time I want to create a pipeline for the differential expression analysis and make sure that I can get results even if I can't get all the maker steps to work. To accomplish this I will begin the differential expression analysis with the result of the first maker run. And if it works I will later redo the steps with the better output from multiple maker runs. So I began by writing a script that sorted the output of tophat called "sort_tophat_output.sh" which I ran, failed, fixed and ran successfully. 

I also got the output from the second maker run back and it seemed fine with 810 genes and no errors. So I created a backup then repeated the snap hmm training and started a third maker run. And that finished successfully, third run changed nothing obvious, still 810 genes, 110 warnings, 0 errors.

# 25/5-19
Cleaned up my file structure. Created a copy of the run folder and output of the third maker run to continue for use with the differential expression analysis while i can continue further with the maker pipeline in the original directory. This is because I want to get a result and create a pipeline to get my result and if I have time I will redo those steps with a further trained maker results. I also created a copy of the .gff file from my third maker run in the analysis section, and created a converted .gtf version of that file to run htseq on.

With that done I wrote a script to run the differential expression analysis with htseq on the genome assembly and all the transcriptomes mapped to the genome assemblies separately. That script was submitted and ran successfully, eventually.

# 26/5-19
Wrote a R script that performs the differential expression analysis using DESeq2, which was done and ran locally. The results was plotted into a heatmap and pcr.

Also want to run more quality assessments, specifically: quast (quality control of genome assembly), fastqc (quality control of illumina transcriptome samples before and after trimming to compare), eggnog (Look at proteins).

Ran QUAST at http://quast.bioinf.spbau.ru/ and downloaded the report locally.

Created a sbatch script to run fastqc and submitted it successfully and got the output. The output looks mostly as expected, a noticeable quality improvement when trimming the reads. Although the quality of untrimmed was higher than I expected.  


