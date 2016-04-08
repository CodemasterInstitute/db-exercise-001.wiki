##Objectives
* Elaborate on the uses of simple selection, multiple selection and nested selection
* Introduce the case construct
* Develop solutions using variations of the selection control structure

##Simple selection (IF statement)

Selection occurs when a choice is made between two alternative paths and depending on the result of the condition being true or false. Keywords are shown in uppercase:

    IF (condition) THEN
	statements
    ELSE 
	statements
    ENDIF

Only one of the THEN or ELSE paths will be followed, depending on the condition in the IF clause.
Simple selection with null false branch (null ELSE statement)
A variation of the simple IF structure. It is used when a task is only performed when a particular condition is true. If the condition is false no processing will take place and the IF statement will be bypassed.

    IF (condition) THEN
	statements
    ENDIF

##Combined selection (combined IF statements)

This is an IF statement which contains multiple conditions, each connected with a logical operators AND, or OR. Both conditions must be true when using the AND connector. Only one condition must be true when using the OR connector.

***Both conditions need to be true ***

    IF (condition1 AND condition2) THEN
	statements
    ENDIF

***Only one condition need to be true ***

    IF (condition1 OR condition2) THEN
	statements
    ENDIF

##Nested selection (Nested IF statement)

There are two types of nested IF statements – Linear and non-Linear.
Linear IF statements are used when a field is being tested for various values with a different action to be taken for each value.

    IF (condition A) THEN
	statements
    ELSE 
	IF (condition B) THEN
	statements
        ELSE 
            IF (condition C) THEN
		statements
            ELSE
                  Statements
            ENDIF
        ENDIF	
     ENDIF

Non-linear nested IF statement occurs when a number of different conditions need to be satisfied before a particular action can occur. 

    IF (condition A) THEN
	    statements
       IF (condition B) THEN
	    Statements
	  IF (condition C) THEN
		Statements
          ELSE 
               Statements
          ENDIF 
       ELSE 
              statements
       ENDIF
     ELSE
               Statements
    ENDIF

Note that there are an equal number of IF conditions as ELSE and ENDIF statements. Using indentation helps workout which statements belong together. The drawback with this type of structure is that it may contain logic errors which are hard to correct. This structure should be used as little as possible.

## Example 2 Process customer record

A programmer is required to read a customer’s name,  a purchase amount and discount code. The discount code has been validated and will be one of the following:

    0 - no discount (0%)
    1 - 3% discount
    2 – 5% discount
    3 – 7% discount

The program is required to compute the discount and total amount and print the customer’s name, purchase amount, discount and total amount due.

***Defining diagram***

>     INPUT         |   PROCESSING               |    OUTPUT
>     customerName  |   Read customer details    |    customerName
>     purchaseAmnt  |   Compute Discount Amount  |    purchaseAmnt
>     discountCode  |   Compute Total Amount     |    discount
>                   |    Print customer details  |    totalAmnt

***Solution***

    processCustomerRecord
	Read customerName, purchaseAmnt, discountCode
	IF discountCode equal to 0 THEN
		discount = 0;
	ELSE
	    IF discountCode equal to 1 THEN
		discount = purchaseAmnt * 0.03;
	    ELSE
                IF discountCode equal to 2 THEN
		discount = purchaseAmnt * 0.05;
	        ELSE
                    IF discountCode equal to 3 THEN
		       discount = purchaseAmnt * 0.07;
		ENDIF
	   ENDIF
	ENDIF
	totalAmnt = purchaseAmnt – discount
	Print customerName, purchaseAmnt, discount, totalAmnt
    END

## Exercise 1

A program is required by a company to read an employee’s number, pay rate and the number of hours worked in a week. The program is then to compute the employee’s weekly pay and print it along with the input data. According to the company’s rules, no employee may be paid for more than 60 hours per week, and the maximum hourly rate is $25.00 per hour. If more than 35 hours are worked then payment for the overtime hours worked is calculated at time and a half. If the hours worked field or the hourly rate field is out of range then the input data and an appropriate message is to be printed and the employee’s weekly pay is not calculated.

***Defining diagram***

INPUT | PROCESSING | OUTPUT

***Solution***

    computeEmployeePay

        ___your code here___

    END

## Exercise 2 

Take the Calculate coin exercise from the previous section. Use selection control structures the algorithm can be improved, so that there is no change left, no further calculations will be performed. Write what you think may be the solution without peeking at the next section on further improvements that can be made. 

A solution might have been:

    calculateSetChange
	Read centsAmnt
	change = 100 – centsAmnt
	IF change not zero THEN
		50c-coins = change/50
		change = change – (50c-coins * 50)
	ENDIF
	IF change not zero THEN
		20c-coins = change/20
		change = change – (20c-coins * 20)
	ENDIF
	IF change not zero THEN
		10c-coins = change/10
		change = change – (10c-coins * 10)
	ENDIF
	5c-coins = change
	Print setChange
    END

So did you get something similar? It is still cumbersome with all those IF ELSE statements. It can be further enhanced with the case structure which is another way of expressing linear nested IF statement. This structure can be directly translated into PHP and JavaScript as well as making our solution easier to write.

The Case is not really an additional control structure. It simply generalizes the basic selection control structure and extends it from a choice between two values, to a choice from multiple values. In one case structure, several alternative logical paths can be represented. In pseudocode, the keywords ***CASE OF*** and ***ENDCASE*** serve to identify the structure, with the multiple values indented, as follows: 

    CASE OF single variable 
        valuel : statement blockl 
        value2 : statement block2 
        valuen : statement blockn 
        value other : statement block other 
    ENDCASE 

The path followed in the case structure depends on the value of the variable specified in the CASE OF clause. If the variable contains 'valuel' then statement blockl is executed; if it contains 'value2', then statement block2 is executed, and so on. The 'value other' is included in the event that the variable contains none of the listed values.

###Example 

A transaction record on a Sales Commission File contains the retail price of an item sold, a transaction code which indicates the sales commission category to which an item can belong, and the employee number of the person who sold the item. The transaction code can contain the values S, M or L which indicate that the percentage commission will be 5%, 7% or 10% respectively. Construct an algorithm which will read a record on the file, calculate the commission owing for that record, and print the retail price, commission and employee number.

***Defining Diagram***

>      INPUT            | PROCESSING               | OUTPUT 
>      Retail-price     | Read transaction record  | Retail-price 
>      Transaction-code | Calculate commission     | Commission 
>      Emp-no           | Print sales details      | Emp-no

***Solution algorithm ***

It is assumed that the only valid transaction codes are S, M and L, and that any other code will render a zero commission. 

     calculateSalesCommission 
       Read Retail-price, Transaction-code, Emp-no 
       CASE OF Transaction-code 
           S : Commission = Retail-price * 0.05 
           M : Commission = Retail-price * 0.07 
           L : Commission = Retail-price * 0.1 
          other : Commission = zero 
       ENDCASE Print Retail-price, Commission, Emp-no.  
     END

# Your Turn

Construct a solution algorithm for the following programming problems. Your solution should contain a defining diagram.

## Exercise 1

A glass return company requires a program which will calculate the amount of credit due to a customer who returns a case, or cases of empty bottles. (One case contains 10 bottles.) Input to the program is a record, containing the customer's name and a number. This number contains the number of full or partly full cases of empty bottles, which the customer has returned (eg 8.5 indicates 8 full cases and one half-full case). If a case returned by a customer is more than half full, it is to be counted as full. If 8 or more cases are returned, the customer is to receive £4.00 per case, otherwise the customer receives £3.50 per case. The program is to print the customer's name, the number of cases returned, the number of full cases credited and the credit amount due.

## Exercise 2

Design a program which will read two numbers and an integer code. The value of the code should be 1,2,3 or 4. If the value of the code is 1 then compute the sum of the two numbers. If the code is 2, then compute the difference (first minus second). If the code is 3, compute the product of the two numbers. If the code is 4, and the second number is not zero, then compute the quotient (first divided by second). The program is to print the two numbers, the integer code and the computed result.