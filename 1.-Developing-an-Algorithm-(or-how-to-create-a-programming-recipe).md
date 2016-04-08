##Objectives: 
* To introduce methods of analysing a problem and developing a solution
* To develop simple algorithms using sequence control structure

## Defining the problem

Analysis of the problem should be divided into three separate components;

1. Input (source data provided to the problem)
2. Output (end result, that is to be produced)
3. Processing (actions required to be performed on input to get output)

Input and Output can be easily identified as they are usually expressed using descriptive words such as nouns and adjectives. Processing can also be easily identified as this is usually described as verbs or adverbs.

### Example 1: add three numbers

___A program is required to read three numbers, add them together and print their total.___

**Step 1 - Identify nouns and adjectives:**

A program is required to read ***three numbers***, add them together and print their ***total***.

The bold nouns and adjectives it can be seen that there needs to be three numbers for input and their total for output.

**Step 2 - Identify verbs and adverbs:**

A program is required to ***read*** three numbers, ***add*** them ***together*** and ***print*** their total.

The Bold verbs and adverbs establish the actions that need to be performed. The processing verbs are read, add together and print. These are the steps within the program that act upon the input to create the output.

This can be seen in diagram format below:

>       INPUT         |    PROCESSING          |    OUTPUT
>       Three numbers |    Read three numbers  |    Total

Variables should have meaningful names that describe the variable. A variable is just a method of identifying a particular storage location in a computer.

Our diagram with more meaningful names is:

>      INPUT     |    PROCESSING           |    OUTPUT
>      number1   |    Read three numbers   |    total
>      number2   |   Add numbers together  |
>      number3   |    Print total number   |

## Your Turn
In the following exercises identify the Inputs, Outputs and Process for each problem.

### Exercise 1:

A program is required to read in the maximum and minimum temperatures on a particular day and calculate and print the average temperature.

>      INPUT    |    PROCESSING   |   OUTPUT
>               |                 |
>               |                 |
>               |                 |
>               |                 |

### Exercise 2:
A program is required to read in an amount of a purchase in cents which is not to exceed one dollar. The change from one dollar is then calculated and printed as the most compact set of change (i.e. the fewest coins). It is assumed that denominations available are; 50 cents, 20 cents, 10 cents and 5 cents.

>      INPUT    |    PROCESSING   |   OUTPUT
>               |                 |
>               |                 |
>               |                 |
>               |                 |

## Designing a solution algorithm

Once you have defined the inputs outputs and process for the program you can now roughly sketch the steps required to solve the problem programmatically. Several attempts may be required to end up with the final program. Sometimes it is because steps are left out or altered in some way.

This is a trial and error process and there may be more than one solution to the problem.

Let us look at our example:

>      INPUT     |    PROCESSING           |    OUTPUT
>      number1   |    Read three numbers   |    total
>      number2   |   Add numbers together  |
>      number3   |    Print total number   |

***Solution algorithm***

This solution uses what is called a sequence control structure. In other words, everything happens in a particular order – one step after another. Each of the steps here directly relate to the diagram above 

      addThreeNumbers (a name has been given to the solution)
	   Read number1, number2, number3 (read three numbers)
           total = number1 + number2 + number3 (add three numbers)
           Print total (print total number) 
      END (indicates the end of the solution) 

# Your Turn
Using the solution above as a guide, create solutions for the previous two exercises.

***Consolidation Exercises***
The following problems require you to provide the following:
* Define the problem by constructing a defining diagram to identify the inputs outputs and processing required and
* Create a solution that equates to the defining diagram

Exercise 1.	A program is required which will read in a tax rate as a percentage and prices of five items. The program is to calculate the total price before tax of the items and then the tax payable on those items. The tax payable is computed by applying the tax rate percentage to the total price both values are to be printed as output. (Think of this applying the GST (10%))

Exercise 2.	A program is required which will read in the values from an employee’s timesheet, calculate and print the weekly pay owing the employee. The values read in are total number of regular hours worked, the total overtime hours and the hourly wage rate. Payment for regular hours is to be computed as rate times hours and payment for overtime is to be computed at time and a half. Weekly pay is calculated as payment for regular hours worked, plus payment for overtime hours worked.
