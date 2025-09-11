### Assigning Values to Variables

In the code below, we define the 3 character/string variables to store Mo, Naomi, and Alice's favorite foods.

```
#define some variables to store the favorite foods of Mo, Naomi, and Alice
mo_favorite_food = "Ice Cream"
naomi_favorite_food = "Pizza"
alice_favorite_food = "Chocolate"
```
In general, we use a single equal sign to assign values to variables, with the name of the variable going on the left of the equal sign and the value to be assigned going on the right. We quote the value in this case since it is a string. We can also use an arrow `<-` rather than an equal sign to assign values to variable to achieve the same result. The code block below does the exact same thing as the code block above:

```
#define some variables to store the favorite foods of Mo, Naomi, and Alice
mo_favorite_food <- "Ice Cream"
naomi_favorite_food <- "Pizza"
alice_favorite_food <- "Chocolate"
```

### Making Vectors

In the code below, we demonstrate 2 ways of creating a vector to store everyone's favorite foods:

```
#make a vector containing everyone's favorite food (2 ways with same result)
favorite_foods = c("Ice Cream", "Pizza", "Chocolate")
favorite_foods = c(mo_favorite_food, naomi_favorite_food, alice_favorite_food)
```
To create a vector, we can use a c followed by round brackets `c()`, with the elements of the vector inside the brackets with commas separating them.  
  
We can name the elements of vectors using the `names()` function:

```
names(favorite_foods) = c("Mo", "Naomi", "Alice")
```

### Subsetting Vectors

We can subset vectors based on the position (index) of elements in the vector:

```
#subset favorite_foods by index
favorite_foods[2]
favorite_foods[c(2,3)]
```
We use square brackets `[]` after the name of the vector we are subsetting to select elements from the vector. We can either provide a single index, or a vector of indices.  
  
If a vector's elements have been named, we can also select elements by name:

```
#subset favorite foods by name
favorite_foods["Naomi"]
names_to_select = c("Naomi", "Alice")
favorite_foods[names_to_select]
```

***

### Exercise 1

Write a command to get Alice's favorite food.

***

### Subsetting with Logical Tests

We can subset vectors using logical vectors, with TRUE values indicating that the value at that position should be kept in the result, and FALSE indicating that the value at that position shouldn't be kept:
```
favorite_foods[c(FALSE, TRUE, FALSE)]
```

We can generate logical vectors using logical tests. Common logical tests involve testing for equality between two values, testing if one value is greater than or less than another, or testing if a value is present in a vector. In the example below, we test to see which of element(s) of `favorite_foods` are equal to "Pizza":

```
favorite_foods == "Pizza"
```

In general the double equal sign `==` is used to test equality, and the single equals sign `=` is used to to assign values to variables.  
  
We can test which of `favorite_foods` is equal to "Pizza" to generate a logical vector that can be used to obtain the name of the person whose favorite food is Pizza:
```
#get the name of the person whose favorite food is Pizza
names(favorite_foods)[favorite_foods == "Pizza"]
```

The above command works because `names(favorite_foods)` returns a vector of the names corresponding to each element of favorite foods.

### Getting the Length of a Vector

We can use the `length()` function to get the length of a vector in R:
```
#get the length of the favorite foods vector
length(favorite_foods)
```

***

### Exercise 2

Write a command to get the name of the person whose favorite food is chocolate.

***
