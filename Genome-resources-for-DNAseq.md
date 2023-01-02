Genomes must be prepared for alignment. 

## Finding a genome

If you don't already have the reference genome for your study organism, you may need to [download it](). Model systems tend to have species-specific resources (e.g. [TAIR](https://www.arabidopsis.org/), [Wormbase](https://wormbase.org//), [MimuBase](http://mimubase.org/)). Many non-model genomes can be found at [CoGe](https://genomevolution.org/coge/).

Here is a guide to [Downloading and obtaining sequence](https://github.com/joannarifkin/Baucom_transcriptome/blob/main/Downloading_and_obtaining_sequence.txt)

## Genome annotation

An annotation file (e.g. a gtf or gff) identifies genomic features (e.g. genes or TEs). Many DNA applications do not require annotations. However, if they're available, they can be useful for focusing analyses on particular regions of a genome. They are not necessary for calling SNPs.

## Selecting an aligner and indexing a genome

Alignment software is designed to search efficiently for the best mapping position for each read. It does this by creating an index of kmers in the genome. 

Unlike RNA aligners, DNA aligners are not generally "splice-aware." Make sure to use the right kind of aligner for your sequence. 

For short reads, [BWA-mem](https://github.com/lh3/bwa) is long-established and well-supported 

For long reads: [Minimap2](https://github.com/lh3/minimap2)

### Instructions and sample scripts

(Instructions for indexing genomes with BWA)[]

[Sample BWA index script](https://github.com/joannarifkin/Baucom_ddrad/blob/main/BWA_index.sh)
