_Course: HT25 Bioinformatic for RNA and protein analysis (BIO512)_
<hr>


**The aim of this practical is to introduce you to a general workflow to perform a functional analysis based on the results of an RNAseq experiment.**
***
<p  align="center">
<img src="https://raw.githubusercontent.com/bcfgothenburg/HT17/master/Alignment.PNG" width="80%"></p>

***
## Mapping (STAR, samtools, MultiQC)

* Log in to the server
	
Now that we have a good quality dataset, we need to align the reads to the reference genome. There are several short
read aligners that can handle the non-contiguous transcript structure of RNAseq experiments. Here we will be 
using [STAR](https://github.com/alexdobin/STAR). The basic workflow includes 2 steps: 1) Generating the genome indexes (which is done only once) and 2) Mapping the reads to the genome.

The index of the genome was already created using the following code - **DO NOT RUN!**

```bash
# generating genome indexes with basic options
STAR --runMode genomeGenerate                                                                           \ # to run the genome indices generation job
    --genomeDir /cephyr/NOBACKUP/groups/n2bin_gu/BIO512/practicals/RNASeq_analysis/db                   \ # directory where the genome is stored
    --genomeFastaFiles /cephyr/NOBACKUP/groups/n2bin_gu/BIO512/practicals/RNASeq_analysis/db/chr12.fa   \ # genome reference sequence
    --sjdbGTFfile /cephyr/NOBACKUP/groups/n2bin_gu/BIO512/practicals/RNASeq_analysis/db/genes_chr12.gtf \ # transcript annotation in GTF format
```

* Create a directory named ``mapping`` 
* Create a file named ``mapping.sh``
* Copy this text:

```bash
#!/bin/bash

#SBATCH -A C3SE408-25-2
#SBATCH -J star
#SBATCH -p vera
#SBATCH -N 1 --cpus-per-task=12 
#SBATCH -t 01:00:00
#SBATCH --output=/cephyr/users/[your username]/Vera/logs/star_%j.out  
#SBATCH --error=/cephyr/users/[your username]/Vera/logs/star_%j.err   

# input
file=$1
Genes=/cephyr/NOBACKUP/groups/n2bin_gu/BIO512/practicals/RNASeq_analysis/db/genes_chr12.gtf
dirIndex=/cephyr/NOBACKUP/groups/n2bin_gu/BIO512/practicals/RNASeq_analysis/db/
dirTrim=../trimmed

# modules
module load STAR

# mapping trimmed reads with default parameters for one sample
<write here your command to run STAR>
```

* Use the following flags:

```sh
   --genomeDir $dirIndex                                   \ # dir where the indexes are stored
   --readFilesIn $dirTrim/$file"_12_1.fastq.gz" $dirTrim/$file"_12_2.fastq.gz"   \ # input fastq files
   --readFilesCommand gunzip -c                            \ # to uncompress the fastq files
   --outFileNamePrefix $file/$file                         \ # output directory
   --sjdbGTFfile $Genes                                    \ # transcript annotation in GTF format
   --runThreadN 12                                         \ # number of threads to be used
   --outSAMtype BAM SortedByCoordinate                       # output alignment format
```
* Map all the samples. The mapping will be extremely fast (~2 mins per sample)

<!--
```
STAR --genomeDir $dirIndex                                   \ # dir where the indexes are stored
     --readFilesIn  $dirTrim/$file"_12_1.paired.fastq.gz" $dirTrim/$file"_12_2.paired.fastq.gz"   \ # input fastq files
     --readFilesCommand gunzip -c                            \ # to uncompress the fastq files
     --outFileNamePrefix $file/$file                         \ # output directory
     --sjdbGTFfile $Genes                       \ # transcript annotation in GTF format
     --runThreadN 8                                          \ # number of threads to be used
     --outSAMtype BAM SortedByCoordinate                       # output alignment format
```
-->

Now let's look at the coverage over the gene body, this will tell us if our RNA has been degraded or not. Degradation of the mRNA occurs when the sample has been stored for long time, for example. If our samples have a high level of degradation, the results are not reliable.

* Use ``samtools`` to create the indexes of the alignment files (Don't forget to load the corresponding module)

<details>
  <summary><i>Need some help?</i></summary>

Use ``samtools index BAM``
 
We can use also a loop:
```
   for i in */*bam; do samtools index $i; done
```

</details>


* Create a file named ``geneBody.sh``
* Add this text and modify accordingly

```sh
#!/bin/bash

#SBATCH -A C3SE408-25-2
#SBATCH -J geneBody
#SBATCH -p vera
#SBATCH -N 1 --cpus-per-task=12
#SBATCH -t 01:00:00
#SBATCH --output=/cephyr/users/[your username]/Vera/logs/geneBody_%j.out  
#SBATCH --error=/cephyr/users/[your username]/Vera/logs/geneBody_%j.err  

# input
refGene=/cephyr/NOBACKUP/groups/n2bin_gu/BIO512/practicals/RNASeq_analysis/db/GRCh37_Ensembl_gene_12_1000.bed

# modules
module load RSeQC
module load R

# calculating the coverage over the gene body
geneBody_coverage.py 
    --input BAM-FILE_1, BAM-FILE-2, BAM-FILE-3, ...,   \ # ALL alignment files to analyze 
    --refgene $refGene                                 \ # Reference gene model in bed format
    --out-prefix rnaseq                                \ # output file name
    --format pdf                                         # output format
```
* Run the script

<!--
**Note**: if you have problems getting the graph, run the script created directly using R:
```
Rscript rnaseq.geneBodyCoverage.r
```
-->

As it will take around 30 mins to get the results, let's generate other statistics that will help us to assess the data further. For this, we can use ``samtools``, a suite of programs 
for interacting with high-throughput sequencing data, to generate overall statistics and then use [RSeQC](http://rseqc.sourceforge.net/), a program consisting of multiple python scripts, to evaluate in more detail some aspects of the data. Then we can then gather the info with ``MultiQC``.



</details>

* Create a file named ``stats.sh``. Makek sure to write the results under ``mapping`` so we can gather everythin with ``MulitQC``.
* Add the following text:

```sh
#!/bin/bash

#SBATCH -A C3SE408-25-2
#SBATCH -J stats
#SBATCH -p vera
#SBATCH -N 1 --cpus-per-task=12 # Request 1 node with 12 CPUs
#SBATCH -t 01:00:00
#SBATCH --output=/cephyr/users/[your username]/Vera/logs/stats_%j.out 
#SBATCH --error=/cephyr/users/[your username]/Vera/logs/stats_%j.err  

# input
BAM_FILE=$1
refGene=/cephyr/NOBACKUP/groups/n2bin_gu/BIO512/practicals/RNASeq_analysis/db/GRCh37_Ensembl_gene_12.bed

# modules
module load SAMtools
module load RSeQC
module load MultiQC

# calculating simple statistics
samtools flagstat $BAM_FILE > $BAM_FILE.flagstat
samtools idxstats $BAM_FILE > $BAM_FILE.idxstats

# calculating how mapped reads were distributed over genome feature
read_distribution.py --input-file $BAM_FILE             \ # alignment file
  --refgene $refGene                                    \ # Reference gene model in bed format
  > $BAM_FILE.distribution                                # output file name

# inferring which protocol was used: unstranded, stranded or reverse stranded
infer_experiment.py --input-file $BAM_FILE              \ # alignment file
    --refgene $refGene                                  \ # Reference gene model in bed format
    > $BAM_FILE.infer_experiment                          # output file name
```

* Queue the scripts for each sample


Once you get the results (all of them), run ``multiqc`` using these flags:

```
   --filename multiqc_report_Aligned_data 
   --title Aligned_data
```

* Open ``multiqc_report_Aligned_data.html`` in your web browser

>Q. Is the percentage of mapped reads enough to continue the downstream analysis? 

>Q. Which genome feature has the most reads, does that correlate with the type of sequencing we have? 

>Q. Is it a stranded library? 

<!--* Open ``rnaseq.geneBodyCoverage.curves.png`` in your web browser-->

>Q. Do you think we have a problem with fragmentation? 



***
### Home: [BIO512: Bioinformatics for RNA and protein analysis](https://github.com/BDC-training/HT25/wiki)
***


_Developed by Marcela Dávila, 2021. Updated by Marcela Dávila, 2023,2025._
