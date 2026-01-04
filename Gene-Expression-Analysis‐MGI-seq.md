Welcome to the Dennoh wiki!# 

**## Downloading data from the CHPC**

rsync -avP dotieno@lengau.chpc.ac.za:/home/dotieno/lustre/Denis_Otieno/project-RNA/Dennis_copy ~/Downloads/

**## quality control**

mkdir -p fastQC_out && fastqc *.fastq.gz -o fastQC_out

**## mutiqc**

### install multiqc
python3 -m venv ~/multiqc39_venv 
source ~/multiqc39_venv/bin/activate                    

pip install --upgrade pip                 
pip install multiqc                                     

mkdir -p multiqc_out && multiqc fastQC_out -o multiqc_out

## trimmomatic 
###installation
/Users/dennisotieno/miniconda3/envs/trimmomatic/share/trimmomatic-0.40-0/trimmomatic.jar

java -jar /Users/dennisotieno/miniconda3/envs/trimmomatic/share/trimmomatic-0.40-0/trimmomatic.jar

**Create a shortcut so you don’t type that monster path every time:**
alias trimmomatic="java -jar /Users/dennisotieno/miniconda3/envs/trimmomatic/share/trimmomatic-0.40-0/trimmomatic.jar"

#####command used 
TrimmomaticPE: Started with arguments:
 -phred33 Sample1_1.fastq.gz Sample1_2.fastq.gz Sample1_1_P.fastq.gz Sample1_1_U.fastq.gz Sample1_2_P.fastq.gz Sample1_2_U.fastq.gz SLIDINGWINDOW:3:20 MINLEN:20

## Quality control

FastQC_trimmed_out && fastqc *_1_P.fastq.gz *_2_P.fastq.gz -o FastQC_trimmed_out


mkdir -p multiqc_trimmed_out && multiqc fastQC_trimmed_out -o multiqc_trimmed_out

### Building star genome index.

STAR --runThreadN 8 \
--runMode genomeGenerate \
--genomeDir genome_index \
--genomeFastaFiles Homo_sapiens.GRCh38.dna.primary_assembly.fa \
--sjdbGTFfile Homo_sapiens.GRCh38.109.gtf \
--sjdbOverhang 149



