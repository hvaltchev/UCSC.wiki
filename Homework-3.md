Homework from Class 3:

Write a Python program to compute a worker’s pay, based on a rate per hour and number of hours worked .  

The program must include a single function named calculatePay, which does the computations.  The function should accept 2 parameters:  a rate per hour, and the number of hours worked – both of which can be fractional.  The function should NOT print anything  (you can use print statements for testing if you wish, but those should be deleted or commented out before you turn in the assignment).  The function should return the amount to be paid.  

Then the main program code should print each person’s pay. 

Additional details (for the calculation of the pay): 


Up to and including the first 40 hours, should be paid at the regular rate per hour.

 
Any additional hours between forty and sixty, should be paid at an overtime rate of one and a half times the rate.

 
If the person works more than 60 hours, in additional to all of the above, those hours should be paid at double the rate per hour.

To show that the function works correctly, the main program MUST include three calls the function with the following three sets of data.  Verify that you get the given results.


1)  Rate of 30, 20 hours. Should calculate a total pay of 600

 

2)  Rate of 15.50, 50 hours.  Should calculate 40 hours at regular rate plus 10 hours at time and a half, should calculate a total pay of 852.5

 

3)  Rate of 11, 70.25 hours.  Should calculate 10.25 hours of double time pay, plus 20 hours of time and a half plus 40 hours of regular pay for a total of 995.5

 

Finally, add code to allow the user to enter a rate per hour and a number of hours interactively.  (Ask for a rate save it, ask for number of hours, save that.)  Make a call to the same function to calculate the pay, passing in the values you got from the user, and print that result.

 

NOTE:  If you are having trouble with the double time calculation, start with the regular and overtime calculations first.   Then, see if you can add in the double time part. 

 

(Remember:  I will give partial credit.)

 

 

 

 

#####  Extra Challenge (not graded, but reviewed) ####

 

 

Write a program that calculates the cost of tickets for a show at a school.

 

-  Adult tickets cost $10

 

-  Child tickets cost $5

 

-  If you are a student buying the tickets, you get a 15% discount on the total of your purchase

 

-  Build a function called something like “calculateCost” that takes 3 parameters:  number of adult tickets, number of child tickets, and a Boolean which is True if the person buying the tickets is a student and False if the person is not a student.  The function should not print anything, it should return the cost of the current order.

 

- The main code should contain calls to the function with different sets of “hard-coded” numbers, and print the results.  Here are some examples:

 

2 adult,  5 child, not a student   ->  $45.0

2 adult,  1 child, student            ->   $21.25

0 adult,  8 child, not a student    ->   $40.0

3 adult,  3 child, student             ->  $38.25

6 adult,  0 child, student             ->  $51.0

 

 

- To see if you really understand, after the “hard-coded” calls, add code to ask the user questions about how many adult tickets they want to buy, how many child tickets they want to buy, and if they are a student or not (ask the user to enter “y” or “n”).   Use the results of these questions to make another call to the function.  Then the main code should print the result.

