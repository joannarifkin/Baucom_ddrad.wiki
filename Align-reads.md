Aligning, or mapping, identifies the "best fit" location for each sequencing read using an indexed genome. 

Note that the sensitivity, computational resources, expected read type, and more can all be adjusted; review the [manual](https://bio-bwa.sourceforge.net/bwa.shtml). However, the default settings will work fine for many applications.

[This is a sample script](https://github.com/joannarifkin/Baucom_ddrad/blob/main/bwa_mem_array.sh) to align many paired-end read files at once. It outputs a coordinate-sorted .bam file.