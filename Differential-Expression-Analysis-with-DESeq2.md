Differential expression analysis is the identification of genes whose expression changes significantly between experimental conditions. In this workshop we will be performing differential expression analysis on public data from the paper [SARS-CoV-2 spike protein induces the cytokine release syndrome by stimulating T cells to produce more IL-2](https://pubmed.ncbi.nlm.nih.gov/39359733/), using the control and spike protein + IL2 samples from [GSE241843](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE241843). To perform differential expression analysis we will be using the R package DESeq2. To get started, we will use the `library()` function to load DESeq2 and other necessary packages:
```
library("DESeq2")
library("AnnotationDbi")
```