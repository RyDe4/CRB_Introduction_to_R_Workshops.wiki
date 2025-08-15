## What is dplyr (and tidyr)

The R package dplyr contains an assortment of functions that allow users to accomplish many simple tasks that can be performed by base R, but with a syntax that some people find more intuitive. dplyr is almost like a separate programming language within R.

## Setting Up

First, load the R packages that we will be using:
```
library("dplyr")
library("tidyr")
library("ggplot2")
```

For this portion of the workshop, we will be working with some single cell marker data from the paper [Second-Strand Synthesis-Based Massively Parallel scRNA-Seq Reveals Cellular States and Molecular Features of Human Inflammatory Skin Pathologies](https://doi.org/10.1016/j.immuni.2020.09.015). This dataset contains differential expression data for various myeloid cell sub-types compared to all other cell types in the single cell dataset used in this paper. It has already been filtered so that genes which are more uniformly expressed in the single cell dataset are not present. Data such as this is typically generated using the `FindMarkers()` function from the `Seurat` R package, for the purpose of identifying the transcriptional characteristics of clusters or cell types in the single cell dataset.  
  
Read the myeloid cell marker dataset into your R environment using the following command (Note: the path to the csv file may be different if you are working on your personal computer):
```
#read in single cell marker data
myeloid_marker_data = read.csv("materials/myeloid_markers.csv")
```
You can inspect the myeloid marker data that you have just read in to your environment by clicking on myeloid_marker_data in the Environment pane, or by typing `myeloid_marker_data` and hitting enter. You can also list the column names of this data frame using `colnames(myeloid_marker_data)`. The meaning of the columns is as follows:
* `p_val`: An uncorrected p-value indicating the significance of the difference in expression of `gene` between `cluster` and all other cells in the dataset.
* `avg_logFC`: The average log fold change of `gene` between `cluster` and all other clusters in the dataset. Log fold change is typically the log base 2 of the ratio of the abundance of gene in 1 condition vs another condition ie log2(count in condition 1/count in condition 2). The log base 2 fold change is 1 when the abundance of a gene has doubled between condition 1 and condition 2.
* `pct.1`: The percentage of cells in `cluster` which express `gene`.
* `pct.2`: The percentage of cells in all clusters other than `cluster` which express `gene`.
* `p_val_adj`: A p-value which has been corrected for multiple testing indicating the significance of the difference in expression of `gene` between `cluster` and all other clusters in the dataset.
* `cluster`: A myeloid cell type present in the single cell RNA-seq dataset.
* `gene`: A gene name.

## Performing Basic Subsetting Operations with dplyr

We have previously learned how to subset data frames in base R using the square bracket syntax. dplyr provides alternative ways to subset data frames which uses functions. The code below provides an example of selecting rows from `myeloid_marker_data` by number using base R, as well as with dplyr:
```
#select a row by number using base R
myeloid_marker_data[3, ]
#select a row by number using the slice function from dplyr
slice(myeloid_marker_data, 3)
#select multiple rows using base R
myeloid_marker_data[c(3, 5), ]
#select multiple rows using the slice function from dplyr
slice(myeloid_marker_data, c(3, 5))
```

In dplyr, the `slice` function can be used to select rows. We can select columns using the `select()` function as shown below:
```
#selecting a column by number in base R
myeloid_marker_data[, 7]
#selecting a column by number using the select function from dplyr
select(myeloid_marker_data, 7)
#selecting multiple columns by name in base R
myeloid_marker_data[ ,c("gene", "avg_logFC")]
#selecting multiple columns by name using the select function from dplyr
select(myeloid_marker_data, gene, avg_logFC)
``` 

We can filter rows of data frames based on logical conditions using the `filter()` function from dplyr:
```
#get only mast cell rows using base R
mast_cell_marker_data = myeloid_marker_data[myeloid_marker_data$cluster == "Mast", ]
#get only mast cell data using filter() from dplyr
mast_cell_marker_data = filter(myeloid_marker_data, cluster == "Mast")

#get only KIT gene rows using base R
KIT_data = myeloid_marker_data[myeloid_marker_data$gene == "KIT", ]
#get only data for the KIT gene using filter() from dplyr
KIT_data = filter(myeloid_marker_data, gene == "KIT)
```

Remember, `=` is used to assign values to a name, variable, or argument, whereas `==` is used to test equality.

## Making a Simple Barplot using ggplot2

Using the `KIT_data` data frame we created in the previous section, lets make a barplot showing the percentage of cells of each type which express KIT. But first, lets rename the `pct.1` column and `pct.2` column to more interpretative names:
```
#rename columns using the dplyr rename function
KIT_data = rename(KIT_data, in_cluster_expressing = pct.1, out_of_cluster_expressing = pct.2)
```

Now, we will make a bar plot showing the percentage of cells of each type which express KIT using ggplot2:
```
#create a bar plot showing the percentage of each cell type expressing KIT
ggplot(KIT_data, aes(x = cluster, y = in_cluster_expressing)) +
  geom_col()
```
When creating plots with ggplot2, we always start out using the `ggplot()` function. The two main inputs (arguments) for the `ggplot()` function are the data frame containing the data to plot, and a mapping which associates data frame columns with elements of the plot. We usually define the mapping with the `aes()` function. The `aes()` function lets us associate data frame columns with axes, colors, plot element sizes, and more.  
  
After the `ggplot()` function, we use the `+` sign to add visual elements to our plot(or modify existing elements). The `geom_col()` function adds bar plot style bars to the plot, with the height of the bars reflecting values in the data. 
  
Now, lets make the bars of the bar plot different colors:
```
#make the columns different colors
ggplot(KIT_data, aes(x = cluster, y = in_cluster_expressing, fill = cluster)) +
  geom_col()
```
The `fill` argument for the `aes()` function controls the color of the interior of the bars being plotted, where as the `color` argument controls the color of the outline of the bars.  
  
If we want to change the axis labels, we can do so as follows:
```
#change the axis labels
ggplot(KIT_data, aes(x = cluster, y = in_cluster_expressing, fill = cluster)) +
  geom_col() +
  xlab("Cell Type") +
  ylab("Fraction Cells Expressing KIT")
```

If we want to change the legend label, we can use the `labs()` function. Since the legend is showing the fill currently, we will set the `fill` argument of `labs()` to be equal to the new legend title:
```
#Change the Legend Labels
ggplot(KIT_data, aes(x = cluster, y = in_cluster_expressing, fill = cluster)) +
  geom_col() +
  xlab("Cell Type") +
  ylab("Fraction Cells Expressing KIT") +
  labs(fill = "Cell Type")
```
If we want to add a title to our plot, we can do this using the `ggtitle()` function:
```
#Add a title
ggplot(KIT_data, aes(x = cluster, y = in_cluster_expressing, fill = cluster)) +
  geom_col() +
  xlab("Cell Type") +
  ylab("Fraction Cells Expressing KIT") +
  labs(fill = "Cell Type") +
  ggtitle("Percent Cells in each Cluster Expressing KIT")
```

## Exercise 1

Try modifying the bar plot we just created so that the color of the bars shows the average logFC in KIT expression between the selected cluster and other clusters(hint: this value is in the avg_logFC column). Don't forget to change the legend title!

## Using Themes to Fine Tune The Visual Appearance of Plots

If we want to fine tune the visual details of our plot, such as the color of the plot background or the positioning of text, we can use themes. We can either use pre-made themes, or we can create custom themes. Pre-made themes have their own function which can be added to our plot as follows:

```
ggplot(KIT_data, aes(x = cluster, y = in_cluster_expressing, fill = cluster)) +
  geom_col() +
  xlab("Cell Type") +
  ylab("Fraction Cells Expressing KIT") +
  labs(fill = "Cell Type") +
  ggtitle("Percent Cells in each Cluster Expressing KIT") +
  theme_minimal()
```

The above code changes the theme to the minimal theme. The next code block changes the theme to the bw theme:

```
ggplot(KIT_data, aes(x = cluster, y = in_cluster_expressing, fill = cluster)) +
  geom_col() +
  xlab("Cell Type") +
  ylab("Fraction Cells Expressing KIT") +
  labs(fill = "Cell Type") +
  ggtitle("Percent Cells in each Cluster Expressing KIT") +
  theme_bw()
```

If we want to customize specific visual details without using a whole preset theme, we can use the `theme()` function:
```
ggplot(KIT_data, aes(x = cluster, y = in_cluster_expressing, fill = cluster)) +
  geom_col() +
  xlab("Cell Type") +
  ylab("Fraction Cells Expressing KIT") +
  labs(fill = "Cell Type") +
  ggtitle("Percent Cells in each Cluster Expressing KIT") +
  theme(plot.title = element_text(hjust = 0.5),
        axis.text.x = element_text(angle = 45, vjust = 0.5))
```
In the above code, we use the theme function to change the justification of the title and the positioning of the x-axis labels.


## Computing New Data Frame Columns with mutate()

Previously, we plotted the percentage of cells in each cluster which expressed KIT. But what if we wanted to plot the difference in the percentage of cells that express KIT in the selected cluster, and the percentage of cells in the entire dataset which express KIT? To do this, we need to create a new column for the `KIT_data` data frame containing the difference between the `in_cluster_expressing` column and the `out_of_cluster_expressing` columns. We can accomplish this with the `mutate()` function:

```
#add diff_pct_expressing column to the KIT_data data frame
KIT_data = mutate(KIT_data, diff_pct_expressing = in_cluster_expressing - out_of_cluster_expressing)
```
Now, we can make a bar plot using the new column we just created:
```
#make barplot of diff_pct_expressing
ggplot(KIT_data, aes(x = cluster, y = diff_pct_expressing, fill = cluster)) +
  geom_col() +
  xlab("Cell Type") +
  labs(fill = "Cell Type")
```

## The %>% (Pipe) Operator

To create the `KIT_data` data frame that we have currently, we first subset the `myeloid_marker_data` data frame using `filter()` to only contain data for the KIT gene, then we renamed some of the columns, and then we created a new column for the KIT data frame using `mutate()`. We did this using multiple lines of code:
```
KIT_data = filter(myeloid_marker_data, gene == "KIT)
KIT_data = rename(KIT_data, in_cluster_expressing = pct.1, out_of_cluster_expressing = pct.2)
KIT_data = mutate(KIT_data, diff_pct_expressing = in_cluster_expressing - out_of_cluster_expressing)
```

If we want to combine all of these operations into a single step, we can do this using the `%>%` operator to pass the output from from function as the main input the the next function:
```
KIT_data = myeloid_marker_data %>% 
           filter(gene == "KIT") %>%
           rename(in_cluster_expressing = pct.1, out_of_cluster_expressing = pct.2) %>% 
           mutate(diff_pct_expressing = in_cluster_expressing - out_of_cluster_expressing)
```
We don't have to specify the input data frame to functions when using the `%>%` operator because the output of whatever came before the `%>%` is assumed to be the main input of the function that comes after.

## Performing Computations on Groups of Rows using group_by() and summarize()

If we want to perform computation on groups of rows we can use the `group_by()` function. We can combine the `group_by()` function with the `summarise()` function to compute the average p-value for each cluster as follows:
```
#compute the average p-value per cluster(not a very interesting or meaningful metric for this dataset)
myeloid_marker_data %>%
group_by(cluster) %>%
summarise(mean_p_val = mean(p_val))
```

If we want to count the number of rows in the data frame for each cluster, we can use the `n()` function within the `summarise()` function to do this:
```
myeloid_marker_data %>%
group_by(cluster) %>%
summarise(num_markers_per_cluster = n())
```
This will count the number of "markers" are present in `myeloid_marker_data` for each cell type. It appears that the myeloid marker data file was filtered previously to only include gene X cluster combinations where the absolute value of the log fold change was greater than 0.25. This means that there will be markers in the data frame that are not statistically significant, and also negative markers with significantly lower expression in the cluster of interest than in the rest of the dataset.

## Exercise 2 

Count the number of markers **for each cluster** in the data frame that have a p_val_adj < 0.05 and(&) avg_logFC > 0.25 (significant positive markers), and save the result in your environment as `cluster_marker_count`.

## geom_col() vs geom_bar()

If we want to make a bar plot of the number of markers in each cluster, we can do so using `ggplot()` with `geom_col()` with the output of the previous excercise:
```
#make a bar plot of the number of markers per cluster
ggplot(cluster_marker_count, aes(x = cluster, y = num_markers_per_cluster)) +
  geom_col()
``` 

We can also make a similar bar plot with data that hasn't yet been summarized to count the number of markers per cluster by using `geom_bar()` instead of `geom_col()`:
```
#make a new version of the myeloid marker data which is filtered more strictly
myeloid_markers_extra_filters = myeloid_marker_data %>%
                                filter(p_val_adj < 0.05 & avg_logFC > 0.25)
#make bar plot of number of markers per cluster
ggplot(myeloid_markers_extra_filters, aes(x = cluster)) +
  geom_bar()
```

`geom_bar()` will automatically count the number of occurrences of values for the x aesthetic, and will use those counts to determine the the height of the bars, instead of using the y aesthetic for bar heights like `geom_col()` would. 

## Make Dot Plot of Key Myeloid Cell Markers

If we want to make a plot that isn't a bar plot with ggplot2, there are various other geom functions available in ggplot2 available to make boxplots, violin plots, scatter plots and more. In this example, we will use `geom_point()` to make a dot plot showing the expression levels of multiple genes across the myeloid cell type clusters. While `geom_point()` is usually used with continuous x and y aesthetics to make scatterplot type plots, here we will use it with discrete x and y axis data.
```
#make list of marker genes
marker_genes_to_plot = c("CD207",
                         "IL8",
                         "TPSAB1",
                         "LYZ",
                         "CPA3",
                         "KIT")
#filter the myeloid marker data to only contain the marker genes we are interested in
myeloid_select_markers_data = filter(myeloid_marker_data, gene %in% marker_genes_to_plot)
#use ggplot to plot the expression of the selected marker genes in each cluster
ggplot(myeloid_select_markers_data, aes(x = cluster, y = gene, size = pct.1, color = avg_logFC)) +
  geom_point() +
  xlab("Cell Type") +
  ylab("Gene") +
  scale_color_gradient(low = "dodgerblue", high = "red3")
```

First, we define a vector containing the names of genes we are interested in. Then, filter our marker dataset to only the selected genes, using the `%in%` operator. The `%in%` operator tests if values on the left side of the operator are in the vector on the right side of the operator.

Once we have selected data for our genes of interest, we can then plot the data with ggplot. We set the x aesthetic to cluster and the y aesthetic to gene to create a gene X cluster grid of points. We use the size aesthetic to change the size of the points based on the percentage of cells in each cluster express the selected genes. We use the color aesthetic to change the color of the points based on the average log 2 fold change for each gene between each cluster and other cells in the data set. Note that when using `geom_point()` we use the `color` aesthetic to set the color of the points, whereas when using `geom_col()` we used `fill` to set the color of the points.

## Exercise 3

Modify the legend titles for the dot plot from the previous section to read "Fraction Cells Expressing" and "log 2 Fold Change".

## Making a Volcano Plot/Scatterplots

We have seen previously how to make bar plots, in this section we will learn how to use ggplot2 to make scatterplot style plots. More specifically, we will plotting data from the `mast_cell_marker_data` data frame we created earlier to make a volcano plot. Volcano plots show the log base 2 fold change of genes between two conditions on the x axis, and a negative logged p-value on the y axis. In the case of our dataset, the x axis will be the `avg_logFC` column of the `mast_cell_marker_data` data frame which is the equal to log2(mean counts for gene in cluster/mean counts of gene outside of cluster). A value of 1 for `avg_logFC` would indicate a doubling in expression of `gene` within `cluster` when compared to all cells not in `cluster`. A value of -1 for `avg_logFC` would indicate a halving of expression of `gene` in cluster compared to all cells not in `cluster`. The y axis of our volcano plot will be `-1*log10(p_val_adj)` (An asterix is used for multiplication in R). This transformation of the `p_val_adj` column will lead to more significant genes appearing higher up the y axis.
```
#make volcano plot for mast cells
ggplot(data = mast_cell_marker_data, mapping = aes(x = avg_logFC, y = -1*log(p_val_adj))) +
  geom_point()
```

This plot doesn't look quite as nice as a volcano plot for a bulk RNA-seq dataset would, since genes with low logFC have been filtered out already and there are many genes with very small adjusted p-values, stretching the y-axis.  
  
In its current state, our volcano plot isn't very informative. We could make it more informative by adding labels for gene names. We will do this by adding the label aesthetic within the `aes()` function and using `geom_text()` rather than `geom_point()`:
```
#add labels for gene names
ggplot(data = mast_cell_marker_data, mapping = aes(x = avg_logFC, y = -1*log(p_val_adj), label = gene)) +
  geom_text()
```

This produces a plot which illegible, since there are too many genes to label without the labels overlapping. If we choose a small selection of genes to label, we may be able to make a plot that is more legible. We can do this with the following code:
```
#define vector of genes to label
genes_to_label = c("IDO1",
                   "STAT1",
                   "HCAR3")
#add a label column to the mast_cell_marker_data data frame
mast_cell_marker_data = mutate(mast_cell_marker_data, 
                               label = ifelse(mast_cell_marker_data$gene %in% genes_to_label, mast_cell_marker_data$gene, NA))
#add labels to the volcano plot
ggplot(data = mast_cell_marker_data, mapping = aes(x = avg_logFC, y = -1*log(p_val_adj), label = label)) +
  geom_point() +
  geom_label()
```

Our volcano plot could still use with some more changes to make it more interpretable. We will continue improving this volcano plot in later workshops when we learn to analyze bulk RNA-seq data.