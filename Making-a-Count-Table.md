# Reading Count Files and Making a Count Matrix

Below is some code for reformatting counts(the number of reads or read pairs mapping to each gene) from an RNA-seq experiment into a single table with genes as rows and samples as columns, starting from separate files containing data for each sample. There are many ways to accomplish the same task in R, so the code shown below isn't the only(or necessarily the most efficient) way to create a count table from the given set of input files, but it will get us started and introduce us to some key R concepts and functions.

```
#read in the counts for the donor 1 control sample
donor_1_ctrl_count_data = read.table("materials/star_count_files_folder/D1_PMBC_CTRL_trimmed_ReadsPerGene.out.tab",
                                     sep = "\t",
                                     skip = 4,
                                     col.names = c("gene_id", "unstranded", "forward_stranded", "reverse_stranded"))
#read in the counts for the donor 2 control sample
donor_2_ctrl_count_data = read.table("materials/star_count_files_folder/D2_PMBC_CTRL_trimmed_ReadsPerGene.out.tab",
                                     skip = 4,
                                     sep = "\t",
                                     col.names = c("gene_id", "unstranded", "forward_stranded", "reverse_stranded"))
#read in the counts for the donor 2 control sample
donor_3_ctrl_count_data = read.table("materials/star_count_files_folder/D3_PMBC_CTRL_trimmed_ReadsPerGene.out.tab",
                                     skip = 4,
                                     sep = "\t",
                                     col.names = c("gene_id", "unstranded", "forward_stranded", "reverse_stranded"))
#read in the counts for the donor 1 spike protein + IL-2 treated sample
donor_1_spike_il2_count_data = read.table("materials/star_count_files_folder/D1_PMBC_spike_il2_trimmed_ReadsPerGene.out.tab",
                                          skip = 4,
                                          sep = "\t",
                                          col.names = c("gene_id", "unstranded", "forward_stranded", "reverse_stranded"))
#read in the counts for the donor 2 spike protein + IL-2 treated sample
donor_2_spike_il2_count_data = read.table("materials/star_count_files_folder/D2_PMBC_spike_il2_trimmed_ReadsPerGene.out.tab",
                                          skip = 4,
                                          sep = "\t",
                                          col.names = c("gene_id", "unstranded", "forward_stranded", "reverse_stranded"))
#read in the counts for the donor 3 spike protein + IL-2 treated sample
donor_3_spike_il2_count_data = read.table("materials/star_count_files_folder/D3_PMBC_spike_il2_trimmed_ReadsPerGene.out.tab",
                                          skip = 4,
                                          sep = "\t",
                                          col.names = c("gene_id", "unstranded", "forward_stranded", "reverse_stranded"))

#check the dimensions of the data frames we have just created
dim(donor_1_ctrl_count_data)
dim(donor_2_ctrl_count_data)
dim(donor_3_ctrl_count_data)
dim(donor_1_spike_il2_count_data)
dim(donor_2_spike_il2_count_data)
dim(donor_3_spike_il2_count_data)

#check that the gene ids appear in the same order in each file
stopifnot(all(donor_1_ctrl_count_data$gene_id == donor_2_ctrl_count_data$gene_id))
stopifnot(all(donor_2_ctrl_count_data$gene_id == donor_3_ctrl_count_data$gene_id))
stopifnot(all(donor_3_ctrl_count_data$gene_id == donor_1_spike_il2_count_data$gene_id))
stopifnot(all(donor_1_spike_il2_count_data$gene_id == donor_2_spike_il2_count_data$gene_id))
stopifnot(all(donor_2_spike_il2_count_data$gene_id == donor_3_spike_il2_count_data$gene_id))

#get a vector of gene ids and unstranded counts for each sample
gene_ids = donor_1_ctrl_count_data$gene_id 
donor_1_ctrl_unstranded_counts = donor_1_ctrl_count_data$unstranded
donor_2_ctrl_unstranded_counts = donor_2_ctrl_count_data$unstranded
donor_3_ctrl_unstranded_counts = donor_3_ctrl_count_data$unstranded
donor_1_spike_il2_unstranded_counts = donor_1_spike_il2_count_data$unstranded
donor_2_spike_il2_unstranded_counts = donor_2_spike_il2_count_data$unstranded
donor_3_spike_il2_unstranded_counts = donor_3_spike_il2_count_data$unstranded

#make data frame with counts for the control and the spike IL2 samples
count_table = data.frame("donor_1_ctrl" = donor_1_ctrl_unstranded_counts,
                         "donor_2_ctrl" = donor_2_ctrl_unstranded_counts,
                         "donor_3_ctrl" = donor_3_ctrl_unstranded_counts,
                         "donor_1_spike_il2" = donor_1_spike_il2_unstranded_counts,
                         "donor_2_spike_il2" = donor_2_spike_il2_unstranded_counts,
                         "donor_3_spike_il2" = donor_3_spike_il2_unstranded_counts)
rownames(count_table) = gene_ids

write.csv(count_table,
          "GSE241843_count_table.csv")
```
## Code Breakdown Part 1: Reading the Files

In the first section of the code shown above for generating a count table, we read in some files containing counts for different samples. You can inspect the files that we are reading by going to the "Files" pane of RStudio, navigating to one of the files, and clicking on it.  
  
Looking at the files, we can see that there are 4 columns, separated by white-space. Most of the values in the first column are a series of letters and numbers starting with "ENSG". The values in the other column are numeric. The first column contains gene IDs, and the other columns contain counts for that gene with different settings of the strandedness parameter of htseq-count (the algorithm used to generate the counts). The only exception to this is the first 4 rows, which contain information about reads which didn't get counted towards genes for various reasons. We don't want to include these 4 rows when we read the data into R.  
  
The nature of the files we are reading will inform our approach when reading them into R. We will read these count files using the `read.table` function, which can be used to read files with a fixed number of columns separated by a fixed character. To learn more about the read.table function, we can type `?read.table` into the R console.

### Questions

Using the help page for the read.table function that you accessed using `?read.table`, consider the following questions:  
1. What does the `sep` argument do?
2. What argument tells `read.table` to skip a fixed number of lines before reading data from the file?
3. What kind of object is returned by the `read.table` function (the value)?
4. How do we set the column names for the data frame that will be created from the file we are reading in?

## Code Breakdown Part 2: Inspecting the Data and Checking Assumptions

If we want to view the data that we just read in, we can simply type the name of the data frame where we stored the data from the files into the console and press enter. We can also click on the name of the data frame or other object/variable we want to view in the Environment pane to open it in a scroll-able view.

If we want to know the dimensions of a data frame, we can use the `dim` function. This function will output the number of rows in the data frame, followed by the number of columns.  
  
When we eventually combine the counts data for all of the control samples, we want to be able to concatenate the desired counts columns. This will only work if the counts for each row correspond to the same gene across all the samples/files. We check if this is the case with the code below.
```
stopifnot(all(donor_1_ctrl_count_data$gene_id == donor_2_ctrl_count_data$gene_id))
stopifnot(all(donor_2_ctrl_count_data$gene_id == donor_3_ctrl_count_data$gene_id))
```
The inner part of the first line, `donor_1_ctrl_count_data$gene_id == donor_2_ctrl_count_data$gene_id` selects the column from the `donor_1_ctrl_count_data` data frame with the name `gene_id`, and compares each element to the value of the same column in the `donor_2_ctrl_count_data` data frame. The value of this expression is a logical vector (TRUE/FALSE) of the same length as the gene_id columns which indicate if each element of the gene_id columns are equal to each other. The `all()` function takes a vector of TRUE/FALSE values and has a value of TRUE only if all elements of the vector are TRUE. The `stopifnot()` function shows an error if the value provided to it is FALSE. If provided with a logical vector, it will show an error if any elements of the vector are FALSE, so even if we had not used the `all()` function, our code still would have effectively tested that the genes appear in the same order in all of the data frames.

## Code Breakdown Part 3: Creating the Count Data Frame

In our final count table, we want each column to represent the unstranded counts for a sample. We also want the rownames of our count table to be gene ids, since each row will contain counts for an individual gene. We will get a vector of gene_ids which will be the rownames in our final count table by getting the gene_id column of the count data frame for the donor 1 control sample. It doesn't matter if we use the data frame for this sample or another sample here, since we have verified that genes appear in the same order for all of the data frames. We will also get vectors containing only the unstranded count column from the data frames for each of the samples. These vectors of unstranded counts will form the columns for the final counts data frame.  

Next, we define a new data frame with columns set to be equal to the the value of the unstranded column (which we saved as vectors previously) of the single sample data frame using the `data.frame` function. We then use the `rownames` function to set the row names of the data frame to be equal the `gene_id` column of one of the data frames, which we saved as a vector earlier. Each row will contain the counts for the gene shown in the row names for that row, since we know that input count files contained the same number of genes in the same order.  
  
Finally, once the final count table has been created, we use the `write.csv` function to save the table as a csv file for later use. The first argument of the `write.csv` function is a data frame which will be saved as a csv file. The second argument is the name or path for the file where the data in the data frame from the first argument will be saved.

# Making the Creation of the Count Table more Automated

```
#get list of all count files available
count_file_names = list.files(path = "materials/star_count_files_folder",
                              pattern = "*ReadsPerGene.out.tab",
                              full.names = TRUE)

#read in all the files in the count_file_names vector, and store the result in a list
count_table_list <- lapply(count_file_names, 
                           read.table, 
                           skip = 4, 
                           col.names = c("gene_id", "unstranded", "forward_stranded", "reverse_stranded"))

#name the elements of the list by sample name
count_paths_no_suffix <- gsub("_trimmed_ReadsPerGene.out.tab", "", count_file_names)
sample_names <- gsub("materials/star_count_files_folder/", "", count_paths_no_suffix)
names(count_table_list) <- sample_names

#create count data frame for all samples currently available
count_table = data.frame("D1_PMBC_CTRL" = count_table_list[[1]]$unstranded,
                         "D1_PMBC_spike_il2" = count_table_list[[2]]$unstranded,
                         "D2_PMBC_CTRL" = count_table_list[[3]]$unstranded,
                         "D2_PMBC_spike_il2" = count_table_list[[4]]$unstranded,
                         "D3_PMBC_CTRL" = count_table_list[[5]]$unstranded,
                         "D3_PMBC_spike_il2" = count_table_list[[6]]$unstranded)
rownames(count_table) <- count_table_list[[1]]$gene_id
```