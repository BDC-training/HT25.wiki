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

The index of the genome was already created using the following code - DO NOT RUN!

```sh
# generating genome indexes with basic options
STAR --runMode genomeGenerate                              \ # to run the genome indices generation job
    --genomeDir /home/db/Homo_sapiens/Ensembl/GRCh37/Sequence/STARIndex/2.7.10/                  \ # directory where the genome is stored
    --genomeFastaFiles /home/db/Homo_sapiens/Ensembl/GRCh37/Sequence/WholeGenomeFasta/chr12.fa   \ # genome reference sequence
    --sjdbGTFfile /home/db/Homo_sapiens/Ensembl/GRCh37/Sequence/WholeGenomeFasta/genes_chr12.gtf \ # transcript annotation in GTF format
```

* Create a directory named ``mapping``
* Create a file named ``mapping.sh``
* Copy this text:

```
#!/bin/bash -l

#$ -N aln_<your_name>
#$ -j y
#$ -cwd
#$ -pe mpi 8 
#$ -q all.q

# input
file=$1
dirGenes=/home/db/Homo_sapiens/Ensembl/GRCh37/Sequence/WholeGenomeFasta/genes_chr12.gtf
dirIndex=/home/db/Homo_sapiens/Ensembl/GRCh37/Sequence/STARIndex/2.7.10/
dirTrim=trim_galore/

# modules
module load star/2.7.10

# mapping trimmed reads with default parameters for one sample
<write here your command to run STAR>
```

* Use the following flags:

```
   --genomeDir $dirIndex                                   \ # dir where the indexes are stored
   --readFilesIn  $dirTrim/$file"_1_val_1.fq.gz" $dirTrim/$file"_2_val_2.fq.gz"   \ # input fastq files
   --readFilesCommand gunzip -c                            \ # to uncompress the fastq files
   --outFileNamePrefix $file/$file                         \ # output directory
   --sjdbGTFfile $dirGenes/genes.gtf                       \ # transcript annotation in GTF format
   --runThreadN 8                                          \ # number of threads to be used
   --outSAMtype BAM SortedByCoordinate                       # output alignment format
```
* Map all the samples. The mapping will be extremely fast (~2 mins per sample)

<!--
```
STAR --genomeDir $dirIndex                                   \ # dir where the indexes are stored
     --readFilesIn  $dirTrim/$file"_1_val_1.fq.gz" $dirTrim/$file"_2_val_2.fq.gz"   \ # input fastq files
     --readFilesCommand gunzip -c                            \ # to uncompress the fastq files
     --outFileNamePrefix $file/$file                         \ # output directory
     --sjdbGTFfile $dirGenes/genes.gtf                       \ # transcript annotation in GTF format
     --runThreadN 8                                          \ # number of threads to be used
     --outSAMtype BAM SortedByCoordinate                       # output alignment format
```
-->

Now let's look at the coverage over the gene body, this will tell us if our RNA has been degraded or not. Degradation of the mRNA occurs when the sample has been stored for long time, for example. If our samples have a high level of degradation, the results are not reliable.

* Create a file named ``geneBody.sh``
* Add this text and modify accordingly

```
#!/bin/bash -l

#$ -N geneBody_<your_name>
#$ -j y
#$ -cwd
#$ -pe mpi 1 
#$ -q all.q

# input
file=$1
refGene=/home/db/Homo_sapiens/Ensembl/GRCh37/Annotation/GRCh37_Ensembl_gene_12_1000.bed

# modules
module load rseqc/5.0.1
module load R/4.3.1

# calculating the coverage over the gene body
geneBody_coverage.py 
    --input BAM-FILE_1, BAM-FILE-2, BAM-FILE-3, ...,   \ # all alignment files to analyze 
    --refgene $refGene                                 \ # Reference gene model in bed format
    --out-prefix rnaseq                                \ # output file name
    --format png                                         # output format
```
* Run the script

As it will take around 30 mins to get the results, let's generate other statistics that will help us to assess the data further. For this, we can use ``samtools``, a suite of programs 
for interacting with high-throughput sequencing data, to generate overall statistics and then use [RSeQC](http://rseqc.sourceforge.net/), a program consisting of multiple python scripts, to evaluate in more detail some aspects of the data. Then we can then gather the info with ``MultiQC``:

* Use ``samtools`` to create the indexes of the alignment files

<details>
  <summary><i>Need some help?</i></summary>

Use ``samtools index BAM``
 
We can use also a loop:
```
   for i in */*bam; do samtools index $i; done
```

</details>

* Create a file named ``stats.sh``
* Add the following text:

```sh
#!/bin/bash -l

#$ -N stats_<your_name>
#$ -j y
#$ -cwd
#$ -pe mpi 1 
#$ -q all.q

# input
file=$1
refGene=/home/db/Homo_sapiens/Ensembl/GRCh37/Annotation/GRCh37_Ensembl_gene_12.bed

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

* Queue the scripts for each sample


Once you get the results, run ``multiqc`` using these flags:

```
   --filename multiqc_report_Aligned_data 
   --title Aligned_data
```

* Open ``multiqc_report_Aligned_data.html``  in your web browser

>Q. Is the percentage of mapped reads enough to continue the downstream analysis? 

>Q. Which genome feature has the most reads, does that correlate with the type of sequencing we have? 

>Q. Is it a stranded library? 

* Open ``rnaseq.geneBodyCoverage.curves.png`` in your web browser

>Q. Do you think we have a problem with fragmentation? 



***
### Home: [Next Generation Sequencing Analysis with clinical applications](https://github.com/BDC-training/HT25/wiki)
***


_Developed by Marcela Dávila, 2021. Updated by Marcela Dávila, 2023._
