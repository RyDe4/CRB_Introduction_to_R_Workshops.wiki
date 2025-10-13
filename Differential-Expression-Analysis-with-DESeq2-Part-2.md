## Performing Differential Analysis and Extracting the Results

```
#create DESeqDataSet Object
DE_dataset = DESeqDataSetFromMatrix(countData = count_table_filtered,
                                    colData = metadata,
                                    design = ~ condition + donor)
```
After creating our DESeqDataSet object using the code above, we can perform differential expression analysis using a single function:
```
#run the differential expression analysis
DE_dataset = DESeq(DE_dataset)
```
Internally, this function performs differential expression analysis in three steps:
1. Estimates size factors (for normalization) using the median of ratios method as implemented in`estimateSizeFactors()` function.
2. Estimates the dispersion parameter using the `estimateDispersions()` function.
3. Fits the GLM and performs statistical tests using `nbinomWaldTest()` or `nbinomLRT()`

See the slides for more information on the Normalization method performed in step 1.  
  
We can use the `results()` function to extract the results of the differential expression analysis from the DESeqDataSet object after using the `DESeq()` function. We can use the contrast argument to specify which term from our design formula we want the results for(condition or donor) in this case, as well as the direction of the comparison.
```
#get the results for the spike protein + IL2 vs control comparison
condition_results = results(DE_dataset, 
                            contrast = c("condition","spike_il2", "ctrl"),
                            independentFiltering = FALSE)
```

## Mapping the the Ensembl gene ids to Gene Names/Symbols

The results table that DESeq2 gives us uses ensembl gene ids as gene identifiers, since this is what was used in the count table that we used when creating the DESeqDataSet object. To convert the ensembl gene ids into gene names, we can use the `biomaRt` R package. The biomaRt R package allows us to connect to the ensembl gene annotation database and download the data in data frames in R. In order to convert our ensembl gene ids to gene names, we will use biomaRt to create a data frame containing the ensembl ids as well as the gene names/symbols and use this table to map ensembl ids to gene names.
  
The first step of getting a data frame with ensembl gene ids and gene names is to connect to an ensembl database using the `useEnsembl()` function:
```
#connect to ensembl specifying v114 (gencode v48) annotation
ensembl_114 = useEnsembl(biomart = "genes", 
                         dataset = "hsapiens_gene_ensembl",
                         version = 114)
```
We specify that we want to use data from ensembl version 114 since our count data was generated using annotation from Gencode v48/Ensembl 114.  
  
Next, we retrieve specific attributes from the database and put these attributes in a data frame: 
```
#get a data frame mapping ensembl gene ids to HGNC symbols (gene names)
gene_id_table = getBM(mart = ensembl_114,
                      attributes = c("ensembl_gene_id", "hgnc_symbol"))
#remove duplicates for very rare cases an ensembl id maps to multiple symbols
gene_id_table = gene_id_table[!duplicated(gene_id_table$ensembl_gene_id), ]
```
Here, we are getting the `ensembl_gene_id` and `hgnc_symbol` attributes from the database. The `hgnc_symbol` attribute cooresponds to the human gene name/symbol, so for other species the attribute for the gene name will be different, often it is `external_gene_name` or `mgi_symbol` for mice.  
  
Before we attempt to map the gene names from the data frame we got from biomaRt to the gene ids in our results table, we must make sure that the gene ids are in the exact same format. The gene ids in our results table currently have ENSG followed by 11 digits, then a dot and number, whereas the gene ids we got from biomaRt don't have the dot and number at the end. The dot and number represent the version of the gene model for that gene. The code below will remove the gene version number from the ensembl ids in the DESeq2 results:
```
#remove gene version from ensembl id in results table
rownames(condition_results) = gsub("\\.[0-9]{1,3}", "", rownames(condition_results))
```
In the code above, we use the `gsub()` function to replace portions of the the gene ids strings in the results table (the rownames) which match a certain pattern with the empty string (""). To learn more about pattern matching and regular expressions, see [Regex 101](https://www.regular-expressions.info/tutorial.html) and `?gsub`.  
  
After getting a data frame mapping ensembl ids to gene names from biomaRt and reformatting the ensembl ids in our results table, we can use the `merge()` function to add the gene names to our results table:
```
#add HGNC symbol to our results table
condition_results_with_names = merge(gene_id_table, as.data.frame(condition_results), all.y = TRUE, by.x = "ensembl_gene_id", by.y = "row.names")
```
The merge function combines two data frames, matching rows based on the values of the `by.x` column and the `by.y` column. We have to use the `as.data.frame` function to convert the DESeq2 results to be data.frame, since technically the output from the `results()` function is a `DESeqResults` object. Setting the `all.y` argument to TRUE ensures that all genes in `condition_results` are kept in the result even if there is a gene id in `condition_results`  which isn't in `gene_id_table` (this shouldn't happen, but we use the `all.y` argument here anyway to demonstrate its use).  
  
Once we have added gene names to the results, we can output the results as a csv file with the `write.csv()` function:
```
#save the results to a file
write.csv(condition_results_with_names, "ctrl_vs_spike_IL2_DE_results.csv", row.names = FALSE)
```