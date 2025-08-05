# Our Task

We will start out by reformatting counts from an RNA-seq experiment where the counts for each sample are stored in separate files into a single table, with genes as the rows and samples as a columns. Code to do this is shown below:

```
#get list of count files
count_file_names = list.files(path = "star_count_files_folder",
                              pattern = "*ReadsPerGene.out.tab",
                              full.names = TRUE)
```
# Summary of What We Learned

### Reading Files

We can use the `list.files()` function to list files matching