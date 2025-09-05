_Course: HT25 Gene expression analysis using R (SC00034)_
<hr>

## Background 
PCR is typically used to measure the amount of gene transcripts or double-stranded DNA in a sample and is used for both diagnostic and basic research. 
In these exercises we will assess efficiency and quantify gene expression of a target gene ``c-myc``, normalized by a ``control GAPDH`` in kidney samples relative to the brain samples. We will use the ΔΔCT method to get the relative quantification and we will also compare the expression between groups.

## Relative quantification using the ΔΔCT method


1. First install and load all the required packages:

```r
install.packages(tidyverse)
install.packages(rstatix)
install.packages(ggpubr)

library(tidyverse)
library(rstatix)
library(ggpubr)
```



***
_Developed by Björn Andersson and Jari Martikainen, 2025._
