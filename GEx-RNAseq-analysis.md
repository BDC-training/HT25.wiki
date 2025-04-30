_Course: HT25 Gene expression analysis using R (SC00034)_
<hr>

[Nascimento M.S.L, et al](https://academic.oup.com/jid/article-lookup/doi/10.1093/infdis/jiw446) combined transcriptional profiling with an experimental model to show that Th17-related genes are suppressed and that Th1 signature genes are induced during human VL (visceral leishmaniasis). In this excercise you will be analyzing their RNAseq data to identify differentially expressed genes.

Good Luck!

## Pre-processing

Next generation sequencing data needs to be processed in order to be used and analyzed. These are the general steps the data needs to go through once you get the raw data (fastq files) from the sequencer center:


<table>
<tr>
<td><img src="https://github.com/bcfgothenburg/HT17/blob/master/qc.PNG" width="50%" align="middle"></td> 
<td>Quality Check: Here we evaluate that the sequencing of our samples is of good quality.</td>
</tr>
<tr>
<td><img src="https://github.com/bcfgothenburg/HT18/blob/master/QC_filter.JPG" width="50%" align="middle"></td>
<td>Quality Filter: Here we remove low quality sequences (or part of a sequence) based on certain criteria.</td>
</tr>
<tr>
<td><img src="https://github.com/bcfgothenburg/HT18/blob/master/rnaseq_aln.JPG" width="40%" align="middle"></td>
<td>Mapping towards a reference genome: Here we compare each read to our reference genome in order to identify the location from where the piece of RNA came from.</td>
</tr>
<tr>
<td><img src="https://github.com/bcfgothenburg/HT18/blob/master/counts.JPG" width="100%" align="middle"></td>
<td>Feature counting: Here we count the amount of reads that have been assigned to the genes. This will give us an idea of the expression level of the genes. The more reads (or more counts) the more expressed the gene is.</td>
</tr>
</table>

After this point, we can do different types of analysis, like differential expression, pathway analysis, etc. The data you will be analyzing was already per-processed following this steps. If you have any questions just ask!

## Install and load packages

There are many software packages for differential expression analysis of RNA-seq data. Several tools, such as ``DESeq2`` and ``edgeR``, start from read counts per gene and use the discrete nature of the data to do statistical tests appropriate for this kind of data.

Here you will use ``DESeq2``, an R package that estimates variance-mean dependence in count data from high-throughput sequencing assays and tests for differential expression based on a model using the negative binomial distribution.

1. Load the ``DESeq2``, ``pheatmap``, ``RColorBrewer``,``AnnotationDbi``, ``org.Hs.eg.db`` and ``EnhancedVolcano`` packages using the function ``library()``.

2. If you don't have them go ahead and install them. Some can be installed from the CRAN repository via your R console and others using Bioconductor, so just google a little and find out how to install them.

## Read data

Have a look at the ``geneCounts.txt`` file. You will notice that the columns are the different samples (Ctrl = control group and VL = samples infected with Leishmania) and every row is a different gene. So we have the expression of each gene for each sample.

**Let's load the gene counts in R**

1. Use the ``read.table()`` function and save the table in an object called _``counts``_. Note that the file is tab separated with column names in the first row. Make sure to add ``as.is`` argument.

2. Check how the data looks like using the function ``head()``

**Add the group information**

3. Read the ``Sample_info.txt``. Assign the ``Group`` column to a vector called _``condition``_. 

**and read in the data**

4. Use the ``DESeqDataSetFromMatrix()`` function to store the _``counts``_ data in an object called _``dds``_. There are several parameters you can use, but to keep it "simple", follow the example of the help pages. 

5. Explore the _``dds``_ object. You will see that this is a DESeqDataSet class where the rownames are the genes and the colnames are the samples. To access the actual data use the ``assay()`` function on the _``dds``_ object.

>**Q1. How many genes and samples do you have in your matrix?** 
## QC control

Now that we have the data in place, as a quality control step, we need to assess the overall similarity between the groups of samples. This can be done with a PCA plot or plotting the euclidean distances.

**PCA plot using DESeq**

There are two main data transformation functions within DESeq, one is the ``rlog`` (which tranforms the count data to the log2 scale) and the other is ``vst`` (which calculates the variance stabilizing transformation from the fitted dispersion-mean relation). 

1. Let's use the ``rlogTransformation()`` on the _``dds``_ object and store it in an object called _``rld``_. Feel free to use ``varianceStabilizingTransformation()`` as well, just keep track of it by naming the resulting object as _``vsd``_

2. Explore your transformed data. Use the ``assay()`` function.

3. Use the ``plotPCA()`` function on the transformed object


**Distance plot using ``pheatmap()``**

Here we will evaluate how similar or different the samples are based on the overall difference on gene expression.

1. Calculate the euclidean distance of the transformed data using the ``dist()`` function. Remember that you would need to transpose the data since we want to calculate the distance between samples rather than among genes. So we need the samples as rows rather than columns

2. Create the corresponding matrix with the ``as.matrix()`` function
 
3. Use ``pheatmap()`` to plot your distance matrix

We can prettify our plot, by adding colors according to the sample group. This is quite handy when you have a lot of samples and it is hard to see the labels (for instance).

4. The following code will define the Ctrl and VL group annotation. Don't forget to inspect the object!

```r
annotation_col<-data.frame(
     Group=condition
)
```
5. Set the rownames of the _``annotation_col``_ object to the sample names

6. And then we define the colors we want to use depending on the condition

```r
annotation_colors <- list(
     Group = c(Ctrl="cadetblue2",VL="deeppink3")
)
```

7. Now plot again your distance matrix, but now add the ``annotation_col`` and ``annotation_colors`` arguments

>**Q2. What do you conclude from the clustering, do the PCA and the heatmap reflect eachother? Are there any sample outliers?**


**_OPTIONAL_**

If you had more metadata that you would like to add as annotation to your graph, you can just add the annotation and the corresponding colors using these commands. Let's assume you have the sex of the samples:

```
Sample  Sex
Ctrl1   F
Ctrl2   M
Ctrl3   F
Ctrl4   M
Ctrl5   F
VL1     M
VL2     F
VL3     M
```
Modify the commands accordingly and plot the distance matrix. You should end up with a graph like this one:

<img src="https://github.com/bcfgothenburg/HT18/blob/master/pheatmap.JPG" width="30%" align="middle">
<br><br>
 
## Data analysis

Now we can proceed with the differential expression testing. The ``DESeq()`` function does all the hard work, it basically performs three steps:

* Compute a scaling factor for each sample to account for differences in read depth and complexity between samples
* Estimate the variance among samples
* Test for differences in expression among groups

1. Use the ``DESeq()`` function on the _*dds*_ object. If you inspect the help pages, there are several arguments that we could use. For this particular exercise it would be just enough to use the default values. 

2. Extract the results using the ``results()`` function into an object called _`res`_ and have a look.

Remember that since we are doing a lot of tests, as many tests as genes in our experiment, we need to correct our pvalues. DESeq already did this while testing for differences among our groups, so let's create a histogram of these adjusted pvalues and an MA-plot to inspect if there is any enrichment of DE genes.

3. Make a histogram using the ``hist()`` function on the ``padj`` column of the results object.

Again, you can prettify your histogram by using extra arguments. Add some color, a title, some axis names and 100 breaks. So it looks like:

<img src="https://github.com/bcfgothenburg/HT18/blob/master/histogram.JPG" width="30%" align="middle">
<br><br>

4. Create a MA-plot with the ``plotMA()`` function from DESeq. 

Every point in the graph is a gene. Genes that have a padj < 0.1 (default significance level threshold) will be seen in red. If you see any triangles in the plot, then those genes are outside the limits of the graph. Adjust the y-axis limit so you are able to see all the plotted points. 

There are genes that have very low counts across all the samples, these can't be tested for DE so they end up with an NA p-adj. Let's remove them.

5. Use the ``is.na()`` function on the ``padj`` column of the results object. This will test if the ``padj`` is NA.

Now let's remove those genes.

6. Save the indexes of genes that are not NA in an object. To do this, you can add a ``!`` _(not)_ before your ``is.na(res$padj)`` function.

7. Use this object as index to only display genes from the _``res``_ object that have a valid ``padj``. Once you are satisfied with your command line, store the result in the same _``res``_ object. If you check the number of genes you ended up with, it should be **19511**.

>**Q3. What does the histogram tell you? Looking at the MA plot, approximately what are your highest and lowest Foldchanges? How many genes with a p-adjusted value of NA did you have?**

## Results

We can now explore our data a little bit more. We can focus on genes that are significant according to some criteria: false discovery rate (FDR) or log fold change. For example, we can filter the results so that 1% are expected to be false positives (genes with no actual difference in expression).

1. Use the ``which()`` function to identify genes that meets with the following: padj < 0.01. Store the result as an object

2. Use this object as index to display the selected genes. Store the results in an object named _``res_sig``_

Let's sort our data

3. Sort your significant genes based on their fold change using the ``order()`` function. Store the results as an object

4. Use this object as index to display the ordered genes. Store the results in an object named _``res_sig_sorted``_

At this point, you can save your results into a file. You could use the ``write.table()`` function for instance.

Now let's do some plotting. The code is a little tricky, so let's do this together.

Since we want to plot the actual counts of each one of the genes for each sample. We need to somehow connect the gene names from the significant gene table (_``res_sig``_) to the transformed count data (_``rld``_). This is done by using the ``%in%`` function.

```r
rownames(assay(rld))%in%rownames(res_sig)
```
Now that we know which genes to pick in the transformed count data, we can store these info in an object and use it as index to extract the counts

```r
sel <- rownames(assay(rld))%in%rownames(res_sig)
sig2heatmap<-assay(rld)[rownames(assay(rld))%in%rownames(res_sig),]
```

Then we can calculate the difference of the counts to the mean
```r
sig2heatmap_Mean <- sig2heatmap - rowMeans(sig2heatmap)
```

Use the ``pheatmap()`` function to plot this object. Remember to use the color scheme we set at the beginning. Besides, to make it prettier try the ``show_rownames`` argument.
 
DESeq has a useful function, ``plotCounts()``, that plots the counts of individual genes across samples. Use the genes you 
found to be the most up and downregulated ones.

Another useful summary plot of the result is the volcano plot. Use the ``EnhancedVolcano()`` function to generate a volcano plot for your result. Dont forget to set your ``x``, ``y`` and ``lab``. Input is the ``res object``.


>**Q4. How many significant genes do you have? Which one of your significant genes is the most upregulated, downregulated? What conclusions do you draw from your heatmap?**


**_OPTIONAL_**

Plot the top 20 most significant genes:

* Select the top 20 genes based on adjusted pvalue
* Select the rlog transformed counts that match to those 20 genes
* Calculate the difference of the counts to the mean value
* Generate the heatmap


## Annotation

Adding different types of identifiers to our significant genes help us to use web-based tools, especially when they require a specific identifier (different to the ones we have for instance). You could do this directly at BioMart's webpage, but let's use R this time!

1. Load the ``AnnotationDbi`` and the ``org.Hs.eg.db`` packages. [Here](https://www.bioconductor.org/packages/release/bioc/vignettes/AnnotationDbi/inst/doc/IntroToAnnotationPackages.pdf) you can find useful information about how to run the tool. 

2. Annotate your data you need to use the function ``mapIds()``. The keys are your genes, the column is ``SYMBOL`` and the keytype is ``ENSEMBL``. 

## Gene Ontology 

**_OPTIONAL_**
This final part goes through a gene ontology analysis using topgo.

*Gene Ontology analysis*

The resulting gene list obtained of DE analysis can be very long and hard to interpret. In order to summarize the lists one could perform a Gene Onlogy analysis (GO). Geneontologies describes 3 different aspects:

* __Molecular function__ - A molecular process that can be carried out by the action of a single macromolecular machine, usually via direct physical interactions with other molecular entities
* __Cellular component__ -  A location, relative to cellular compartments and structures, occupied by a macromolecular machine when it carries out a molecular function
* __Biological process__ - A biological process represents a specific objective that the organism is genetically programmed to achieve

You can read more about Gene Ontologies [here](http://geneontology.org/docs/ontology-documentation/)

In this part of the practical we will use our significant gene list from the differential expression analysis to perform a gene set enrichment analysis to find affected GO terms.

1. First lets install the tool ``topGO`` , if you don't have it already remove the hash and run the ``BioCManager``, otherwise go directly to loading the package using ``library``. You might also need ``Rgraphviz``:

2. Then we generate the ``topgo`` object looking at the ontology ``biological process`` (BP). Read more in the [vingette](https://bioconductor.org/packages/release/bioc/vignettes/topGO/inst/doc/topGO.pdf)  

3. Next step is to perform the enrichment test. There are several tests to choose from, here we will use ``Kolmogorv Smirnov``. This test is used when you have manipulated data as input (P-values). KS test compares the distribution of P-values expected at random to the observed distribution of P-values. There are different methods to use in topGO, here we use the default one, ``weigth01``, which is a mixture of the methods ``elim`` (a method that goes through the hierarchy of the go terms and discards significant descendant GO-terms if it hits further up) and ``weight`` (a method that compares the significant scores to detect the most significant term in the hierarchy).

The columns of the output from the analysis are described below:
* **GO.ID** - Gene ontology ID
* **Term** - Describing the go term
* **Annotated** - How many genes does the GO term contain
* **Significant** - How many of these GO terms are significantly enriched in your list
* **Expected** - How many would you expect by chance
* **Weigth1_KS** - P-value from the KS test with the weight method

3. You can use ``showSigOfNodes`` within topgo to plot the hierarchy out to console, you can also save the hierarchy directly using ``printGraph``. Lets try that out. 

In this graph you can see the significant ``GO-Term GO:0015670 carbon dioxide transport`` in the red square at the lower part of the plot and its location in the hierarchy.

4. Repeat the same analysis focusing on the ``cellular component`` (CC). _Hint: you just need to replace ``ONT="BP"`` to ``ONT="CC"`` and when running the ``GeneTable()`` function, save it as ``res_GO_table_CC``


5. Now, do the same analysis with the final GO class ``molecular function`` (MF). _Hint: you just need to set ``ONT="MF"`` and when running the ``GeneTable()`` function, save it as ``res_GO_table_MF``

6 Finally let's merge the top 15 GO terms from each class and view it in a table using ``cbind``. 

***
### Home: [Gene expression analysis using R](https://github.com/BDC-training/HT25/wiki)
***
_Developed by Marcela Dávila, 2017._
_Revised by Malin Östensson and Sanna Abrahamsson, 2018._
_Revised by Sanna Abrahamsson 2023_