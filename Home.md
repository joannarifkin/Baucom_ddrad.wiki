Welcome to the Baucom genomic sequence analysis wiki!

You can find resources here to perform genomic sequence analyses in the [Baucom Lab at the University of Michigan](https://baucomlab.wordpress.com/). 


## Conceptual questions

You're here because you're working on a DNA sequence analysis project, using either a DNA-based reduced representation approach (RADseq, target capture) or whole-genome sequencing (WGS, poolseq). If you're looking for expression data, go over to the [transcriptome wiki](https://github.com/joannarifkin/Baucom_transcriptome/wiki).  

First, identify your goals. 

Do you want to ...

* call SNPs?
* identify population structure?
* perform tests of selection?

## A graphical overview of next-generation sequence analysis

![image](https://user-images.githubusercontent.com/22986506/202009097-07768e34-8b92-47f0-896d-e3566df97506.png)

Typically, in reference-based bioinformatics pipelines, raw sequence data files (.fasta, .fastq, .ubam) are aligned to a reference genome. 

The resulting alignment files (.sam, .bam) are then used to identify read counts or variants (.vcf). 

Genome information such as an index (for efficient searching) or an annotation (.gtf, .gff; identifies regions containing genes or TEs) may be included in some of the analysis steps. 