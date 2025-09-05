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

Exercise: As a next step, create two separate data frames for housekeeping and target genes. Use `average_qpcr_cts` and filter on the housekeeping gene names created in the previous excercise (`housekeeping_gene_names`) and save it to `housekeeping_cts`. Similarily, use `average_qpcr_cts` and filter on the target gene names created in the previous excercise (`target_gene_names`) and save it to `target_cts`

<details>
  <summary>Solution</summary>
  
  
  ```r
  housekeeping_cts <- averaged_qpcr_cts %>%
    filter(Gene %in% housekeeping_gene_names)

  target_cts <- averaged_qpcr_cts %>%
    filter(Gene %in% target_gene_names)
  ```
</details>

Exercise: Calculate mean housekeeping Ct for each combination of biological sample and condition by once again using `group_by()` and `summarise()` and save it to `housekeeping_cts_mean`

<details>
  <summary>Solution</summary>
  
  
  ```r
  housekeeping_cts_mean <- housekeeping_cts %>%
    group_by(SampleID, Condition) %>%
    summarise(mean_Ct_housekeeping = mean(mean_Ct)) %>%
    ungroup
  ```
</details>

Exercise: Merge `target_cs` with `housekeeping_cts_mean` by using `left_join()` and merge by SampleID and Condition and save it to `merged_ct_data`.

<details>
  <summary>Solution</summary>
  
  
  ```r
  merged_ct_data <- target_cts %>% left_join(housekeeping_cts_mean, by = c("SampleID", "Condition"))
  ```
</details>

Exercise: Calculate delta Ct (ΔCt) by using `mutate()` and substracting mean_Ct_houskeeping from mean_Ct and call the new variable delta_Ct.

<details>
  <summary>Solution</summary>
  
  
  ```r
  merged_ct_data <- merged_ct_data %>% mutate(delta_Ct = mean_Ct - mean_Ct_housekeeping)
  ```
</details>

Exercise: Calculate delta-delta Ct (ΔΔCt) using the code below

  ```r
  # Compute delta ct means for the controls
  control_delta_ct_means <- merged_ct_data %>%
    filter(Condition == "Control") %>%
    group_by(Gene) %>%
    summarise(mean_delta_Ct_control = mean(delta_Ct)) %>%
    ungroup

  # Calculate the delta-delta Ct (ΔΔCt) by merging merged_ct_data with control_delta_ct_means
  # and substracting mean_delta_Ct_control from delta_Ct
  delta_delta_ct_data <- merged_ct_data %>%
    left_join(control_delta_ct_means, by = "Gene") %>%
    mutate(delta_delta_Ct = delta_Ct - mean_delta_Ct_control)
  ```

Exercise: Calculate the relative gene expression (fold change) using the formula: fold change = 2^-ΔΔCT. Pipe the data frame `delta_delta_ct_data` to `mutate` and create a variable `fold_change` using the formula. 

<details>
  <summary>Solution</summary>
  
  
  ```r
  delta_delta_ct_data <- delta_delta_ct_data %>%
    mutate(fold_change = 2^(-delta_delta_Ct))
  ```
</details>


Exercise: Before performing a statistical test it is always a good idea to visualize the data to check that everything looks good. For qPCR we can plot summary data in a bar plot. To create the summary data use the code below
 
```r
summarized_expression <- delta_delta_ct_data %>%
  group_by(Gene, Condition) %>%
  summarise(
    mean_fold_change = mean(fold_change),
    sd_fold_change = sd(fold_change)) %>%
  ungroup
```


and to plot the summary data use the code below:

  ```r
  summarized_expression %>% 
  ggplot(aes(x = Gene, y = mean_fold_change, fill = Condition)) +
    geom_bar(stat = "identity", position = position_dodge(width = 0.7), width=0.7, color = "black") +
    geom_errorbar(aes(ymin = mean_fold_change - sd_fold_change,
                      ymax = mean_fold_change + sd_fold_change),
                  position = position_dodge(width = 0.7), width = 0.2) +
    labs(
      x = "Gene",
      y = "Fold change"
    ) +
    theme_minimal()
  ```

as usual you can use `?` and the name of the function (e.g `?geom_bar`) to get more info and see examples.

Exercise: Perform a statistical test comparing the ΔCT values between conditions. Use the data frame `merged_ct_data` and perform t-test using `t_test()` function from the `rstatix` package. To do this for each gene start with `group_by(Gene)` before piping to `t_test()`

<details>
  <summary>Solution</summary>
  
  
  ```r
  stat_results <- merged_ct_data %>%
    group_by(Gene) %>%
    t_test(delta_Ct ~ Condition)

  print(stat_results)
  ```
</details>

  
Exercise: Use boxplots to visualize the distribution of ΔCT between conditions in `merged_ct_data`

<details>
  <summary>Solution</summary>

  ```r
merged_ct_data %>%
ggplot(aes(x = Condition, y = delta_Ct, fill = Condition)) +
    geom_boxplot(alpha = 0.7) +
    geom_jitter(width = 0.1, alpha = 0.6, size = 1.5) +
    facet_wrap(~ Gene, scales = "free_y") + 
    theme_classic()

  # Note: If you would like to have an indication of significance in the plot, you can use the ggpubr package.
  merged_ct_data %>%
  ggplot(aes(x = Condition, y = delta_Ct, fill = Condition)) +
    geom_boxplot(alpha = 0.7) +
    geom_jitter(width = 0.1, alpha = 0.6, size = 1.5) +
    facet_wrap(~ Gene, scales = "free_y") + 
    theme_classic() +
    geom_pwc(method="t.test", label="p")
  ```
</details>


</details>

## If you have time: Look at the examples for working with a standard curve

Read in data:
```r
standard_curve_data <- read.csv("standard_curve_data.csv")

head(standard_curve_data)
 ```

Plot the standard curve:
```r
standard_curve_data %>%
ggplot(aes(x = Log_Quantity, y = Ct_Value)) +
  geom_point(aes(color = factor(Dilution_Factor)), size = 3) +
  geom_smooth(method = "lm", se = FALSE, color = "darkblue", linetype = "dashed") +
  labs(
    x = "log10(Initial Quantity)",
    y = "Ct Value",
    color = "Dilution Factor"
  ) +
  theme_minimal() +
  scale_color_viridis_d()
```

Calculating PCR Efficiency from the standard curve slope using the `lm()` function:

```r
lm_model <- lm(Ct_Value ~ Log_Quantity, data = standard_curve_data)

# Extract the slope
slope <- coef(lm_model)["Log_Quantity"]

# Calculate PCR efficiency
efficiency <- (10^(-1/slope)) - 1
efficiency_percentage <- efficiency * 100

# Print slope and efficiency percentage
print(slope)
print(efficiency_percentage)
```


***
_Developed by Björn Andersson and Jari Martikainen, 2025._
