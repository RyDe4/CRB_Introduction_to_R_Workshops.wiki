Differential expression analysis is the identification of genes whose expression changes significantly between experimental conditions. In this workshop we will be performing differential expression analysis on public data from the paper [SARS-CoV-2 spike protein induces the cytokine release syndrome by stimulating T cells to produce more IL-2](https://pubmed.ncbi.nlm.nih.gov/39359733/), using the control and spike protein + IL2 samples from [GSE241843](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE241843). To perform differential expression analysis we will be using the R package DESeq2. To get started, we will use the `library()` function to load DESeq2 and other necessary packages:
```
library("DESeq2")
library("AnnotationDbi")
```
Once we have loaded the necessary packages, we can read in count data using the `read.csv()` function. To see how we created the count table from the count files for individual samples, see [Making a Count Table](https://github.com/RyDe4/CRB_Introduction_to_R_Workshops/wiki/Making-a-Count-Table).
```
#read in count table
count_table = read.csv("materials/GSE241843_count_table.csv",
                       row.names = 1)
```
The `read.csv()` function takes as input the path to a csv (comma separated values) file and returns(outputs) a data frame containing the data found in the csv file. Other arguments aside from the path to a csv file can be specified in order to change how `read.csv()` converts the data in the csv file into a data frame. In this example, we use the `row.names` argument to tell the function that we want the first column of the csv file to be interpreted as row names. To see all arguments available for the `read.csv()` function, use `?read.csv`.  
  
### Filtering the Data

When performing differential expression analysis, we don't want to include genes with very few counts in our analysis as data for these genes is noisier and may produce more unreliable results. To filter out low count genes, we will remove genes that don't have at least a certain amount of counts in a certain number of samples. The number of samples that we will require meet a minimum count threshold for each gene is equal to the number of samples in the smallest experimental group we are analyzing. This way, we allow genes with moderate levels of expression in one group but 0 expression in another group to be kept. For the dataset we are analyzing, we will require that genes have at least 10 counts in at least 3 samples (there are 3 samples per group in this dataset).  
  
We will perform this filtering in the 4 steps:
1. Identify values in our count table with are greater than or equal to 10
2. Count the total number of values in each row (gene) of the count table which are greater than or equal to 10
3. Identify which rows (genes) have at least 3 columns (samples) greater than or equal to 10
4. Select only the rows which satisfy the condition in step 3.

```
#identify genes with sufficient counts to analyse
count_at_least_10 = count_table >= 10
num_samples_with_enough_counts_each_gene = rowSums(count_at_least_10)
gene_passes_filter = num_samples_with_enough_counts_each_gene >= 3
count_table_filtered = count_table[gene_passes_filter, ]
```
In the first line of code above, we convert the numeric count table into a table of logical (TRUE/FALSE) values indicating which "cells" of the count table contain values greater than or equal to 10, such that `counts_at_least_10` is data frame of the same dimensions as `count_table` but with TRUE in positions where the was a value greater than or equal to 10 in count table and FALSE otherwise.  
  
We then use the `rowSums()` function to get the total number of TRUE values (counts greater than or equal to 10) for each row (gene). The the `rowSums()` function returns the total number of TRUE values in each row of a logical values, or the sum of all numeric values in each row of numeric values. The result of this step is a vector with a length equal to the total number of rows in the count table, with values indicating the total number of samples in each row(gene) with at least 10 counts.  
  
Once we have obtained a vector with the total number of samples for each row/gene with at least 10 counts, we can convert this to a logical vector indicating which rows pass our filter by testing for values which are greater than or equal to 3, indicating that there are at least 3 samples with at least 10 counts for the row corresponding to each position in the vector. We then subset the count table using this vector to get only rows that satisfy the condition.
 
## Setting up the Metadata and Making a DESeqDataSet Object

Before performing differential expression analysis with DESeq2, we first need to create a DESeqDataSet object. This object will be the main input for DESeq2. The DESeqDataSet object will store our count data, as well as metadata about our experiment and information about the general linear model we want to fit with DESeq2. Before we create this object, we first need to create a metadata data frame to map the columns of our count table to experimental conditions and other properties:
```
#define metadata
metadata = data.frame("condition" = c("ctrl", "ctrl", "ctrl",
                                      "spike_il2", "spike_il2", "spike_il2"),
                      "donor" = c("donor_1", "donor_2", "donor_3",
                                  "donor_1", "donor_2", "donor_3"))
rownames(metadata) = colnames(count_table_filtered)
```
When defining the metadata data frame, it is very important to ensure that the each row of the metadata frame matches the corresponding column of the count table data frame. For example, the 2nd row of the count data frame must have metadata for the 2nd column of the count table data frame.  
  
Once we have created our metadata data frame(or read it from a file), we can create our DESeqDataSet object. To do this we will use the `DESeqDataSetFromMatrix()` function. The three main inputs for this function are the count table, a metadata data frame, and a design formula. The design formula is used to tell DESeq2 which columns from the metadata table should be used as variables in DESeq2's general linear model(GLM).
```
#create DESeqDataSet Object
DE_dataset = DESeqDataSetFromMatrix(countData = count_table_filtered,
                                    colData = metadata,
                                    design = ~ condition)
```
The `countData` argument is where the count table is specified, the `colData` argument is where the metadata data frame is specified, and the `design` argument is where the design formula which controls the variables which will be included in DESeq2's design formula is specified.  
  
When specifying a model/design formula in R, we always start with a `~`, which tells R that what follows is a formula. We can then specify the names of variables which will be included in the model. When specifying variable names with the `DESeqDataSetFromMatrix()` function, all variable names must be column names in the metadata data frame. In this case, we are using `condition` as the only variable in our model for simplicity, although in many cases it may be a good idea to include potential confounding variables such as donor in the formula as well. The paper [A guide to creating design matrices for gene expression experiments](https://pmc.ncbi.nlm.nih.gov/articles/PMC7873980/) provides a detailed explanation of how design formulas work in R.

## Factors in R

When creating the `DESeqDataSet` object you may have noticed the warning:

```
Warning message:
In DESeqDataSet(se, design = design, ignoreRank) :
  some variables in design formula are characters, converting to factors
```
This warning informs us that DESeq2 is assuming that `condition` is a discrete/categorical variable, which R refers to as a factor. DESeq2, as well as most statistical functions in R, assume that any character vector or character column in a data frame is meant to be a categorical variable, and that any numeric vector or data frame column is a continuous variable. We can explicitly specify that something is a categorical variable using the `factor()` function to turn it into a factor. The following code will turn the `condition` column of the `metadata` data frame into a factor:
```
metadata$condition = factor(metadata$condition)
```
If we try to create the `DESeqDataSet` object again after specifying that `condition` is a factor, we will no longer see the warning.

## Making PCA Plots

Principal Component Analysis(PCA) transforms data with a large number of dimensions into a smaller number of dimensions which capture the majority of the variation in the data, so that the data can be visualized on a scatterplot. PCA plots are useful to us since they allow us to visualize the variability between samples, and identify the main factors contributing to this variability. If we wanted to visualize our samples on a scatter plot without PCA, we would have to choose two genes to put on each axis. With PCA, we instead visualize principal components on each axis, which aggregate information from the most variable genes in the dataset.  
  
DESeq2 provides the function `plotPCA()` to create PCA plots easily. However before using this function, we must first transform our count data so that the variance of genes with high levels of expression is substantially different than the variance of genes with low levels of expression. We do this using the `varianceStabilizingTransformation()` function:
```
vst = varianceStabilizingTransformation(DE_dataset)
```
Once we have applied the variance stabilizing transformation, we can make PCA plots:
```
plotPCA(vst)
```
The resulting plot will show the values of the 1st and 2nd principal components for each sample, with points colored by condition. We can also color points by donor by changing the `intgroup` argument:
```
plotPCA(vst, intgroup = "donor")
```