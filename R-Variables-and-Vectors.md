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



