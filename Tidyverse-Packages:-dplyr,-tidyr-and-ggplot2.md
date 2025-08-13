# What is dplyr (and tidyr)

The R package dplyr contains an assortment of functions that allow users to accomplish many simple tasks that can be performed by base R, but with a syntax that some people find more intuitive. dplyr is almost like a separate programming language within R.

## Setting Up

For this portion of the workshop, we will be working with some single cell marker data from the paper [Second-Strand Synthesis-Based Massively Parallel scRNA-Seq Reveals Cellular States and Molecular Features of Human Inflammatory Skin Pathologies](https://doi.org/10.1016/j.immuni.2020.09.015). This dataset contains differential expression data for various myeloid cell sub-types compared to all other cell types in the single cell dataset used in this paper. It has already been filtered so that genes which are more uniformly expressed in the single cell dataset are not present. Data such as this is typically generated using the `FindMarkers()` function from the `Seurat` R package, for the purpose of identifying the transcriptional characteristics of clusters or cell types in the single cell dataset.  
  
Read the myeloid cell marker dataset into your R environment using the following command:
```
#read in single cell marker data
myeloid_marker_data = read.csv("materials/myeloid_markers.csv")
```

## Performing Basic Subsetting Operations 

In base R, 