_Course: HT25 Bioinformatic for RNA and protein analysis (BIO512)_
<hr>


**This exercise will showcase the first step in any experiment, quality control.**

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/Admin/blob/main/img/transcriptomics_2.png" width="50%"></p>

***
## Sequencing QC (FastQC, MultiQC and Trim Galore)

We will start by looking at the quality of the sequencing data. [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program that generates general statistics of sequencing data. Since we have a lot of samples, it is convenient to merge all the reports and stats files. We can achieve this by using [MultiQC](http://multiqc.info/).

First load these modules:

```
fastqc/0.12.1
multiqc/1.14
trimgalore/0.6.10
```

Create a file named ``qc.sh`` and add the following:

```
#!/bin/bash -l

#$ -N QC
#$ -j y
#$ -cwd
#$ -pe mpi 1 
#$ -q all.q

# run QC on a fastq file

<write here your command>

# print end message
echo "--------------- Fin ---------------"
```

Insert your command to run ``fastqc`` and analyze all samples.





```sh
# running fastqc for all the samples
fastqc -o . *fastq.gz 

# Running multiqc to gather all html reports
multiqc --filename multiqc_report_Raw_data \ # output filename
    --title Raw_data                       \ # title in the html file
    .                                        # output directory
```
* Open ``multiqc_report_Raw_data.html`` in your web browser.

>Q1. What are your conclusions about the quality of the sequencing?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```
Expected graphs, a little per base N content, expected duplication level. Ok!
```

</details><br>-->


## QC Filtering (Trim Galore!)

There are a lot of tools that can help us to trim our data based on quality, either by removing the low quality ends,
possible adapters left, etc. [Trim Galore!](http://www.bioinformatics.babraham.ac.uk/projects/trim_galore/)
offers both quality and adapter trimming as well as quality control. As we can run ``fastqc`` on the go, the next step is to gather all the reports with ``multiqc``:

```sh
# processing R1 and R2 simultaneously
trim_galore --paired       \ # processes the data as paired-end files (both reads must pass the filters to be retained)
    --quality 20           \ # trims low-quality ends from the reads in addition to adapter removal
    --max_n 0.2            \ # discards reads that exceed the number of N's in the read
    --length 40            \ # discards reads that became shorter than the set length
    --fastqc               \ # runs FastQC on the trimmed set
    -o trim_galore         \ # sets the output directory
    Ctrl1_1.fastq.gz       \ # Read 1 file
    Ctrl1_2.fastq.gz         # Read 2 file

# running multiqc to gather all html reports
multiqc --filename multiqc_report_Trimmed_data --title Trimmed_data .                    
```

* Open the report file from the trimmed data ``multiqc_report_Trimmed_data.html``.

>Q2. How many reads were trimmed? If you didn't use the Universal Illumina adapter, how would you specify your adapter in the command line above? _Hint: Look in the manual page for TrimGalore!_


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
~0.4 – 0.9%
```
![](/home/xdavma/Documentation/rnaseq_ans_1.png)

```{console}
To trim my adapter I would need to add -a MY_ADAPTER in the cmd line
```

![](/home/xdavma/Documentation/rnaseq_ans_2.png)

</details><br>-->

***
### Home: [Next Generation Sequencing Analysis with clinical applications](https://github.com/BDC-training/HT25/wiki)
***


_Developed by Marcela Dávila, 2021. Updated by Marcela Dávila, 2023._
