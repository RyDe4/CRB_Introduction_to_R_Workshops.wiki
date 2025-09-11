## The mtcars dataset

The mtcars dataset is a dataset built into R which contains the specifications of 32 cars. This dataset is stored in the `mtcars` data frame, which can be viewed by typing mtcars into the console and pressing enter.  
  
Data frames are the R equivalent of an excel spreadsheet. They store data in a tabular format, with rows, columns, row names, and column names. In the mtcars data frame, we can see that the rows represent different types of cars and the columns represent attributes of the cars. To get more information about the mtcars dataset, we can type `?mtcars` into the console.

## Subsetting Data Frames

Data frames can be subset by index using the square brackets syntax, just like vectors. However, data frames are 2D rather than 1D, so if we want to select a specific cell we need to need to specify both the row index and the column index. We do this by separating the row index from the column index by a comma within the square brackets `<data.frame>[<row>, <column>]`. The row always comes before the column and the row and column numbering starts at the top left of the data frame.

```
#get the value of the cell in the 3rd row and 2nd column
mtcars[3, 2]
```
In the above code, we selected the value of a single cell, but we can also select entire rows or columns by leaving the slot for the other dimension blank:

```
#get the entire 3rd row
mtcars[3, ]
#get the entire 2nd column
mtcars[, 2]
```

We can also subset the mtcars dataset by row and column names. To find out what the row names and column names are, we can use, the `rownames()` and `colnames()` functions. These functions can also be used to set the row names and column names, similar to how we used the `names()` function to set the names for vectors.
```
#get the row names for the mtcars dataset
rownames(mtcars)
#get the column names for the mtcars dataset
colnames(mtcars)
```

***

### Exercise 1

Get the name of the 4th column of the mtcars data frame.    
 

***

If we want to select a column from the mtcars dataset by name, we can supply the column name in the column slot, instead of a column number. We can also supply a vector of column names to select multiple columns.

```
#get the mpg column
mtcars[, "mpg"]
#get the mpg and the wt column
mtcars[, c("mpg", "wt")]
```

Columns can also be selected by name using a dollar sign syntax as shown below. This doesn't work for rows.

```
#select a column using the dollar sign syntax
mtcars$mpg
```

## Subsetting Data Frames with Logical Statements

We can obtain a logical vector indicating which rows (cars) have fuel economy better than 25mpg using the following statement:
```
#get a logical vector indicating which rows (cars) have a better fuel efficiency than 25mpg
is_fuel_efficient = mtcars$mpg > 25
```
In the above statement, we used the dollar sign syntax to obtain a vector with the mpg for each car. We then used the `>` to test if each element is greater than 25. We could have used the `>=` symbol to test for elements greater than or equal to 25. To obtain the data for only the cars which have a fuel efficiency better than 25 mpg, we can use the logical vector we just generated:

```
#get data for cars with fuel efficiency better than 25mpg
mtcars[is_fuel_efficient, ]
#get the names of cars with fuel efficiency better than 25mpg 
rownames(mtcars)[is_fuel_efficient]
```


***

### Exercise 2

Get the names of cars which weigh less than or equal to 2000 pounds. Hint: you can use `?mtcars` to get more information about the columns of the mtcars data frame, and the `<=` symbol to test if  elements of a vector are less than or equal to a value.  
  

***


If we want to get data for cars which don't have 6 cylinders, we can use the `!=` operator to test which elements of the `cyl` column are not equal to 8:

```
#get data for cars which don't have 8 cylinders
mtcars[mtcars$cyl != 8, ]
```

We can combine logical tests using logical operators such as `&` (and) and `|` (or). If we want to get data for cars which have fuel efficiency better than 25 mpg or weigh less than 2000 pounds, we can use the following:
```
#get data for cars which have fuel economy better than 25 mpg or which have 8 cylinders
mtcars[mtcars$mpg > 30 | mtcars$cyl == 8, ]
```

If we want to get cars which have fuel better than 25mpg and which weigh more than 2000 pounds, we can use the following code:
```
#get cars which have fuel economy better than 25 mpg and which weigh more than 2000 pounds
mtcars[mtcars$mpg > 25 & mtcars$wt > 2, ]
```
