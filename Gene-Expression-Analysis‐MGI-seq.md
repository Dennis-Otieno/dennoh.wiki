Welcome to the Dennoh wiki!# 

**## Downloading data from the CHPC**

rsync -avP dotieno@lengau.chpc.ac.za:/home/dotieno/lustre/Denis_Otieno/project-RNA/Dennis_copy ~/Downloads/

**## quality control**

mkdir -p fastQC_out && fastqc *.fastq.gz -o fastQC_out

**## mutiqc**

### install multiqc
conda install -c bioconda multiqc fastqc -y

mkdir -p multiqc_out && multiqc fastQC_out -o multiqc_out

