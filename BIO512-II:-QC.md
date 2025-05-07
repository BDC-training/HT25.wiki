_Course: HT25 Bioinformatic for RNA and protein analysis (BIO512)_
<hr>


**This exercise will showcase the first step in any experiment, quality control.**

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/Admin/blob/main/img/transcriptomics_2.png" width="50%"></p>

***
## Sequencing QC (FastQC, MultiQC and Trim Galore)

We will start by looking at the quality of the sequencing data. [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program that generates general statistics of sequencing data. Since we have a lot of samples, it is convenient to merge all the reports and stats files. We can achieve this by using [MultiQC](http://multiqc.info/).

* Load these modules:

```
fastqc/0.12.1
multiqc/1.14
trimgalore/0.6.10
```

We will be using the queueing system to make the most of the server resources.

* Create a file named ``qc.sh``
* Copy this text:

```
#!/bin/bash -l

#$ -N QC_<your_name>
#$ -j y
#$ -cwd
#$ -pe mpi 1 
#$ -q all.q

# input
file=$1

# modules
fastqc/0.12.1
module load java/jdk17

# run QC on a fastq file
<write here your command to run fastqc>

```

* Modify accordingly
* Save the changes 
* Queue the job using ``qsub``

<details>
  <summary><i>Need some help?</i></summary>

```
qsub qc.sh fastq/ERR1523942_12_1.fastq.gz
```

</details>

* Look at the queue. _Hint: use ``qstat``_

>Q. Is your job running? or is it waiting to be processed?


* Analyze all samples

<details>
  <summary><i>Need some help?</i></summary>
Remember we can use for-loops:

```
 for i in /path/to/the/fastq/files/*gz; do qsub qc.sh $i; done
```

</details>

* Run ``multiqc`` to create the summary of all fastqc reports. Use the following flags:

```
   --filename multiqc_report_Raw_data 
   --title Raw_data 
```

* Open the geretated htlm report and answer the following questions. _Hint: you can use ``firefox`` in the server or you can download the report to your computer (this is a quicker to navigate the report)_

<details>
  <summary><i>Need some help?</i></summary>
Don't forget the ampersand "&"

``` 
firefox /name/of/your/multiqc_report.html &
```
</details>

>Q. How many reads do we have per sample? Do you think it is enough to do a differenciale expression (DE) analysis?

<!--
<img src="https://github.com/bcfgothenburg/Admin/blob/main/img/transcriptomics_3.png" width="50%"></p>
-->

>Q. As you can see, the % of duplicates is quite high. It this normal or could it cause any problems in the downstream analysis?

<!--
<img src="https://github.com/bcfgothenburg/Admin/blob/main/img/transcriptomics_4.png" width="50%"></p>
<img src="https://github.com/bcfgothenburg/Admin/blob/main/img/transcriptomics_4_a.png" width="50%"></p>
-->

>Q. Looking a the Sequence Quality Histograms. What can you conclude about the quality?

<!--
<img src="https://github.com/bcfgothenburg/Admin/blob/main/img/transcriptomics_5.png" width="50%"></p>
-->

>Q. All samples failed the Per Base Sequence Content, why? Can this have a negative impact on the analysis of our data?

<!--
<img src="https://github.com/bcfgothenburg/Admin/blob/main/img/transcriptomics_6.png" width="50%"></p>
<img src="https://github.com/bcfgothenburg/Admin/blob/main/img/transcriptomics_7.png" width="50%"></p>
-->

>Q. In the Sequence Lentgh Distribution is shown that there are different lengths of sequences. What could be an explanation of this, since in the paper it is stated that _"Libraries were ... sequenced using the HiSeq SBS V4 kit (2 × 125 base pair paired-end reads) 125 base pair paired-end reads)"_?

<!--
<img src="https://github.com/bcfgothenburg/Admin/blob/main/img/transcriptomics_9.png" width="50%"></p>
-->

>Q. In the Adapter Content graph, we see ther presence of an adapter. Which one is it and can it cause a problem when performnig the downstream analysis?

<!--
<img src="https://github.com/bcfgothenburg/Admin/blob/main/img/transcriptomics_10.png" width="50%"></p>
-->

>Q. In the overall, What are your conclusions about the quality of the sequencing?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```
Expected graphs, a little per base N content, expected duplication level. Ok!
```
</details><br>-->


## QC Filtering (Trim Galore!)

There are a lot of tools that can help us to trim our data based on quality, either by removing the low quality ends,
possible adapters left, etc. [Trim Galore](http://www.bioinformatics.babraham.ac.uk/projects/trim_galore/)
offers both quality and adapter trimming as well as quality control reports. 

* Create a file named ``trim.sh``
* Copy the following text:

```
#!/bin/bash -l

#$ -N TrimGalore_<your_name>
#$ -j y
#$ -cwd
#$ -pe mpi 1 
#$ -q all.q

# input
file=$1

# modules
module load trimgalore/0.6.10
module load fastqc/0.12.1
module load java/jdk17

# processing R1 and R2 simultaneously
<write here your command to run trim_galore>
```
_Note: Running ``trim-galore`` without flags will give you the usage of the tool._

* Use the following flags:

```
   --paired 
   --quality 20 
   --max_n 0.2 
   --length 40 
   --fastqc 
   -o trim_galore 
```

* Save the changes 
* Queue the job using ``qsub``

<details>
  <summary><i>Need some help?</i></summary>

```
qsub trim.sh ERR1523942
```

</details>
<!--
--paired --quality 20 --max_n 0.2 --length 40 --fastqc -o trim_galore /home/courses/Transcriptomics/$1"_12_1.fastq.gz" home/courses/Transcriptomics/$1"_12_2.fastq.gz" 
-->

Look at the queue to check that your job is successfully running. If you would process all chromosomes, the job would finish in ~90 mins for each sample.


>Q. What do all the flags mean?

* Run ``multiqc`` with these flags:

```sh
   --filename multiqc_report_Trimmed_data 
   --title Trimmed_data                     
```

Open the report file from the trimmed data ``multiqc_report_Trimmed_data.html`` and answer the following:

>Q. How many reads were trimmed? 

>Q. If you didn't use the Universal Illumina adapter, how would you specify your adapter in the command line above? _Hint: Look in the manual page for TrimGalore_


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
~0.2 – 0.6% 9M-27M bp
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
