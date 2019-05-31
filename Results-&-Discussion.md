# 1 Introduction
This section documents the results from the analyses performed in the pipeline, as well as a discussion of said results. The notable results that will be shown and discussed here are: 
* Quality control of the genome assembly with "QUAST"
* Quality control of the transcriptome trimming with "fastqc"
* Plots acquired from the differential expression analysis. This will be shown in combination with the functional annotation done with "eggNOG-mapper"
* The resulting biological conclusion

# 2 Quality control
## 2.1 Genome assembly using "QUAST"
The quality control of the genome assembly had a quite interesting and potentially worrying results. The assembly had 744 contigs, where it should only have 1, so the genome is fragmented. This could be problematic since it shows that something has gone wrong and the quality of the assembly is not perfect. And almost every step in the pipeline relies on the genome assembly as input, meaning that if the quality of the genome assembly is bad it will ensure bad results for most of the pipeline.

However the quality of the assembly may not be that bad despite of the fragmentation. Out of the 744 contigs, 717 of them were >= 5000 bp, 575 of them were >=10000 bp and 160 of them were >= 25000 bp. The full results can be seen in figure 1 and figure 2. In figure 2 we can also see that most of the cumulative length of the genome is made up from long fragments, which is a good sign.

With all this said the genome assembly may be an interesting point of further study in the future. The assembly seems to be of decent quality and it is doubtfull that it discredited the other results, but it would be interesting to see what effect it would have on the other results if the genome assembly had only 1 contig. 

INSERT FIGURE 1 AND 2

## 2.2 Transcriptome trimming using "fastqc"
The trimming of the transcriptome seems to have worked very well. In figure 3 the untrimmed transcriptome is shown. It has a decent quality already but becomes troubling towards the end of the read. In figure 4, the same transcriptome read after trimming, this issue is almost entirely resolved. From what is shown here there should be no reason to worry about the quality of the transcriptome in the rest of the pipeline. 

It is however worth noting that trimming was only done on one of the transcriptome reads. The others was trimmed to begin with and as such the quality of them were not controled but rather assumed to be good.

INSERT FIGURE 3 AND 4

## 2.3 Differential expression analysis & functional annotation
 
