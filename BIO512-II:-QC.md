_Course: HT25 Bioinformatic for RNA and protein analysis (BIO512)_
<hr>


**This exercise will showcase the first step in any experiment, quality control.**

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/Admin/blob/main/img/transcriptomics_2.png" width="50%"></p>

***
## Sequencing QC (FastQC, MultiQC and Trim Galore)

We will start by looking at the quality of the sequencing data. [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program that generates general statistics of sequencing data. Since we have a lot of samples, it is convenient to merge all the reports and stats files. We can achieve this by using [MultiQC](http://multiqc.info/).


We will be using the queueing system to make the most of the server resources.

* Create a directory named ``logs``. Here we will write all the logs from the runs.

* Create a file named ``qc.sh``
* Copy this text:

```
#!/bin/bash
#SBATCH -A C3SE408-25-2
#SBATCH -J fastqc
#SBATCH -p vera
#SBATCH -N 1 --cpus-per-task=12 # Request 1 node with 12 CPUs
#SBATCH -t 01:00:00
#SBATCH --output=/cephyr/users/[your username]/Vera/ex1/logs/fastqc_%j.out 
#SBATCH --error=/cephyr/users/[your username]/Vera/ex1/logs/fastqc_%j.err  

# input
file=$1

# modules
module load FastQC

# run QC on a fastq file
<write here your command to run fastqc>

```

* Modify accordingly
* Save the changes 
* Queue the job using ``sbatch``

<!--<details>
  <summary><i>Need some help?</i></summary>

```
sbatch qc.sh fastq/ERR1523942_12_1.fastq.gz
```

</details>
-->



* Look at the queue. _Hint: use ``squeue -u [username]``_

>Q. Is your job running? or is it waiting to be processed?


* Analyze all samples

<details>
  <summary><i>Need some help?</i></summary>
Remember we can use for-loops:

```
 for i in /path/to/the/fastq/files/*gz; do sbatch qc.sh $i; done
```

</details>

* Run ``multiqc`` to create the summary of all fastqc reports (don't forget to load the corresponding module). Use the following flags:

```
   --filename multiqc_report_Raw_data 
   --title Raw_data 
```
<details>
  <summary><i>Need some help?</i></summary>
Don't forget the ampersand "&"

``` 
cd fastq
multiqc . --filename multiqc_report_Raw_data --title Raw_data 
```
</details>



* Open the generated htlm report and answer the following questions. _Hint: you can use ``firefox`` in the server or you can download the report to your computer (this is a quicker to navigate the report)_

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

>Q. As you can see, the % of duplicates is quite high. Is this normal or could it cause any problems in the downstream analysis?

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
possible adapters left, etc. [Trimmomatic ](http://www.usadellab.org/cms/?page=trimmomatic)
is a flexible read trimming tool for Illumina NGS data.

* Go to your ``ex1`` folder and create a folder named ``trimmed``
* Create a file named ``trim.sh``
* Copy the following text:

```
#!/bin/bash
#SBATCH -A C3SE408-25-2
#SBATCH -J trimmomatic
#SBATCH -p vera
#SBATCH -N 1 --cpus-per-task=12 # Request 1 node with 12 CPUs
#SBATCH -t 01:00:00
#SBATCH --output=/cephyr/users/[your username]/Vera/logs/trimmomatic_%j.out 
#SBATCH --error=/cephyr/users/[your username]/Vera/logs/trimmomatic_%j.err  


# input
file=$1

# modules
module load Trimmomatic
module load FastQC

# processing R1 and R2 simultaneously
<write here your command to run trimmomatic>
<write here your command to run FastQC>
```
_Note: Running ``trimmomatic`` without flags will give you the usage of the tool._

* Use the following flats:

```
LEADING:5 
TRAILING:5 
MINLEN:40
```

<!--<details>
  <summary><i>Need some help?</i></summary>

```
PE ERR1523942_12_1.fastq.gz ERR1523942_12_2.fastq.gz ERR1523942_12_1.paired.fastq.gz ERR1523942_12_1.unpaired.fastq.gz ERR1523942_12_2.paired.fastq.gz ERR1523942_12_2.unpaired.fastq.gz LEADING:5 TRAILING:5 MINLEN:40

or 

PE $1_12_1.fastq.gz $1_12_2.fastq.gz $1_12_1.paired.fastq.gz $1_12_1.unpaired.fastq.gz $1_12_2.paired.fastq.gz $1_12_2.unpaired.fastq.gz MINLEN:40

```
</details>
-->


* Save the changes 
* Queue the job using ``sbatch``

<!--<details>
  <summary><i>Need some help?</i></summary>

```
sbatch trim.sh ERR1523942
```
</details>
-->



<!--
--paired --quality 20 --max_n 0.2 --length 40 --fastqc -o trim_galore /home/courses/Transcriptomics/$1"_12_1.fastq.gz" home/courses/Transcriptomics/$1"_12_2.fastq.gz" 

java -jar trimmomatic-0.39.jar PE input_forward.fq.gz input_reverse.fq.gz output_forward_paired.fq.gz output_forward_unpaired.fq.gz output_reverse_paired.fq.gz output_reverse_unpaired.fq.gz ILLUMINACLIP:TruSeq3-PE.fa:2:30:10:2:True LEADING:3 TRAILING:3 MINLEN:36

-->

Look at the queue to check that your job is successfully running. If you would process all chromosomes, the job would finish in ~90 mins for each sample.

Run ``fastqc`` on the newly trimmed files.

>Q. What do all the flags mean?

* Run ``multiqc`` with these flags:

```sh
   --filename multiqc_report_Trimmed_data 
   --title Trimmed_data                     
```

Open the report file from the trimmed data ``multiqc_report_Trimmed_data.html`` and answer the following:

>Q. How many reads were trimmed? 

>Q. If you didn't use the Universal Illumina adapter, how would you specify your adapter in the command line above? _Hint: Look in the manual page for Trimmomatic_


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
~0.2 – 0.6% 9M-27M bp
 ```
![](/home/xdavma/Documentation/rnaseq_ans_1.png)

```{console}
To trim my adapter I would need to add -a MY_ADAPTER in the cmd line
ILLUMINACLIP:TruSeq3-PE.fa:2:30:10:2:True 
```

![](/home/xdavma/Documentation/rnaseq_ans_2.png)

</details><br>-->

***
### Home: [BIO512: Bioinformatics for RNA and protein analysis](https://github.com/BDC-training/HT25/wiki)
***


_Developed by Marcela Dávila, 2021. Updated by Marcela Dávila, 2023,2025._
