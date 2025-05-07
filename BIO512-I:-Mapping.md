_Course: HT25 Bioinformatic for RNA and protein analysis (BIO512)_
<hr>


**The aim of this practical is to introduce you to a general workflow to perform a functional analysis based on the results of an RNAseq experiment.**
***
<p  align="center">
<img src="https://raw.githubusercontent.com/bcfgothenburg/HT17/master/Alignment.PNG" width="80%"></p>

***
## Mapping (STAR, samtools, MultiQC)
	
Now that we have a good quality dataset, we need to align the reads to the reference genome. There are several short
read aligners that can handle the non-contiguous transcript structure of RNAseq experiments. Here we will be 
using [STAR](https://github.com/alexdobin/STAR). The basic workflow includes 2 steps: 1) Generating the genome indexes (which is done only once) and 2) Mapping the reads to the genome.

The index of the genome was already created using the following code. DO NOT run as we have limited time.

```sh
# generating genome indexes with basic options
STAR --runMode genomeGenerate                              \ # to run the genome indices generation job
    --genomeDir /db/STARIndex/2.7.4a                       \ # directory where the genome is stored
    --genomeFastaFiles /db/Homo_sapiens/Ensembl/GRCh37     \ # genome reference sequence
    --sjdbGTFfile /db/Homo_sapiens/Ensembl/GRCh37/genes.gtf \ # transcript annotation in GTF format
    --runThreadN 10                                        \ # number of threads to be used
```
Create a directory named ``mapping``.

Within this directory, create a file named ``alignment.sh``. Add the following:

```
#!/bin/bash -l

#$ -N mapping_<your_name>
#$ -j y
#$ -cwd
#$ -pe mpi 8 
#$ -q all.q

# input
file=$1
dirGenes=/home/db/Homo_sapiens/Ensembl/GRCh37/Annotation/Genes
dirIndex=/home/db/Homo_sapiens/Ensembl/GRCh37/Sequence/STARIndex/2.7.4a/
dirTrim=/home/xdavma/transcriptomics/trim_galore/

# modules
module load star/2.7.10

# mapping trimmed reads with default parameters for one sample
STAR --genomeDir $dirIndex                                   \ # dir where the indexes are stored
     --readFilesIn  $dirTrim/$file"_1_val_1.fq.gz" $dirTrim/$file"_2_val_2.fq.gz"   \ # input fastq files
     --readFilesCommand gunzip -c                            \ # to uncompress the fastq files
     --outFileNamePrefix $file/$file                         \ # output directory
     --sjdbGTFfile $dirGenes/genes.gtf                       \ # transcript annotation in GTF format
     --runThreadN 8                                          \ # number of threads to be used
     --outSAMtype BAM SortedByCoordinate                       # output alignment format
```

Use ``samtools`` to create the indexes of the alignment files.

Generating statistics of the alignments will help us to assess the data. We can use ``samtools``, a suite of programs 
for interacting with high-throughput sequencing data, to generate overall statistics and then use [RSeQC](http://rseqc.sourceforge.net/), a program consisting of multiple python scripts, to evaluate in more detail some aspects of the data. Then we can then gather the info with ``MultiQC``:

Create a file named ``stats.sh``, add the following and run it:



```sh
#!/bin/bash -l

#$ -N stats_<your_name>
#$ -j y
#$ -cwd
#$ -pe mpi 1 
#$ -q all.q

# input
file=$1
refGene=/home/db/Homo_sapiens/Ensembl/GRCh37/Annotation/GRCh37_Ensembl_gene.bed

# modules
module load samtools/1.17
module load rseqc/5.0.1
multiqc/1.14

# calculating simple statistics
samtools flagstat BAM_FILE > BAM_FILE.flagstat
samtools idxstats BAM_FILE > BAM-FILE.idxstats

# calculating how mapped reads were distributed over genome feature
read_distribution.py --input-file BAM-FILE             \ # alignment file
  --refgene $refGene                                   \ # Reference gene model in bed format
  > BAM-FILE.distribution                                # output file name

# inferring which protocol was used: unstranded, stranded or reverse stranded
infer_experiment.py --input-file BAM-FILE              \ # alignment file
    --refgene $refGene                                 \ # Reference gene model in bed format
    > BAM-FILE.infer_experiment                          # output file name
```

Having all the ``BAM`` files we can calculate the coverage over the gene body as well as creating a multiqc report.

Create a file named ``geneBody.sh``, add the following and run it:

```
#!/bin/bash -l

#$ -N geneBody_<your_name>
#$ -j y
#$ -cwd
#$ -pe mpi 1 
#$ -q all.q

# input
file=$1
refGene=/home/db/Homo_sapiens/Ensembl/GRCh37/Annotation/GRCh37_Ensembl_gene.bed

# modules
module load rseqc/5.0.1

# calculating the coverage over the gene body
geneBody_coverage.py 
    --input BAM-FILE_1, BAM-FILE-2, BAM-FILE-3, ...,   \ # all alignment files to analyze 
    --refgene $refGene                                 \ # Reference gene model in bed format
    --out-prefix rnaseq                                \ # output file name
    --format png                                         # output format
```

Run ``multiqc`` to gather all statistics:

```
# running multiqc to gather all html reports
multiqc --filename multiqc_report_Aligned_data --title Aligned_data .
```

Open ``multiqc_report_Aligned_data.html``  in your web browser.

>Q. Is the percentage of mapped reads enough to continue the downstream analysis? 

>Q. Which genome feature has the most reads, does that correlate with the type of sequencing we have? 

>Q. Is it a stranded library? 

>Q. Based on the ``XY counts``, are the samples from females or males?

Open ``rnaseq.geneBodyCoverage.curves.png`` in your web browser.


>Q. Do you think we have a problem with fragmentation? 



***
### Home: [Next Generation Sequencing Analysis with clinical applications](https://github.com/BDC-training/HT25/wiki)
***


_Developed by Marcela Dávila, 2021. Updated by Marcela Dávila, 2023._
