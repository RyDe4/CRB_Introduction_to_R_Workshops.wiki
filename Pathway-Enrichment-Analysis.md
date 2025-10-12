## What is Pathway Enrichment Analysis:

While differential expression analysis identifies what genes change between conditions in our RNA-seq experiment, we may also be interested in what cellular processes and pathways (sometimes called gene sets) are up or down regulated between conditions on the pathway level. There are two commonly used approaches for evaluating this:

1. Check which pathways are enriched among genes which meet some significance or logFC threshold.
2. Rank the genes based on some criteria such as logFC and identify any pathways which are significantly enriched at the top or bottom of the list.

In the first method the hypergeometric test is often used to evaluate which genes are enriched in a list of significant genes compared to all genes expressed in the sample. Often, the to lists of significant genes are assembled, one for upregulated and one for downregulated genes. For this approach, it is important to use the set of all **expressed** genes as the population of all genes(sometimes called the background), not every known gene. If every known gene is used as the background, pathways related to the cell type the experiment was performed in will often falsely appear to be enriched.  
  
In the second method, genes are ordered by some criteria such as logFC, so that gene with a large positive logFC will appear at the top of the ordered list, and genes with a large negative logFC will appear at the bottom of the list. Pathways with genes concentrated at towards the top or bottom of the list are considered to be  significantly enriched. 

## Pathway Data Sources

In order to get a set of pathways to test for enrichment, we can can use one of the many publicly available pathway/gene set databases. Popular databases include GO, KEGG, Reactome, and others. The [MSigDB](https://www.gsea-msigdb.org/gsea/msigdb) database contains an aggregation of pathway data from many sources and data from this database can be downloaded in [GMT format](https://docs.gsea-msigdb.org/#GSEA/Data_Formats/#gmt-gene-matrix-transposed-file-format-gmt). The `msigdbr` R package can also be used to interact with this database.

## Running Threshold based Pathway Enrichment Analysis

Pathway enrichment analysis can be done in R, however it is easiest to perform pathway enrichment analysis using web browser based tools such as [gprofiler2](https://biit.cs.ut.ee/gprofiler/gost). This website allows us to perform a thresholded enrichment analysis using pathways from multiple databases. Prior to using this web tool, we will need to create our lists of enriched genes, as well as our list of background genes. We can get ensembl ids of up and down regulated genes with the following code: 
```
#get only gene ids for genes upregulated in the spike protein + IL-2 treated condition
upregulated_gene_ids = condition_results_with_names$ensembl_gene_id[condition_results_with_names$padj < 0.05 & condition_results_with_names$log2FoldChange > 0]
#get only genes ids for genes downregulated in the spike protein + IL-2 treated condition
downregulated_gene_ids = condition_results_with_names$ensembl_gene_id[condition_results_with_names$padj < 0.05 & condition_results_with_names$log2FoldChange < 0]
```

Once the lists of upregulated and downregulated genes have been obtained, as well as the background list(all genes passing filtering), we can paste the lists into the web tool and run our enrichment analysis. `gprofiler2` is also available as an R package if you prefer to run the analysis within R.

## Running Rank Based Enrichment Analysis

The most popular tool for running rank based pathway enrichment analysis is GSEA/fgsea. GSEA is available as a [desktop application](https://www.gsea-msigdb.org/gsea/index.jsp), and a similar method can be found in the R package `fgsea`. For this workshop, we will show an example of how to use `fgsea`. Before running `fgsea`, we must create an ordered vector of logFCs (or some other ranking metric), with the names of the vector elements cooresponding to gene names or ids:
```
#arrange the results data frame from high to low logFC
condition_results_logFC_sorted = condition_results_with_names[order(condition_results_with_names$log2FoldChange, decreasing = TRUE), ]
#extract the log2FoldChange column
logFCs_ranked = condition_results_logFC_sorted$log2FoldChange
#add the gene ids as names for the logFCs_ranked vector
names(logFCs_ranked) = condition_results_logFC_sorted$ensembl_gene_id
```
We can load pathways to use with `fgsea` using the `msigdbr` package:
```
#get reactome pathways with msigdbr
msigdbr_collections()
pathways_reactome_table <- msigdbr(db_species = "HS", collection = "C2", subcollection = "CP:REACTOME")
pathways_reactome <- split(as.character(pathways_reactome_table$ensembl_gene), pathways_reactome_table$gs_name)
```
Once we have our ranked list and pathways, we can run fgsea:
```
#run fgsea
fgsea_res = fgsea(pathways = pathways_reactome_table, stats = logFCs_ranked)
```

### Alternative Ranking Methods

Ranking genes by logFC does not account for the variability of the expression data for each gene, and in some cases a gene may have a large logFC just because a single sample has an unusually high or low count. Alternative ranking methods exist which are implemented in the `lfcShrink()` function in DESeq2 which attempt to provide a less noisy estimation of logFC.
