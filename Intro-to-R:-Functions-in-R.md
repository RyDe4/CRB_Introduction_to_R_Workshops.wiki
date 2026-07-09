## What is a function?

A function is a general, reusable block of code with which takes some input (values, data frames, etc), and produces some output. The output could be a modified version of the input data, a value computed based on the input data, a plot, or something else. The main purpose of functions is to provide a way to perform common computations quickly without having to type out the similar code each time you want to perform a task with a certain type of input.

## The syntax for defining functions in R

An example of a simple R function is shown below:
```
#simple function for demonstration, adds one to numeric input
my_func = function(my_input) {
  my_output = my_input + 1
  return(my_output)
}

#run the function with the number 10 as input
my_func(my_input = 10)
```
The general form for defining a function in R is `name_of_function = function(<inputs ...>) {<code to run>}`. The output of the function is defined using `return()`.