## The Indometh Dataset

In this portion of the workshops we will be working with the `Indometh` dataset, which is one of many the built in datasets available with R. We can see a list of all built in datasets by typing `data()` into the console, and we can get more information about the Indometh dataset using `?Indometh`. If we want to inspect the Indometh data frame, we can print it to the console just by typing `Indometh`.

## Basic Subsetting of Data Frames

We can select specific entries, rows, or columns from data frames using the following syntax with square brackets: `<data.frame>[<row number or name>, <column number or name>]`. To select a whole row or column, leave the space for the row or column blank. Some examples are shown below:
```
#display the 3rd row of the Indometh data frame
Indometh[3, ]
#display the 2nd column of the Indometh data frame
Indometh[, 2]
#display the value in the 3rd column and the second row
Indometh[3, 2]
```