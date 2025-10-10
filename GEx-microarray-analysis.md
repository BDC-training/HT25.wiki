_Course: HT25 Gene expression analysis using R (SC00034)_
<hr>

## Introduction

[Palmieri O, Creanza TM, Bossa F, et al.](http://europepmc.org/article/MED/25901971) investigated the Genome-wide Pathway Analysis by comparing gene expression data from colonic mucosa in patients with Inflammatory Bowel Disease (IBS). Your task is to analyze the microarray data until the identification of top-ranked genes.

Good Luck\!

## Install and load packages

<!--The first data that we will work with is from an experiment on MCF7
breast cancer cells using Affymetrix HGU95av2 arrays, where the aim is
to study which genes respond to estrogen (and also which ones respond
early and late, although we will not look at that aspect today).-->

1.  For this lab we need the packages limma, oligo, annotate,
    <!--estrogen,--> gplots and hugene10sttranscriptcluster.db<!--hgu95av2.db-->. They contain
    functions and data that we will use. All except `gplots` are
    bioconductor packages. `gplots` is available on CRAN. Install the
    packages using the following code:

<!-- end list -->

``` r
install.packages("gplots","statmod")

if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install(c("limma", "oligo","annotate",
                       "hugene10sttranscriptcluster.db"))
```


2.  Load all the packages using the function `library()`.

    <details>
    <summary>Solution</summary>
  
  
    ```R
    library(limma)
    library(oligo)
    library(annotate)
    library(hugene10sttranscriptcluster.db)

    ```
    </details>


>**Q1. Use the function `sessionInfo()` to see which versions you are
    using of the R packages. Write which versions of the above packages
    you are using in your report.**


## Download and read data

The data used for this exercise is available at
<https://www.ebi.ac.uk/arrayexpress/experiments/E-MTAB-2967/>. To
simplify the download and analysis we have prepared the raw data in the
following
link: https://guse.sharefile.eu/d-s1c544a680044a99a

1.  Here you can choose one of 2 options:
    
    1.  In Rstudio create a new project with the option “new directory”,
        name the folder/project e.g. *Microarray*
    2.  Create a new folder on your computer where you will save this
        exercise. Use `setwd()` to set this folder to your current
        working directory.

    <details>
    <summary>Solution</summary>
  
  
    ```R
    setwd("~/RProjects/Microarray")

    ```
    </details>

2.  Put the folder `dataAffy` in the project folder that you created.
    Save the path to this folder into a variable that you call `readdir`


<details>
<summary>Solution</summary>
  
  
```R
    
readdir <- "dataAffy"

```
</details>



<!-- end list -->


3.  Open a new (R-script or) Rmarkdown file in R and save it in your working
    directory (Microarray).

4.  You can use the `dir()` function to look at what is in the current
    working directory. Also, you can use another file path as argument
    in `dir()` to look at another directory.
    
      - Use `dir()` to take a look at what files are in your current
        working directory.
      - Use `dir()` to see what files are in the “dataAffy” folder.

<details>
<summary>Solution</summary>
  
  
```R
dir()
dir(readdir)
```
</details>

5.  All files with a .CEL ending are data files, and the `targets.txt`
    file is our targets file.
    
      - Go to this directory in Windows Explorer/Finder (or a similar
        file manager on other operating systems) and open targets.txt
        in a text editor or excel to see how it looks.

6.  Now use the `readTargets()` function to read the targets file, and
    save it as a variable called targets. The file is already in a nice
    format, so all you need to input is the path to the file (which you
    stored in the variable `readdir`) and the name of the targets file.
    Use the help file for `readTargets()` if you don’t know how to write
    the arguments.

<!-- end list -->


<details>
<summary>Solution</summary>
  
  
```R
targets<-readTargets("targets.txt", path=readdir)
```
</details>

``` r
targets<-readTargets("targets.txt", path=readdir)
```

7.  Take a look your targets object to learn what information is
    included.

<!-- end list -->

``` r
head(targets)
```

    ##         Source.Name Individual    Name    FileName         disease
    ## 164_I_        164_I        164  164_I_  164_I_.CEL Crohn's disease
    ## 164_II       164_II        164  164_II  164_II.CEL Crohn's disease
    ## 183_I         183_I        183   183_I   183_I.CEL Crohn's disease
    ## 183_II       183_II        183  183_II  183_II.CEL Crohn's disease
    ## 2114_I       2114_I       2114  2114_I  2114_I.CEL Crohn's disease
    ## 2114_II     2114_II       2114 2114_II 2114_II.CEL Crohn's disease
    ##                           phenotype
    ## 164_I_  non-inflamed colonic mucosa
    ## 164_II      inflamed colonic mucosa
    ## 183_I   non-inflamed colonic mucosa
    ## 183_II      inflamed colonic mucosa
    ## 2114_I  non-inflamed colonic mucosa
    ## 2114_II     inflamed colonic mucosa

8.  We will now read all the data into R. Since we work with Affymetrix
    data we use
    <!--the `ReadAffy()` function from the `affy` package or-->
    `read.celfiles()` in the `oligo` package.
      - Read in the data using the <!-- `affy::ReadAffy()` or -->
        `read.celfiles()` function, and store it in an object called
        `rawData`. You will need to input a vector of filenames (using
        the `filenames` argument), the filenames vector need to be the
        full path to the files, to get this you can use
        `file.path(readdir,vector_of_filenames)` (replace
        `vector_of_filenames` with the correct
        vector)<!--and a path to the data files (using the celfile.path argument)-->.
      - By default the samples get the same names as the data files, but
        since you have a sample name vector in the targets data frame
        you can use this together with the `sampleNames` argument to
        give the samples proper names.

    <details>
    <summary>Solution</summary>
  
  
    ```R
    library(oligo)
    rawData<- read.celfiles(filenames = file.path(readdir,targets$FileName), 
                            verbose = FALSE)

    rawData<- read.celfiles(filenames = file.path(readdir,targets$FileName), 
                            sampleNames = targets$Name,
                            verbose = FALSE)


    ```
    </details>


>**Q2. Describe the dataset that you have just read into R. Your
    description should include: array annotation, sample size, number of probes, study design, which groups are present in the dataset, is it a
        paired or unpaired design?**

## Quality Control


Your data is currently saved as an <!--AffyBatch-->
`ExpressionFeatureSet` object, which cannot be handled by limma. The
function `rma()` in the package <!--affy--> `oligo` can do background
correction, normalization (quantile normalization) and return an
`ExpressionSet` object which limma can take care of. You can also decide
to skip the background correction and/or the normalization using the
normalize and background arguments, and you will still get an
`ExpressionSet` object that you can use in limma functions.

1.  Apply the `rma()` function to your raw data both with and without
    normalization and background correction, and save it as two (or four) new
    variables with suitable
    names

    <details>
    <summary>Solution</summary>
  
  
    ```R
    esetRaw<- oligo::rma(rawData,background=FALSE, normalize=FALSE)
    esetN  <- oligo::rma(rawData,background=FALSE, normalize=TRUE)
    esetB  <- oligo::rma(rawData,background=TRUE, normalize=FALSE)
    esetBN <- oligo::rma(rawData,background=TRUE, normalize=TRUE)


    ```
    </details>


<!-- end list -->

2.  Your data is now stored as an `ExpressionSet` object. We will look
    at it using a boxplot. The `boxplot()` function does not take an
    ExpressionSet object as input since it expects a data frame or a
    matrix. Instead you can translate your ExpressionSet object to a
    data frame using the `exprs()` function.
      - Use the `boxplot()` function together with the `exprs()`
        function to create one boxplot for each of your two
        ExpressionSet objects. Also use the main argument to set
        suitable titles to the two plots.

    <details>
    <summary>Solution</summary>
  
  
    ```R
    library(magrittr)

    esetRaw %>% exprs() %>% boxplot(., las=2,main="raw Data")
    esetBN  %>% exprs() %>% boxplot(., las=2,main= "Normalized data")

    ```
    </details>


    * At the top of the plot window in RStudio there is a button called Export that you can use to save your plots. When you write your code in a rmarkdown file figures will be included in the resulting word/pdf/html file.
    * Add the boxplots of both your data sets (with and without background correction and/or normalization) to your report.


3.  The `plotMDS()` function makes MDS plots. It can read
    `ExpressionSet` objects so you don’t need to use the `exprs()`
    function here.
      - Use the `plotMDS()` to create one MDS plot for each of your two
        ExpressionSet objects, use the `col` argument to label the
        patient groups and/or phenotypes in different colors.
      - *Include the two MDSplots in your report.*

    <details>
    <summary>Solution</summary>
  
  
    ```R
    plotMDS(esetRaw, 
        col=targets$disease %>% as.factor() %>% as.numeric())
    plotMDS(esetBN,  
        col=targets$disease %>% as.factor() %>% as.numeric())
    plotMDS(esetBN,  
        col=targets$phenotype %>% as.factor() %>% as.numeric())

    ```
    </details>

>**Q3. Write a comment in your report about the differences you can see
    before and after normalization and background correction.**


## Annotation


In this section we will annotate the probes on the array so we know
which genes we have in our dataset.

1.  The function `fData()` can extract feature data from your
    ExpressionSet objects.

Take a look at the head of the feature data from your background corrected and normalized data
set.

<details>
<summary>Solution</summary>
  
  
```R
head(fData(esetBN))

```
</details>



As you saw, the feature data is currently empty but you can get the row
names with the function `rownames()`.

<details>
<summary>Solution</summary>
  
  
```R
rownames(head(fData(esetBN)))

```
</details>


The row names tell you the names of the probes. They are not very
informative, but currently this is all you know about the probes.

2.  We will use the `hugene10sttranscriptcluster.db`
    annotation package to add some gene names to the data. You will get
    the code here, but use the help files for the functions and try to
    understand what happens. You might need to make some small
    adjustments to the code

<!-- end list -->

``` r
ID              <- featureNames(esetBN)
Symbol          <- getSYMBOL(ID, "hugene10sttranscriptcluster.db")
fData(esetBN) <- data.frame(Symbol = Symbol)
```

3.  Now use the `fData()` function together with the `head()` function
    again on your normalized data to see the the gene names of your
    first probes.

    <details>
    <summary>Solution</summary>
  
  
    ```R
    esetBN %>% fData() %>% head()
    # or
    head(fData(esetBN))

    ```
    </details>

4.  Here you can see that we have a lot of `NA`s, which means that not
    all probes for this array is associated with a known gene. We will
    now filter out the probes that do not have an annotated gene:

``` r
keep <- which(!is.na(fData(esetBN)$Symbol))
esetBNfiltered<-esetBN[keep,]
```

>**Q4. Why do you think we want to remove the probes that do not annotate to
a gene in our downstream analysis?**

## Data analysis


Now the data is loaded and annotated. It’s time to start analyzing the
data\!

1.  First we need to create a design matrix. We will do a few different
    comparisons;
      - within each phenotype we will compare the two diseases,
      - then we will also within each disease compare the two phenotypes.
      1. For the design matrix, first create a combined vector of the disease and phenotype vectors using `paste0`:
      ```
      Treat <- factor(paste(targets$disease,targets$phenotype,sep="."))
      ```
      2.  Use the `model.matrix()` function to create the design matrix,
        for comparing the two diseases and the phenotypes, giving it the
        Treat vector. Start with the example code below and fill in the
        correct vector.
      ```
      design <- model.matrix(~ 0 + ... )
      ```

    <details>
    <summary>Solution</summary>
  
  
    ```R
    design <- model.matrix(~0+Treat)
    ```
    </details>


      3.  Change the column names of the design matrix to “CD.infl”,
        “CD.nInfl”, “UC.infl” and “UC.nInfl”
      ```
      colnames(design) <- c( ... )
      ```

    <details>
    <summary>Solution</summary>
  
  
    ```R
    design <- model.matrix(~0+Treat)
    ```
    </details>


2.  Create a contrast matrix with 4 contrasts with the `makeContrasts()`
    function. You need to create one contrast for CD.infl-UC.infl, one
    for CD.nInfl-UC.nInfl, one for CD.infl-CD.nInfl and one for
    UC.infl-UC.nInfl.

    <details>
    <summary>Solution</summary>
  
  
    ```R
    cm <- makeContrasts(CDvsUCforInfl    = CD.infl-UC.infl, 
                        CDvsUCforNonInfl = CD.nInfl-UC.nInfl,
                        InflvsNonInflforCD = CD.infl-CD.nInfl, 
                        InflvsNonInflforUC = UC.infl-UC.nInfl, levels=design)
    ```
    </details>

3.  Since we need to make comparisons both within and between subjects,
    it is necessary to treat Patient as a random effect. This can be
    done in limma using the `duplicateCorrelation()` function. Remember to
    use the argument `block=` to specify which measurements are from the
    same individual.

    <details>
    <summary>Solution</summary>
  
  
    ```R
    corfit <- duplicateCorrelation(esetBNfiltered,design,
                               block=targets$Individual)
    corfit$consensus

    ```
    </details>


4.  Fit the linear models with the `lmFit()` functions using your
    normalized data and the design matrix as input. Save the result in a
    variable. Again here you need to specify the argument `block=`, and
    the argument `correlation=` with the correlation you just
    calculated.

    <details>
    <summary>Solution</summary>
  
  
    ```R
    fit <- lmFit(esetBNfiltered, design, block = targets$Individual,
                 correlation = corfit$consensus)

    ```
    </details>


5.  Compute coefficients and errors with `contrasts.fit()`. Use your
    linear fit and the contrast matrix as input. Store the results in a
    variable.

    <details>
    <summary>Solution</summary>
  
  
    ```R
    fit2 <- contrasts.fit(fit, cm)
    ```
    </details>


6.  Finally use the `eBayes()` function to calculate moderated
    t-statistics for the linear models and store the results in
    a variable.

    <details>
    <summary>Solution</summary>
  
  
    ```R
    fit2 <- eBayes(fit2)
    ```
    </details>


>**Q5. Above you are doing 4 comparisons, which comparisons are
    paired/unpaired?**

## Results



1.  The `topTable()` function can be used to look at the top-ranked
    genes. You can use the number argument to extract more rows. The
    `nrow()` function usually gives the number of rows of a data frame
    or matrix, but can also be used on your linear fit to extract the
    number of probes. Use the argument `coef=` to specify which contrast
    you are interested in.
    1.  Use the `nrow()` function to find out the number of probes in
        your data.
    2.  Use the number of probes together with your linear fit and the contrast as
        arguments to the `topTable()` function to create four tables with
        all probes.
    3.  How many probes that have significant adjusted p-values on the
        0.05 level, for each of the 4 contrasts? Write these values in
        your report.

    <details>
    <summary>Solution</summary>
  
  
    ```R
    n <-nrow(fit2) #total number of probes
    tt1 <- topTable(fit2,coef = "CDvsUCforInfl", adjust="BH", number=n)
    tt2 <- topTable(fit2,coef = "CDvsUCforNonInfl", adjust="BH", number=n)
    tt3 <- topTable(fit2,coef = "InflvsNonInflforCD", adjust="BH", number=n)
    tt4 <- topTable(fit2,coef = "InflvsNonInflforUC", adjust="BH", number=n)

    ```
    </details>

    <details>
    <summary>Solution</summary>
  
  
    ```R
    sum(tt1$adj.P.Val<0.05)
    sum(tt2$adj.P.Val<0.05)
    sum(tt3$adj.P.Val<0.05)
    sum(tt4$adj.P.Val<0.05)

    ```
    </details>

    
<!-- end list -->
2.  The `decideTests()` function returns a 0 for each non-significant
    test, a 1 if upregulated, and -1 if downregulated.
    1.  Use the `decideTests()` function on your model fit. Save it into
        a variable.
    2.  Use the results form `decideTests()` as argument in `table()`
        function, to learn how many probes are up- and down regulated.
    3.  Now also use the function `vennDiagram()` to see how many genes
        are common in the different comparisons. The input to the
        vennDiagram function is the results matrix you created above. Include your venn diagram in your report.

    <details>
    <summary>Solution</summary>
  
  
    ```R
    results <- decideTests(fit2)
    apply(results,2,table)
    # or ...
    table(results[,1])
    table(results[,2])
    table(results[,3])
    table(results[,4])
    vennDiagram(results)

    ```
    </details>


<!-- end list -->
3.  The `volcanoplot()` function can be used to create a volcano plot.
    Significant genes can be highlighted in the plot by adding the
    number of genes to print with the highlight argument. The imported
    gene names have been saved in a data frame called genes which you
    can access through writing $genes after the name of your fitted
    models.
    1.  Do a volcano plot where you highlight all genes that are
        significant after adjusting for multiple tests. You should use
        the names arguments together with the Symbol vector from the
        genes data frame stored in your model fit.
    2.  Save these plots and include it in your report.

<!-- end list -->

>**Q6. Which pairs of comparisons have the most common significant genes?**

***
### Home: [Gene Expression Analysis using R](https://github.com/BDC-training/HT25/wiki)
***

_Developed by Arvid Sondén 2016. Revised by Maria Nethander 2017. Revised by Malin Östensson 2019-2020_
