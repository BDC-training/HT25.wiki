_Course: HT25 Bioinformatic for RNA and protein analysis (BIO512)_
<hr>


**The aim of this practical is to introduce you to a general workflow to perform a functional analysis based on the results of an RNAseq experiment.**
***
<p  align="center">
<img src="https://htseq.readthedocs.io/en/master/_images/count_modes.png" width="40%"></p>

***
## Gene quantification 

Counting reads that map to a gene may sound trivial. [HTseq-count](http://htseq.readthedocs.io/en/master/count.html), a python package that help us to process data from high-throughput sequencing assays, has a nice [figure](https://htseq.readthedocs.io/en/master/_images/count_modes.png) illustrating different cases. 

>Q8. Would you prefer any of the 3 modes (union, intersection_strict, intersection_nonempty) as counting strategy? Why?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
It depends on what we want to quantify
```
</details><br>-->

[featureCounts](https://subread.sourceforge.net/) is a program for counting reads to genomic features such as genes, exons, promoters and genomic bins. It is quicker than other tools and it can generate a matrix on the go, which would be the input to the ``Differential expression`` analysis: 

Create a file named ``counts.sh``, add the following and run:


```sh
#!/bin/bash -l

#$ -N count_<your_name>
#$ -j y
#$ -cwd
#$ -pe mpi 1 
#$ -q all.q

# input
dirGenes=/home/db/Homo_sapiens/Ensembl/GRCh37/Annotation/Genes
dirIndex=/home/db/Homo_sapiens/Ensembl/GRCh37/Sequence/STARIndex/2.7.4a/
dirTrim=/home/xdavma/transcriptomics/trim_galore/

# modules
module load subread/2.0.6

# mapping trimmed reads with default parameters for one sample
featureCounts -p                                            \ # indicative that we are using paired-end data
    --countReadPairs                                        \ # Count fragments instead of reads
    -s 2                                                    \ # library strandness: reverse
    -t exon                                                 \ # feature to count
    -a /db/Homo_sapiens/Ensembl/GRCh37/genes.gtf            \ # transcript annotation 
    -o VL.counts                                            \ # output file name
     BAM-FILE_1 BAM-FILE-2 BAM-FILE-3 ...                   \ # alignment files 
```

>Q9. Why are we using ``reverse`` as strand-specific assay?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Because the protocol used gives the information of the opposite strand. 
If you see the picture above, pink should indicate forward while 
the purple should indicate reverse, but in this case is reversed.
```
</details><br>-->

* Have a look at the ``VL.counts`` file, you can directly open in excel

>Q10. Can you identify any DE gene? Is it possible to make any comparison among the samples?

The output format of featurecounts is a tab separated file, first two rows are the command and the header. 
First column is geneid, columns 2-6 contain additional information. The count information is starting from column 7. 

```
'# Program:featureCounts v2.0.6; Command:"featureCounts" "-p" "--countReadPairs" "-s" "2" "-t" "exon" "-a" "/home/db/Homo_sapiens/Ensembl/GRCh37/Annotation/Genes/genes.gtf" "-o" "VL.counts" "Ctrl1Aligned.sortedByCoord.out.bam" "Ctrl2Aligned.sortedByCoord.out.bam" "Ctrl3Aligned.sortedByCoord.out.bam" "Ctrl4Aligned.sortedByCoord.out.bam" "Ctrl5Aligned.sortedByCoord.out.bam" "VL1Aligned.sortedByCoord.out.bam" "VL2Aligned.sortedByCoord.out.bam" "VL3Aligned.sortedByCoord.out.bam"
Geneid  Chr     Start   End     Strand  Length  Ctrl1Aligned.sortedByCoord.out.bam      Ctrl2Aligned.sortedByCoord.out.bam      Ctrl3Aligned.sortedByCoord.out.bam      Ctrl4Aligned.sortedByCoord.out.bam       Ctrl5Aligned.sortedByCoord.out.bam      VL1Aligned.sortedByCoord.out.bam        VL2Aligned.sortedByCoord.out.bam        VL3Aligned.sortedByCoord.out.bam
ENSG00000223972 1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1 11869;11872;11874;12010;12179;12595;12613;12613;12613;12975;13221;13221;13225;13403;13453;13661 12227;12227;12227;12057;12227;12721;12697;12721;12721;13052;13374;14409;14412;13655;13670;14409  +;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+ 1756    0       16      17      20      9       1       0       0

```

When reading in the count matrix into R later we will have in mind that we want to skip the first row containing the command, and we only keep the first column and the count columns. 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

It is a little difficult to find DE genes. 
It would be possible if all the samples had the same amount of reads, 
but since the sequencing will give you different coverage, 
you should never compare raw counts.
```

![](images/rnaseq_ans_9.png)

</details><br>-->

## A note on normalization

There are different methods to quantify genes, and there has been a lot of debate as to which is the best one.
[Here](http://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/) you can find an attempt to clarify some terms.

>Q11. In your opinion, which is the best counting method? RPKM, FKPM, TPM? Why?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
This is a personal question. However TPM let’s you compare datasets that are sequenced a different time points. 
And it is the one that big databases are using as standard measurement
```
</details><br>-->

***
### Home: [Next Generation Sequencing Analysis with clinical applications](https://github.com/BDC-training/HT25/wiki)
***


_Developed by Marcela Dávila, 2021. Updated by Marcela Dávila, 2023._
