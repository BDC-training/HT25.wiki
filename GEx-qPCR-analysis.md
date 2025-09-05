_Course: HT25 Gene expression analysis using R (SC00034)_
<hr>

## Background 
PCR is typically used to measure the amount of gene transcripts or double-stranded DNA in a sample and is used for both diagnostic and basic research. 
In these exercises we will assess efficiency and quantify gene expression of a target gene ``c-myc``, normalized by a ``control GAPDH`` in kidney samples relative to the brain samples. We will use the ΔΔCT method to get the relative quantification and we will also compare the expression between groups.

## Getting started


1. First install and load all the required packages:

```r
install.packages(tidyverse)
install.packages(rstatix)
install.packages(ggpubr)

library(tidyverse)
library(rstatix)
library(ggpubr)
```

2. Read the data directly from the web using the function `read_csv` and save it to the data frame `raw_qpcr_data`
```r
raw_qpcr_data <- read_csv("https://github.com/BDC-training/files/raw/refs/heads/main/qpcr_raw_data.csv")
```

## Exercises
Exercise: Get to know the data by using `head()`, `str()` and also check if the Ct values are in the normal range (15-35) using `summary()`

<details>
  <summary>Solution</summary>
  
  
  ```r
  head(raw_qpcr_data)
  str(raw_qpcr_data)
  summary(raw_qpcr_data)
  ```

* Low Ct values (typically 15-25): Indicate a high concentration of the target nucleic acid in the initial sample.
* Moderate Ct values (typically 26-35): Suggest a moderate amount of the target.
* High Ct values (typically >35): Indicate a low amount of the target. Values above 35 are often considered to be in a less reliable range, as they may be due to the detection of primer-dimers or other non-specific amplification products.
</details>

Exercise: The first step for calculating ΔΔCt is averaging the Ct values of technical replicates for each combination of Condition and Gene in `raw_qpcr_data`. Calculate the average Ct values by using the `group_by()`and `summarise()` functions and the average values to `averaged_qpcr_cts`. Therafter, use `head()` to inspect `averaged_qpcr_cts`

<details>
  <summary>Solution</summary>
  
  
  ```r
averaged_qpcr_cts <- raw_qpcr_data %>%
  group_by(SampleID, Condition, Gene) %>%
  summarise(mean_Ct = mean(Ct_Value, na.rm = TRUE)) %>% # na.rm for robustness
  ungroup # it's good practice to ungroup the data

  head(averaged_qpcr_cts)
  ```
</details>

Exercise: Identify housekeeping and target genes to be able to calculate the relative fold change for the ΔΔCt method. First create a vector of all unique gene names. First extract all unique gene names by using the `pull()` and `unique()` function and save it to the vector called `gene_names`. Thereafter, create two vectors one for housekeeping genes called `housekeeping_gene_names` and one for the target genes called `target_gene_names` by using the function `str_subset()`. Type `?str_subset` in the console for information and examples on how to use it.

<details>
  <summary>Solution</summary>
  
  
  ```r
  gene_names <- averaged_qpcr_cts %>% pull(Gene) %>% unique

  housekeeping_gene_names <- gene_names %>% str_subset("House")
  target_gene_names <- gene_names %>% str_subset("House", negate = TRUE) # in real life data gene names can vary so the safest is to negate House
  ```
</details>

***
_Developed by Björn Andersson and Jari Martikainen, 2025._
