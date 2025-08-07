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
The general form for defining a function in R is `name_of_function = function(<inputs ...>) {<code to run>}`. The output of the function is defined using `return()`. Some functions, such as those which create plots, my not return anything.

## Example: A Function to get the Average Concentration for a Selected Subject from the Indometh Dataset

The code below defines a function which takes as input a subject number and outputs the average indometh concentration for that subject across all timepoints:
```
#A function to get the average conc for a specified subject in the Indometh dataset
get_avg_conc_for_subject = function(subject) {
  avg_conc = mean(Indometh$conc[Indometh$Subject == subject])
  return(avg_conc)
}
```
Some examples of using this function can be found below:
```
#get average conc for subject 3
get_avg_conc_for_subject(subject = 3)
#get average conc for subject 2
get_avg_conc_for_subject(2)
```

