# RNA-seq work for my dissertation  
This dissertation was conducted in LaTeX as such the directory (tamuthesis) holds all of the files needed to generated a PDF of my completed dissertation.

## Software
In general, it is best to follow the installation guide given with either the README OR INSTALL files within the downloaded software. When possible, I downloaded binaries. Additionally, all local software was added to my PATH in *.bashrc*. For more information see installation guide.

The following software was installed globally:  
* IGV
* R
* Python2, Python3
* Perl

The following software was installed locally:
* SAMtools, BCFtools
* Hisat2
* StringTie
* FastQC
* Trimmomatics
* BEDtools
* GeneSeqer

The following packages were installed (ROOT) in R:
* ballgown
* edgeR
* Rsubread
* ggplot2
* devtools

## Reference genomes and annotations
Reference genomes and annotations were downloaded from [iGenomes](https://support.illumina.com/sequencing/sequencing_software/igenome.html) for hg19 and mm9. Only the current archive was kept. All chromosomes fasta files that were in use were zipped for storage purposes this includes the whole genome fasta.