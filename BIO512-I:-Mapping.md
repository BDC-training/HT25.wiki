_Course: HT25 Bioinformatic for RNA and protein analysis (BIO512)_
<hr>


**The aim of this practical is to introduce you to a general workflow to perform a functional analysis based on the results of an RNAseq experiment.**
***
<p  align="center">
<img src="https://github.com/bcfgothenburg/Images/blob/master/pathway_analysis.png" width="80%"></p>

***
## Mapping (STAR, samtools, MultiQC)
	
Now that we have a good quality dataset, we need to align the reads to the reference genome. There are several short
read aligners that can handle the non-contiguous transcript structure of RNAseq experiments. Here we will be 
using [STAR](https://github.com/alexdobin/STAR). The basic workflow includes 2 steps: 1) Generating the genome indexes (which is done only once) and 2) Mapping the reads to the genome.


```sh
# generating genome indexes with basic options
STAR --runMode genomeGenerate                              \ # to run the genome indices generation job
    --genomeDir /db/STARIndex/2.7.4a                       \ # directory where the genome is stored
    --genomeFastaFiles /db/Homo_sapiens/Ensembl/GRCh37     \ # genome reference sequence
    --sjdbGTFfile db/Homo_sapiens/Ensembl/GRCh37/genes.gtf \ # transcript annotation in GTF format
    --runThreadN 10                                        \ # number of threads to be used

# mapping trimmed reads with default parameters for one sample
STAR --genomeDir /db/STARIndex/2.7.4a                       \ # directory where the indexes are stored
    --readFilesIn  Ctrl1_1_val_1.fq Ctrl1_2_val_2.fq        \ # input fastq files
    --readFilesCommand gunzip -c                            \ # to uncompress the fastq files
    --outFileNamePrefix Ctrl1/Ctrl1                         \ # output directory
    --sjdbGTFfile /db/Homo_sapiens/Ensembl/GRCh37/genes.gtf \ # transcript annotation in GTF format
    --runThreadN 10                                         \ # number of threads to be used
    --outSAMtype BAM SortedByCoordinate                       # output alignment format
```

Creating statistics of the alignments will help us to assess the data. We can use ``samtools``, a suite of programs 
for interacting with high-throughput sequencing data, to generate overall statistics and then use [RSeQC](http://rseqc.sourceforge.net/), a program consisting of multiple python scripts, to evaluate in more detail some aspects of the data. Then we can then gather the info with ``MultiQC``:

```sh
# calculating simple statistics
samtools flagstat Ctrl1Aligned.sortedByCoord.out.bam > Ctrl1Aligned.sortedByCoord.out.bam.flagstat
samtools idxstats Ctrl1Aligned.sortedByCoord.out.bam > Ctrl1Aligned.sortedByCoord.out.bam.idxstats

# calculating how mapped reads were distributed over genome feature
read_distribution.py --input-file Ctrl1Aligned.sortedByCoord.out.bam \ # alignment file
    --refgene /db/Homo_sapiens/Ensembl/GRCh37/gene.bed               \ # Reference gene model in bed format
    > Ctrl1Aligned.sortedByCoord.out.bam.distribution                  # output file name

# inferring which protocol was used: unstranded, stranded or reverse stranded
infer_experiment.py --input-file Ctrl1Aligned.sortedByCoord.out.bam \ # alignment file
    --refgene /db/Homo_sapiens/Ensembl/GRCh37/gene.bed              \ # Reference gene model in bed format
    > $i.infer_experiment                                             # output file name

# calculating the coverage over the gene body
geneBody_coverage.py 
    --input Ctrl1Aligned.sortedByCoord.out.bam, Ctrl2Aligned.sortedByCoord.out.bam, ..., \ # all alignment files to analyze 
    --refgene /db/Homo_sapiens/Ensembl/GRCh37/gene.bed                                   \ # Reference gene model in bed format
    --out-prefix rnaseq                                                                  \ # output file name
    --format png                                                                           # output format

# running multiqc to gather all html reports
multiqc --filename multiqc_report_Aligned_data --title Aligned_data .
```

* Open ``multiqc_report_Aligned_data.html`` and ``rnaseq.geneBodyCoverage.curves.png`` in your web browser.

>Q3. Have all the reads been mapped to the reference genome? Which feature has the most reads, does that correlate with the type of sequencing we have? Is it a stranded library? Do you think we have a problem with fragmentation? 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
most of them >90%
```
![](/home/xdavma/Documentation/rnaseq_ans_3.png)
</details><br>-->

## Alignment visualization (IGV)

Remember that a tiled data file file (``.tdf``) is a binary file that contains data that has been pre-processed for faster display in IGV.
We generated the ``tdf`` files for all the samples with this command:

```sh
# generating tdf files
igvtools count                                                           \ # tool used
     Ctrl1Aligned.sortedByCoord.out.bam                                  \ # input filename
     Ctrl1Aligned.sortedByCoord.out.tdf                                  \ # output filename
     /db/Homo_sapiens/Ensembl/GRCh37/Sequence/WholeGenomeFasta/genome.fa \ # path to the genome file
```

* Select one **Ctrl** and one **VL** sample and load their corresponding ``BAM`` and ``tdf`` files in ``IGV``
* Right-click in the ``Annotation track`` to see all known/annotated splice forms
* Try the ``view-as-pairs`` option

>Q4. Are the benefits using a “splice-junction-aware” aligner such as STAR visible? How many transcript isoforms are known (in RefSeq) for the BRCA1 gene? Do all of them seem to be expressed in this sample? 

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

* Color the alignment by ``First of pair strand``

>Q5. Is this dataset “stranded” or “unstranded”? 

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

>Q6. Are there any genes with exceptional expression level? Which ones? Are they annotated? What kind of genes are they?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
A handful. They are not annotated and they might be ncRNAs
```
![](/home/xdavma/Documentation/rnaseq_ans_6.png)

</details><br>-->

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

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](/home/xdavma/Documentation/rnaseq_ans_8.png)

</details><br>-->
***
### Home: [Next Generation Sequencing Analysis with clinical applications](https://github.com/BDC-training/HT25/wiki)
***


_Developed by Marcela Dávila, 2021. Updated by Marcela Dávila, 2023._
