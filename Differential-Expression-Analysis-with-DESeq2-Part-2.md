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
3. Fit the GLM and perform statistical tests using `nbinomWaldTest()` or `nbinomLRT()`

See the slides for more information on the Normalization method performed in step 1. 