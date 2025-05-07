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

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
most of them >90%
```
![](/home/xdavma/Documentation/rnaseq_ans_3.png)
</details><br>-->

## Alignment visualization (IGV)

Remember that a tiled data file (``.tdf``) is a binary file that contains data that has been pre-processed for faster display in IGV.
We generated the ``tdf`` files for all the samples with this command:

```sh
# generating tdf files
igvtools count                                                           \ # tool used
     BAM file                                  \ # input filename
     TDF file                                   \ # output filename
     Genome file/home/db/Homo_sapiens/Ensembl/GRCh37/Sequence/WholeGenomeFasta/genome.fa \ # path to the genome file
```

* Select one **Ctrl** and one **Leishmaniasis** sample and load their corresponding ``BAM`` and ``tdf`` files in ``IGV``
* Right click in the **Coverage track** and select ``Set Data Range``, then set the ``Max`` to 500. Do this for both alignments
* Right click in the **Ctrl** alignment and select ``Color alignments by``, then ``read strand`` 
* Right click in the **Ctrl** alignment and select ``Color alignments by``, then ``first of pair strand`` 
* 
>Q. What is the difference between the different color schemes?

>Q. What are the benefits of using a “splice-junction-aware” aligner such as HISAT2? 

>Q. Investigate these genes and try to determine if they are up- or downregulated: _CD163_, _KLRD1_, _KLRC1_, _BCL2L14_ and _OLR1_
>Q. Could the aforementioned genes be related to an infection state?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
You can see how the reads split over the introns. 

There are 6 isoforms of the BRCA1 gene. If the first isoform (see fig) is expressed, it is lowly expressed. 
Just by visual inspection, it is difficult to say which of the other isoforms are expressed 
since all of them overlap.
```


![](/home/xdavma/Documentation/rnaseq_ans_4.png)


</details><br>-->
* Right-click in the ``Alignment`` window
* Color the alignment by ``First of pair strand``

>Q. Is this dataset “stranded” or “unstranded”? 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Reverse stranded
```

![](/home/xdavma/Documentation/rnaseq_ans_5.png)
</details><br>-->


* Right-click in the ``tdf track``
* Select ``Set Data Range``
* Set ``Max`` to 10000

>Q. Are there any genes with exceptional expression level? What kind of genes are they?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
A handful. They are not annotated and they might be ncRNAs
```
![](/home/xdavma/Documentation/rnaseq_ans_6.png)

</details><br>

* Zoom in one of these genes
* In the tool bar
   * Click the ``Define a Region of Interest`` icon 
* In the data panel
   * Click at the start of the gene and then at the end of the gene<br>
     You will see a red line
   * ``Right-click`` on the red line 
   * Select ``Copy sequence`` (now you have the sequence in the clipboard) 
* Try to annotate the sequence by using for instance [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastSearch)

>Q7. Could you annotate the sequence? what is it?

<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](/home/xdavma/Documentation/rnaseq_ans_8.png)

</details><br>-->
***
### Home: [Next Generation Sequencing Analysis with clinical applications](https://github.com/BDC-training/HT25/wiki)
***


_Developed by Marcela Dávila, 2021. Updated by Marcela Dávila, 2023._
