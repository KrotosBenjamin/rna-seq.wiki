# Installation Guide
This is an installation guide for the software used in my dissertation.

## Global
### R, Perl, Python
If not already downloaded on your computer, then use you package manager installer (e.g. RedHat/Centos *yum*).  
    
    sudo yum install R.x86_64 -y
    sudo yum install python2-pip.noarch python34u-pip.noarch -y
    sudo yum install perl.noarch

I download *pip* instead of *python.noarch* directly as this will give me *python* along with all other dependencies for *pip*. Perl is similarly installed.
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
### BEDtools
    cd ~/rna-seq/tools/
    git clone https://github.com/arq5x/bedtools2.git
    cd bedtools2
    make -j4
### GENESEQER
    cd ~/rna-seq/tools/
    wget http://www.brendelgroup.org/bioinformatics2go/Download/GeneSeqer-2-26-2014.tar.gz
    tar -xzvf GeneSeqer-2-26-2014.tar.gz
    cd GENESEQER
    make -j4
### IGV
    cd ~/rna-seq/tools/
    wget http://data.broadinstitute.org/igv/projects/downloads/IGV_2.3.92.zip
    unzip IGV_2.3.92.zip
    chmod 755 ./IGV_2.3.91/igv.sh
## Installing packages in R
Launch *R* with ROOT access.

    install.packages(c("devtools","dplyr","gplots","ggplot2"))
    source("http://bioconductor.org/bioLite.R")
    biocLite(c("ballgown","edgeR","Rsubread","genefilter"))
    quit(save="no")
## Adding local software to PATH
I use the text editor *Emacs*; however, that is simply because of preference. Any text editor will do.

    emacs -nw ~/.bashrc
    #Find the Load_PATHS and add the following
    export RNA_HOME=$HOME/rna-seq
    export PATH=$RNA_HOME/tools/samtools:$RNA_HOME/tools/bcftools:$RNA_HOME/tools/gffread:$RNA_HOME/tools/FastQC:$RNA_HOME/tools/hisat2-2.0.5:$RNA_HOME/tools/stringtie:$RNA_HOME/tools/IGV_2.3.92:$RNA_HOME/tools/GENESEQER/bin:$RNA_HOME/tools/Trimmomatics-0.36:$PATH

    