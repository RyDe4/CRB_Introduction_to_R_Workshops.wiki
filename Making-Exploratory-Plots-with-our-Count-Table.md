# Making Heatmaps

Now that we have created a count table, we can start making some exploratory plots for our data. The code below filters out low count genes, normalizes the data, and then creates a heatmap for all genes which pass the filter, as well as a select few genes of interest:

```
library("pheatmap")


#filter out genes with low expression
count_table_filtered <- count_table[rowMeans(count_table) >= 20, ]

#normalize the data in the count matrix to log CPMs
log_cpm_filtered_table <- edgeR::cpm(count_table_filtered,
                                     log = TRUE)

#make a heatmap of all genes
pheatmap(log_cpm_filtered_table,
         scale = "row",
         show_rownames = FALSE,
         treeheight_row = 0, 
         treeheight_col = 0,
         fontsize = 8)

#define a list of specific genes we are interested in (these genes are all from the NF-kB pathway)
genes_of_interest <- c("ENSG00000232810.5",
                       "ENSG00000136244.12",
                       "ENSG00000109320.14",
                       "ENSG00000125538.12",
                       "ENSG00000169429.13",
                       "ENSG00000101017.15")
names(genes_of_interest) <- c("TNF",
                              "IL6",
                              "NFKB1",
                              "IL1B",
                              "IL8",
                              "CD40")

#get a data frame with log CPM counts for only the genes of interest
log_cpm_select_genes <- log_cpm_filtered_table[genes_of_interest, ]
rownames(log_cpm_select_genes) <- names(genes_of_interest)

#make a heatmap of only the genes of interest
pheatmap(log_cpm_select_genes,
         scale = "row",
         cluster_rows = FALSE,
         treeheight_row = 0, 
         treeheight_col = 0,
         fontsize = 10)
```
# Code Breakdown

## Using Code From a Package

R packages allow us to use functions not available in the base R installation. In order to be able to use functions from a package, we must first either load the package using the `library()` function, or use the `<package name>::<function name>()` syntax to explicitly tell R what package the function is from.

## Filtering the Count Table

Before visualizing or analyzing RNA-seq data, it is often a good idea to remove genes with low numbers of counts. In this example, we do this by selecting only the rows (genes) with a mean count greater than or equal to 20. The `rowMeans()` function takes as input a data frame or matrix and returns a vector containing the mean value for each row of the input. We then use the `>=` operator to check which row means(gene averages) are greater than 20. Filtering genes based on their average expression across all samples isn't necessarily the best or only way to filter out genes with low expression, but it will be adequate for this demonstration.  

## Normalizing the Data

For visualization, we will normalize our count data using the log counts-per-million (CPM) method. This method first performs total count normalization by dividing the counts by the total number of counts in each sample and then multiplying the result by a million. The log base 2 function is then applied to the result.  
  
To perform this normalization method on our dataset, we use the `cpm()` function from edgeR. To tell R that we want to use a function from the edgeR package, we use put the name of the package followed by two colons before the name of the function. We could also have put `library("edgeR")` in out script to allow us to use functions from the edgeR package without telling R the package these functions come from each time.

## Making a Heatmap of all Genes with Substantial Expression

To make a heatmap of our count matrix, we use the `pheatmap()` function from the pheatmap package. This function takes as input a data frame or matrix (and optionally other input) and plots a heatmap based on the values in the data frame or matrix. By default, it clusters the rows and the columns, so that similar rows and columns are grouped together in the output. See `?pheatmap` for more information on options for this function.

## Making a Heatmap for Specific Genes

Since it is hard to interpret a heatmap of thousands of genes, it can sometimes be useful to make heatmap of only a select few genes of interest. In this example, we create a vector listing interesting genes and then create a subset of our count table containing only those genes, by using the list of genes as a list of row names to select from the full count table. We then use the `pheatmap()` function with the smaller table of interesting genes to make a heatmap of only those genes.