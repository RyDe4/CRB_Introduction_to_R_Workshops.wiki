# Our Task

We will start out by reformatting counts from an RNA-seq experiment where the counts for each sample are stored in separate files into a single table, with genes as the rows and samples as a columns. Some code to do this is shown below. There are many ways to accomplish the same task in R, so the code shown below isn't the only(or necessarily the most efficient) way to create a count table from the given set of input files, but it will get us started and introduce us to some key R concepts.

```
#get list of count files
#read in the counts for the donor 1 control sample
donor_1_ctrl_count_data = read.table("star_count_files_folder/D1_PMBC_CTRL_trimmed_ReadsPerGene.out.tab",
                                     sep = "\t",
                                     skip = 4,
                                     col.names = c("gene_id", "forward_stranded", "reverse_stranded", "unstranded"))
#read in the counts for the donor 2 control sample
donor_2_ctrl_count_data = read.table("star_count_files_folder/D2_PMBC_CTRL_trimmed_ReadsPerGene.out.tab",
                                     skip = 4,
                                     sep = "\t",
                                     col.names = c("gene_id", "forward_stranded", "reverse_stranded", "unstranded"))
#read in the counts for the donor 2 control sample
donor_3_ctrl_count_data = read.table("star_count_files_folder/D3_PMBC_CTRL_trimmed_ReadsPerGene.out.tab",
                                     skip = 4,
                                     sep = "\t",
                                     col.names = c("gene_id", "forward_stranded", "reverse_stranded", "unstranded"))

#check that the gene ids appear in the same order in each file
stopifnot(all(donor_1_ctrl_count_data$gene_id == donor_2_ctrl_count_data$gene_id))
stopifnot(all(donor_2_ctrl_count_data$gene_id == donor_3_ctrl_count_data$gene_id))

#create count data frame for the control samples
ctrl_count_table = data.frame("donor_1_ctrl" = donor_1_ctrl_count_data$unstranded,
                              "donor_2_ctrl" = donor_2_ctrl_count_data$unstranded,
                              "donor_3_ctrl" = donor_3_ctrl_count_data$unstranded)
rownames(ctrl_count_table) <- donor_1_ctrl_count_data$gene_id
```
# Summary of What We Learned

### Reading Files

