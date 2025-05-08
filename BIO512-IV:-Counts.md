_Course: HT25 Bioinformatic for RNA and protein analysis (BIO512)_
<hr>


**The aim of this practical is to introduce you to a general workflow to perform a functional analysis based on the results of an RNAseq experiment.**
***
<p  align="center">
<img src="https://htseq.readthedocs.io/en/master/_images/count_modes.png" width="40%"></p>

***
## Alignment visualization (IGV)

* Open IGV

```
module load igv/2.16.1
igv.sh &
```

* Load the ``Human (GRCh37/hg19)`` genome
* Select one **Normal** and one **Infected** sample and load their corresponding ``BAM``
* Go to the _IFNG_ gene
  * You can type the gene name in the search box
* Set the ``Data Range`` to 300 for the **Normal** sample
  * Right click in the **Coverage track**
  * Select ``Set Data Range``
  * Set the ``Max`` to 300. 
* Do the same for the **Infected** sample

>Q. Based on the coverage, is this gene up- or down-regulated?

* Color the **Normal** alignment by strand
  * Right click in the **Normal** alignment
  * Select ``Color alignments by``
  * Click on ``read strand``

>Q. What does this coloring scheme show?
 
* Color the **Infected** alignment by first of pair strang
  * Right click in the **Infected** alignment 
  * Select ``Color alignments by``
  * Click on  ``first of pair strand`` 

>Q. Based on this coloring scheme, what type of library do we have? unsranded, stranded or reverse stranded. Why?

>Q. What are the benefits of using a “splice-junction-aware” aligner such as STAR? 

>Q. Investigate these genes and try to determine if they are up- or downregulated: _CD163_, _KLRD1_, _KLRC1_, _BCL2L14_ and _OLR1_

>Q. Could the aforementioned genes be related to infection?

## Gene quantification (featureCounts)

Counting reads that map to a gene may sound trivial. [HTseq-count](http://htseq.readthedocs.io/en/master/count.html), a python package that help us to process data from high-throughput sequencing assays, has a nice [figure](https://htseq.readthedocs.io/en/master/_images/count_modes.png) illustrating different cases. 

>Q. Would you prefer any of the 3 modes (union, intersection_strict, intersection_nonempty) as counting strategy? Why?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
It depends on what we want to quantify
```
</details><br>-->

[featureCounts](https://subread.sourceforge.net/) is another program for counting reads to genomic features such as genes, exons, promoters and genomic bins. It is quicker than other tools and it can generate a matrix on the go, which would be the input to the ``differential expression`` analysis: 

* Create a file named ``counts.sh``
* Add the following  and modify accordingly

```sh
#!/bin/bash -l

#$ -N count_<your_name>
#$ -j y
#$ -cwd
#$ -pe mpi 1 
#$ -q all.q

# input
gtf=/home/db/Homo_sapiens/Ensembl/GRCh37/Sequence/WholeGenomeFasta/genes_chr12.gtf

# modules
module load subread/2.0.6

# mapping trimmed reads with default parameters for one sample
featureCounts -p                               \ # indicative that we are using paired-end data
    --countReadPairs                           \ # Count fragments instead of reads
    -s 2                                       \ # library strandness: reverse
    -t exon                                    \ # feature to count
    -a $gtf                                    \ # transcript annotation 
    -o Leishmania.counts                               \ # output file name
     BAM-FILE_1 BAM-FILE-2 BAM-FILE-3 ...      \ # alignment files 
```

>Q. Why are we using ``reverse`` as strand-specific assay?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Because the protocol used gives the information of the opposite strand. 
If you see the picture above, pink should indicate forward while 
the purple should indicate reverse, but in this case is reversed.
```
</details><br>-->

Have a look at the ``Leishmania.counts`` file, you can directly open it in excel. The output format of ``featurecounts`` is a tab separated file, first two rows are the command and the header. First column is geneid, columns 2-6 contain additional information. The count information is starting from column 7. 

>Q. Can you identify any DE gene? 


When reading in the count matrix into R, we will have in mind that we want to skip the first row containing the command, and we only keep the first column and the count columns. 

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

>Q. In your opinion, which is the best counting method? RPKM, FKPM, TPM? Why?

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
