# Our Task

We will start out by reformatting counts from an RNA-seq experiment where the counts for each sample are stored in separate files into a single table, with genes as the rows and samples as a columns. Some code to do this is shown below. There are many ways to accomplish the same task in R, so the code shown below isn't the only(or necessarily the most efficient) way to create a count table from the given set of input files, but it will get us started and introduce us to some key R concepts.

```
#get list of count files
count_file_names = list.files(path = "star_count_files_folder",
                              pattern = "*ReadsPerGene.out.tab",
                              full.names = TRUE)
```
# Summary of What We Learned

### Reading Files

We can use the `list.files()` function to list files matching