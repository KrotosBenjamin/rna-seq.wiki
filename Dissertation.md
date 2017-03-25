# RNA-seq work for my dissertation  
This dissertation was conducted in LaTeX as such the directory (**tamuthesis**) holds all of the files needed to generated a PDF of my completed dissertation.

## Software
In general, it is best to follow the installation guide given with either the README OR INSTALL files within the downloaded software. When possible, I downloaded binaries. Additionally, all local software was added to my PATH in *.bashrc*. For more information see [installation](https://github.com/KrotosBenjamin/rna-seq/wiki/Installation) guide.

The following software was installed globally:  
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
* IGV

The following packages were installed (ROOT) in R:
* ballgown
* edgeR
* Rsubread
* ggplot2
* devtools

## Reference genomes and annotations
Reference genomes and annotations were downloaded from [iGenomes](https://support.illumina.com/sequencing/sequencing_software/igenome.html) for hg19 and mm9. Only the current archive was kept. All chromosomes fasta files that were in use were zipped for storage purposes this includes the whole genome fasta.

### Download and unpack reference genome and annotations:

    RNA_REFS='~/rna-seq/refs'  
    mkdir -p $RNA_REFS/mouse/mm9/  
    mkdir -p $RNA_REFS/human/hg19/  
    wget ftp://igenome:G3nom3s4u@ussd-ftp.illumina.com/Homo_sapiens/UCSC/hg19/Homo_sapiens_UCSC_hg19.tar.gz  
    wget ftp://igenome:G3nom3s4u@ussd-ftp.illumina.com/Mus_musculus/UCSC/mm9/Mus_musculus_UCSC_mm9.tar.gz  
    tar -xzcf Homo_sapiens_UCSC_hg19.tar.gz  
    tar -xzcf Mus_musculus_UCSC_mm9.tar.gz  
    
### Move current directory and rename (*mv -v*):
+ Sequence/Chromosomes to fasta/chromosomes
+ Sequence/WholeGenomeFasta to fasta/WholeGenomeFasta
+ Sequence/AbundantSequence to fasta/AbundantSequence
+ Annotation/archive-latest to annotation

### Index genome fasta files:

    cd $RNA_REFS/mouse/mm9/fasta/chromosomes  
    samtools faidx chr7.fa  
    cd $RNA_REFS/human/hg19/fasta/chromosomes  
    samtools faidx chr15.fa  

## Build Hisat2 indexes
Note: For the whole genome (*genome.fa*), 200 G of RAM is need to index with splice sites and exons.

    mkdir -p $RNA_REFS/mouse/mm9/indexes/splice-exons
    cd $RNA_REFS/mouse/mm9/indexes
    hisat2_extract_splice_sites.py ../annotation/Genes/genes.gtf > ./splice-exons/splicesites.mm9.tsv
    hisat2_extract_exons.py ../annotation/Genes/genes.gtf > ./splice-exons/exons.mm9.tsv
    hisat2-build -p 8 --ss ./splice-exons/splicesites.mm9.tsv --exon ./splice-exons/exons.mm9.tsv ../fasta/chromosomes/chr7.fa chr7

    mkdir -p $RNA_REFS/human/hg19/indexes/splice-exons
    cd $RNA_REFS/human/hg19/indexes
    hisat2_extract_splice_sites.py ../annotation/Genes/genes.gtf > ./splice-exons/splicesites.hg19.tsv
    hisat2_extract_exons.py ../annotation/Genes/genes.gtf > ./splice-exons/exons.hg19.tsv
    hisat2-build -p 8 --ss ./splice-exons/splicesites.hg19.tsv --exon ./splice-exons/exons.hg19.tsv ../fasta/chromosomes/chr15.fa chr15

## Downloading data & Quality Control

    mkdir -p $RNA_HOME/datasets/mouse/ERR315/raw/fastqc-report
    cd $RNA_HOME/datasets/mouse/ERR315/raw
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR315/ERR3154{32,55,77}/ERR3154{32,55,77}_1.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR315/ERR3154{32,55,77}/ERR3154{32,55,77}_2.fastq.gz
    fastqc -t 8 *fastq.gz -o ./fastqc-report

### FastQC
View FastQC html files with a browser: 

    firefox ./fastqc-report/*.html

### Trimmomatics
I always use a bash script for using Trimmomatics so that I can easily run through the samples.

    #!/bin/bash
    mkdir -p $RNA_HOME/datasets/mouse/ERR315/trimmed/se
    cd $RNA_HOME/datasets/mouse/ERR315/trimmed
    trim='~/rna-seq/tools/Trimmomatics-0.36'
    adapter='~/rna-seq/tools/Trimmomatics-0.36/adapter/TruSeq3-PE-2.fa'
    reads='~/rna-seq/datasets/mouse/ERR315/raw'
    for i in {32,55,77};do
        date
        java -jar $trim/trimmomatics-0.36.jar PE -threads 8 \
             $reads/ERR3154${i}_1.fastq.gz $reads/ERR3154${i}_2.fastq.gz \
             ERR3154${i}_pe1_trimmo.fastq.gz ERR3154${i}_se1_trimmo.fastq.gz \
             ERR3154${i}_pe2_trimmo.fastq.gz ERR3154${i}_se2_trimmo.fastq.gz \
             ILLUMINACLIP:$adapter:2:30:10 LEADING:3 TRAILING:3 MINLEN:25
    done

    mv -v *_se* ./se

For single-end reads use the following (use *TruSeq3-SE.fa*):

    java -jar $trim/trimmomatics-0.36.jar SE -threads 8 \
         $reads/ERR3154${i}.fastq.gz ERR3154${i}_trimmo.fastq.gz \
         ILLUMINACLIP:$adapter:2:30:10 LEADING:3 TRAILING:3 MINLEN:25

## Alignment with Hisat2
After comparing Tophat2 and Hisat2, I found that Hisat2 was significantly faster with similar accuracy. As such, I used Hisat2 for all alignments. Additionally, it has downstream options for both StringTie and Cufflinks.

For paired-end unstranded reads with downstream StringTie:

    #!/bin/bash
    genome_index_prefix='/path/to/indexes/chr15'
    output='/path/to/output/directory'
    reads='/path/to/trimmed/reads'

    mkdir -p $RNA_ALIGN/hg19/unstranded
    cd $RNA_ALIGN/hg19/unstranded

    for i in {32,55,77};do
        hisat2 -p 8 -t --dta -x $genome_index_prefix \
               -1 $reads/ERR3154${i}_pe1_trimmo.fastq.gz -2 $reads/ERR3154${i}_pe2_trimmo.fastq.gz \
               -q | samtools view -@ 8 -Shb - | samtools sort -@ 8 -o $output/ERR3154${i}.chr15.sorted.bam
    done

For paired-end stranded reads with downstream StringTie:

    #!/bin/bash
    genome_index_prefix='/path/to/indexes/chr15'
    output='/path/to/output/directory'
    reads='/path/to/trimmed/reads'

    mkdir -p $RNA_ALIGN/hg19/stranded
    cd $RNA_ALIGN/hg19/stranded

    for i in {#..#};do
        hisat2 -p 8 -t --dta --rna-strandness RF --rf -x $genome_index_prefix \
               -1 $reads/filename${i}_pe1_trimmo.fastq.gz -2 $reads/filename${i}_pe2_trimmo.fastq.gz \
               -q | samtools view -@ 8 -Shb - | samtools sort -@ 8 -o $output/filename${i}.chr15.sorted.bam
    done

For single-end unstranded reads with downstream StringTie:

    for i in {#..#};do
        hisat2 -p 8 -t --dta -x $genome_index_prefix -U $reads/filename${i}_trimmo.fastq.gz \ 
               -q | samtools view -@ 8 -Shb - | samtools sort -@ 8 -o $output/filename${i}.chr15.sorted.bam
    done

For single-end stranded reads with downstream StringTie:

    for i in {#..#};do
        hisat2 -p 8 -t --dta --rna-strandness RF -x $genome_index_prefix -U $reads/filename${i}_trimmo.fastq.gz \ 
               -q | samtools view -@ 8 -Shb - | samtools sort -@ 8 -o $output/filename${i}.chr15.sorted.bam
    done

Samples were merged for **IGV** viewing:

    samtools merge -@ 8 merged_cortex.sorted.bam ERR315432.chr15.sorted.bam \
             ERR315455.chr15.sorted.bam ERR315477.chr15.sorted.bam
    samtools index merged_cortex.sorted.bam

For Cufflinks downstream analysis, replace *--dta* with *--dta-cufflinks*.

## Assembly with StringTie