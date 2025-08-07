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
We can also select columns from the from data frames by name. To see the column names of the Indometh data frame, we can use the following code:
```
colnames(Indometh)
```
The are 2 different syntaxes which can be used to subset the Indometh data frame by column name:
```
#subset by column name using the [] syntax (also works for row names)
Indometh[, "time"]
#subset by column name using the $ syntax
Indometh$time
```
We can select multiple rows or columns by providing a vector of numbers or names:
```
Indometh[, c("time", "conc")]
```
In the above code, we used the vector `c("time", "conc")` to select the "time" and "conc" columns of the Indometh data frame. We can define vectors in R by placing the elements for the vector within `c()`, separated by commas. Vectors can be subset with `<vector>[<element name or index>]` in a similar manner as data frames, and elements of the vector can be assigned names.

## Assigning Values to Variables in R

There are 2 possible syntaxes for assigning a value/object to a variable in R:
```
#Assigning a vector to a variable in R using the arrow syntax
column_numbers_to_select <- c(2, 3)
#Assigning a vector to a variable in R using the = syntax
column_numbers_to_select = c(2, 3)
#Setting the names of the elements for the vector we just defined
names(column_numbers_to_select) = c("time", "conc")
#Accessing the element of the column_numbers_to_select vector named "conc"
column_numbers_to_select["conc"]
#subset the Indometh data frame based on column numbers, and save the result
Indometh_time_conc <- Indometh[ ,column_numbers_to_select]
```

## Subsetting Using Logical Statements

So far we have demonstrated subsetting of data frames using numeric and character vectors, but we can also subset vectors using boolean or logical (TRUE/FALSE) vectors:
```
Indometh[, c(FALSE, TRUE, TRUE)]
```
We can obtain logical vectors by comparing two vectors with logical statements. The following statement generates a logical vector with TRUE values indicating positions in the subject column of the Indometh data frame where the subject is 1, and FALSE for otherwise:
```
Indometh$Subject == 1
```
The above statement tests if each `Indometh$Subject` is equal to 1. The `==` syntax is used to test identity, whereas the `=` syntax is used to assign a value to a variable or a parameter.  
  
We can use this logical statement to subset the Indometh data frame to get only the rows where the Subject column is equal to 1:
```
subject_1_data = Indometh[Indometh$Subject == 1, ]
```
In addition to testing for equality we can also use `>`, `<`, `>=`, and `<=` to compare the size of values, and we can use `!=` to test if values are not equal to each other.
```
#get the times (in hours since injection) when subject 1 had an Indometh concentration greater than 0.5
subject_1_data$time[subject_1_data$conc > 0.5]
```
We can chain logical statements together using the and operator `&` , the or operator `|`, or other similar operators. We can also use the `!` operator to negate a statement or logical vector (flip all TRUE to FALSE and FALSE to TRUE).
```
#get the times that subject 1 has an Indometh concentration greater than 0.5
Indometh$time[Indometh$Subject == 1 & Indometh$conc > 0.5, ]
```