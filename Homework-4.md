Homework 4:

Build a program that simulates rolling dice.  One “roll” is defined as two 6-sided dice.  A “round” is defined as how many rolls it takes to get a double six, “Box Cars”.  The goal is to determine the average number of rolls it takes to get Box Cars. 

The user should be allowed to do as many rounds as they want to.  After each round, the program should report how many rolls it took to get the double sixes.  Then, the user should be asked if they want to continue by pressing Enter or Return – typing q or anything else should signify that the user is done.

When the user is done, the program should compute and print the average number of rolls it took to get double sixes. 

Here is what the program should look like to the user:

 

Round # 1 took 9 rolls

Press Enter to go again, or q to quit:

Round # 2 took 34 rolls

Press Enter to go again, or q to quit:

Round # 3 took 34 rolls

Press Enter to go again, or q to quit:

Round # 4 took 1 rolls

Press Enter to go again, or q to quit:

Round # 5 took 103 rolls

<many rounds later …>

Round # 99 took 27 rolls

Press Enter to go again, or q to quit:

Round # 100 took 7 rolls

Press Enter to go again, or q to quit: q

 

On average, it took 38.18 rolls to get box cars.

 

Implementation:

The program MUST contain a function.  The function needs to simulate rolling two dice in a loop until it get two sixes.  It must return the number of rolls it took.  It should NOT print anything.

The main program should allow the user to run as many rounds as they wish.  After each round, the main code must print how many rolls it took to get the double sixes in that round. 

When the user indicates that they are done (by typing q or anything else), the program must compute and display the average number of rolls it took to get the double sixes.

 

If you really want another challenge (this will not count towards your grade):

 

Write a program that counts your change and reports the total amount.

 

The program MUST contain a function with a name like, "countChange", that accepts four parameters:  number of quarters, number of dimes, number of nickels, and number of pennies.  The function must calculate the total amount of money, and MUST return that amount to the main code - WITHOUT PRINTING.

 

The main code must first ask for the user’s name (also say: "Enter/Return to quit").  Then, in four separate questions, ask the user to input a number of quarters, number of dimes, number of nickels, and number of pennies.  The main code should then call the calculateChange function, and print out the resulting amount of money in the following format:

 

All counted, <name entered> has $ <x.yy>

 

After printing the above the program should randomly choose and print one of the following messages (or make up 3 messages of your choice):

 

   Wow, that’s a lot of money!

   Need to save more.

   Time to put cash into the bank

 

 

The program must loop and run and count change each time through the loop.  When asked for a name, if the user does not enter a name and just presses Return or Enter, the program should quit.

 

Here is a sample run:

>>> ================================ RESTART ================================

>>> 

What is your name (Return/Enter to quit)? Ronald McDonald

How many quarters do you have? 1

How many dimes do you have? 1

How many nickels do you have? 1

How many pennies do you have? 1

 

All counted, Ronald McDonald has: $ 0.41

Time to put cash into the bank

 

What is your name (Return/Enter to quit)? Ms. Mary Poppins

How many quarters do you have? 8

How many dimes do you have? 6

How many nickels do you have? 4

How many pennies do you have? 2

 

All counted, Ms. Mary Poppins has: $ 2.82

Need to save more.

 

What is your name (Return/Enter to quit)? Marty McFly

How many quarters do you have? 12

How many dimes do you have? 23

How many nickels do you have? 34

How many pennies do you have? 45

 

All counted, Marty McFly has: $ 7.45

Need to save more.

 

What is your name (Return/Enter to quit)?

Bye

>>> 

 

 

Please test with the following input:  12 quarters, 23 dimes, 34 nickels, 45 pennies.  The result should be $7.45

 

DO NOT worry about formatting of totals that end in an even number of dimes.  For example, if you enter 0 quarters, 2 dimes, 0 nickels, and 0 pennies, the program may print $0.2 - and that is OK.

 

 

 

For an extra extra challenge: Additionally, print the results as:

All counted,<name> has <n> dollars and <n> cents.

