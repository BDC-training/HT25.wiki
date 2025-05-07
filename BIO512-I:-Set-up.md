_Course: HT25 Bioinformatic for RNA and protein analysis (BIO512)_
<hr>


**The aim of these practicals is to introduce you to a general workflow to perform a functional analysis based on the results of an RNAseq experiment.**


***
<p  align="center">
<img src="https://github.com/bcfgothenburg/HT17/blob/master/Alignment.PNG" width="70%"></p>

***

## The Data

Leishmaniasis, is a disease caused by protozoan parasites of the genus Leishmania and spread by the bite of certain types of sandflies. [Manuela S. L. Nascimento and others (2016)](https://academic.oup.com/jid/article/214/11/1647/2518857?login=true) investigated signature genes in human during this infection using RNAseq. 

Once you have read the article, 

>Q. In which database is the data deposited? What is the accession number? _Hint: focus on the ``RNA Sequencing`` method part_

<!--
ArrayExpress database (available at: http://www.ebi.ac.uk/arrayexpress; accession number E-MTAB-4902).
--> 

* Go to the <ENA>(https://www.ebi.ac.uk/ena/browser/home) database.

* Search for the data using the accession. You should see this screen:

<img src="https://github.com/bcfgothenburg/Admin/blob/main/img/transcriptomics_1.png" width="70%">

>Q. How many samples were sequenced?

<!--
8
-->

To download the sequences click on ``Study (1)`` and then ``ERP016409``. At the bottom of the page you will see a table where you can downlad the ``fastq`` files.

* Click on ``Downoad All`` above the ``Generated FASTQ files: FTP`` column. A window will appear saying that we will download a script.

* Click ``Yes`` and inspect the file.

>Q. Why are there twice as many files as samples?

In a normal situation you would use this file to download your data to the server. However, in our case the data has already been downloaded to avoid several copies of the same files, which may fill up the storage.

* Create a directory named ``Fastq`` and enter the directory.

* Create a symbolic link to the files that are at ``/home/courses/Transcriptomics/``. 

```
ln -s /home/courses/Transcriptomics/ERR1523942_1.fastq.gz .
```

Remember you can do a ``for loop``:

```
for i in *gz; do ln -s $i .; done
```

For each sample identify if it is a ``Normal`` or ``Infected`` sample, and the number of the replicate. This will help us later on when we want to do gene comparisons. _Hint: Click around the ENA webpage_.

| Run Accession | Normal or Infected| Replicate |
|---------------|----|----|
| ERR1523942    | |  |
| ERR1523943    | |  |
| ERR1523944    | |  |
| ERR1523945    | |  |
| ERR1523946    | |  |
| ERR1523947    | |  |
| ERR1523948    | |  |
| ERR1523949    | |  |


<!--
| Run Accession | Type                   | Replicate |
|---------------|------------------------|-----------|
| ERR1523942    | Normal                 | Ctrl1 |
| ERR1523943    | Normal                 | Ctrl2 |
| ERR1523944    | Normal                 | Ctrl3 |
| ERR1523945    | Normal                 | Ctrl4 |
| ERR1523946    | Normal                 | Ctrl5 |
| ERR1523947    | Visceral Leishmaniasis | VL1   |
| ERR1523948    | Visceral Leishmaniasis | VL2   |
| ERR1523949    | Visceral Leishmaniasis | VL3   |
-->
	
## The database

Our samples are from human origin, therefore we will be mapping our ``fastq`` files towards the human genome. Once again, to avoid several copies of the human genome, the database is already prepared and it is found at ``/home/db/Homo_sapiens/Ensembl/GRCh37/Sequence/HISATIndex/genome.fa``.

To practice how you would prepare a database to be used by mapping algorithms, we will use the _Leishmania infantum_ genome.

* Create a directory named ``db`` and enter the directory.

>Q. Besides Ensemble, from where could you download the _Leishmania infantum_ genome?

* Go to [EnsemblProtists](https://protists.ensembl.org/index.html), a browser for protist genomes like _Leishmania_.

* Click on the ``Downloads`` tab at the top of the page.

In the table locate _Leishmania infantum_ and click on ``FASTA`` under ``DNA(FASTA)``, as we want the entire genome. You will be redirected to the ftp site of Ensembl. 

* Copy the link to the [Leishmania_infantum_gca_900500625.LINF.dna.toplevel.fa.gz](https://ftp.ebi.ac.uk/ensemblgenomes/pub/release-60/protists/fasta/protists_euglenozoa1_collection/leishmania_infantum_gca_900500625/dna/Leishmania_infantum_gca_900500625.LINF.dna.toplevel.fa.gz) and use ``wget`` to download the genome.

* Unzip the file and load these modules:

```
python/3.11
star/2.7.10
```

* Run ``STAR`` to create the index of the genome. Use the following flags:

```
   --runMode genomeGenerate 
   --genomeDir . 
   --genomeFastaFiles /home/db/Homo_sapiens/Ensembl/GRCh37/Sequence/WholeGenomeFasta/chr12.fa
   --sjdbGTFfile /home/db/Homo_sapiens/Ensembl/GRCh37/Sequence/WholeGenomeFasta/genes_chr12.gtf 
   --sjdbOverhang 124
```


<!--
hisat2-build Leishmania_infantum_gca_900500625.LINF.dna.toplevel.fa  Leishmania_infantum_gca_900500625.LINF.dna.toplevel
-->
>Q. How many files were created? what are they for?

This step doesn't take long for a small genome, however for human genome it will take a while, more than one hour. The good thing is that we do this step only once!

As we are not going to map our samples towards _Leishmania_ remove the ``db`` directory. 












***
### Home: [Next Generation Sequencing Analysis with clinical applications](https://github.com/BDC-training/HT25/wiki)
***






_Developed by Marcela Dávila, 2021. Updated by Marcela Dávila, 2023._
