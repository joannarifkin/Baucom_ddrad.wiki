Welcome to the Baucom genomic sequence analysis wiki!

You can find resources here to perform genomic sequence analyses in the [Baucom Lab at the University of Michigan](https://baucomlab.wordpress.com/). 


## Conceptual questions

You're here because you're working on a DNA sequence analysis project, using either a DNA-based reduced representation approach (RADseq, target capture) or whole-genome sequencing (WGS, poolseq). If you're looking for expression data, go over to the [transcriptome wiki](https://github.com/joannarifkin/Baucom_transcriptome/wiki).  

Note that different library preparations will create different coverage and processing expectations. For example, RADseq libraries include PCR amplification, so variation in coverage is expected. In contrast, WGS should have equal coverage across the entire genome, and regions of high or low coverage may indicate repetitive sequence, misassembly, or hemizygosity. 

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


## Analysis steps

The pages linked below describe parts of sequence analysis and link to sample scripts and further resources. Several linked the transcriptome resource, which is broadly similar. 

[Getting Started](https://github.com/joannarifkin/Baucom_transcriptome/wiki/Getting-Started) - links to learning to navigate a command line interface and to access computing resources at the University of Michigan

[Using Modules](https://github.com/joannarifkin/Baucom_transcriptome/wiki/Using-modules) - a brief description of the system used on Great Lakes for loading programs and tools

[Downloading and obtaining sequence data](https://github.com/joannarifkin/Baucom_transcriptome/wiki/Downloading-and-obtaining-sequence-data) - a brief guide to retrieving publicly available sequence data from the Sequence Read Archive and Comparative Genomics resources

[Quality control](https://github.com/joannarifkin/Baucom_transcriptome/wiki/Quality-control) - assess the quality of your next-generation sequencing reads

[Trimming reads](https://github.com/joannarifkin/Baucom_transcriptome/wiki/Read-trimming) - remove or truncate reads that fail quality cutoffs

[Prepare genome](https://github.com/joannarifkin/Baucom_ddrad/wiki/Genome-resources-for-DNAseq) - retrieve and index a genome for sequence alignment

[Align your reads](https://github.com/joannarifkin/Baucom_ddrad/wiki/Align-reads) - align raw sequence data to the indexed genome