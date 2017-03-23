# Installation Guide
This is an installation guide for the software used in my dissertation.

## Global
## Local
### SAMtools & BCFtools
    cd ~/rna-seq/tools/
    git clone git://github.com/samtools/samtools.git
    git clone git://github.com/samtools/bcftools.git
    cd samtools
    ./configure
    make -j4
    cd ../bcftools
    make -j4
### HISAT2 & StringTie
    cd ~/rna-seq/tools/
    wget ftp://ftp.ccb.jhu.edu/pub/infphilo/hisat2/downloads/hisat2-2.0.5-Linux_x86_64.zip
    unzip hisat2-2.0.5-Linux_x86_64.zip
    git clone https://github.com/gpertea/stringtie.git
    cd stringtie
    make release
### FastQC
    cd ~/rna-seq/tools/
    wget 
    unzip factqc_v0.11.5.zip
    chmod 755 ./FastQC/fastqc
### Trimmomatics
    cd ~/rna-seq/tools/
    wget http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/Trimmomatic-0.36.zip
    unzip Trimmomatics-0.36.zip
### Gffread
    cd ~/rna-seq/tools/
    git clone https://github.com/gpertea/gffread.git
    cd gffread
    make -j4
### IGV
    cd ~/rna-seq/tools/
    wget http://data.broadinstitute.org/igv/projects/downloads/IGV_2.3.92.zip
    unzip IGV_2.3.92.zip
    chmod 755 ./IGV_2.3.91/igv.sh
