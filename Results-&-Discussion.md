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

![Figure 1. Full data output from QUAST](https://github.com/HampusSoderberg/genome_analysis/blob/master/quast_output.png)

Figure 1. Full data output from QUAST



![Figure 2](https://github.com/HampusSoderberg/genome_analysis/blob/master/QUAST.png)
Figure 2. Plot of the cumulative length of the contigs, sorted from long to short.

## 2.2 Transcriptome trimming using "fastqc"
The trimming of the transcriptome seems to have worked very well. In figure 3 the untrimmed transcriptome is shown. It has a decent quality already but becomes troubling towards the end of the read. In figure 4, the same transcriptome read after trimming, this issue is almost entirely resolved. From what is shown here there should be no reason to worry about the quality of the transcriptome in the rest of the pipeline. 

It is however worth noting that trimming was only done on one of the transcriptome reads. The others was trimmed to begin with and as such the quality of them were not controled but rather assumed to be good.

![Figure 3](https://github.com/HampusSoderberg/genome_analysis/blob/master/untrimmed.png)

Figure 3. Quality control of the untrimmed transcriptome read.


![Figure 4](https://github.com/HampusSoderberg/genome_analysis/blob/master/trimmed.png)
Figure 4. Quality control of the trimmed transcriptome read.

## 2.3 Differential expression analysis & functional annotation
The differential expression analysis produced two plots, a heatmap seen in figure 5 and a pca seen in figure 6. The heatmap shows the top 35 differentially expressed genes and how relatively expressed they are. The depth of the color shows how over or underexpressed the gene is, where red is over and blue is under, which means that white is average. The functional annotation with "eggNOG-mapper" shows the function of the protein expressed by the genes. In this way the function of differently expressed genes could be known in different parts of the fruit, further increasing the understanding of the fruit.

One hope of this analysis was to find some gene that could explain the distinct smell and taste of the fruit, but no such gene was found. In general most proteins had unknown functions where further research gave close to no information, but some interesting results was found.

* In the aril there was overexpression of genes coding for proteins related to stress, two heat induced (Hsp20/alpha crystallin family) and one universal, as well as some transcription factors.

* In the leaf there was overexpression of "alcohol dehydrogenase" which is related to energy production and conversion. Which seems reasonable in the leaf where photosynthesis occurs. 

* In both the stem and roots there was overexpression of proteins related to the cellwall, which also seems very reasonable.


![Figure 5](https://github.com/HampusSoderberg/genome_analysis/blob/master/Rplot.png)

Figure 5. Heatmap over the top 35 differentially expressed genes.

![Figure 6](https://github.com/HampusSoderberg/genome_analysis/blob/master/Rplot01.png)
Figure 6. pca from the differential expression analysis. The dot on furthest to the top is the leaf, the one to the right is the aril, the furthest to the bottom is the stem and the one right above that is the roots.