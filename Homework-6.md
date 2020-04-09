Homework 6, Slot Machine

Starting file: SlotMachine Start.pyPreview the document
 

I have written a program that is intended to be a three-reel slot machine.  (NOTE:  A link to the file is above.)   Each reel consists of a number of symbols (different fruits, bars, and a Lucky 7).  The reels are ‘weighted’ by having multiple copies of fruit (3 each), only two bars, and only one Lucky 7.  For each spin, a symbol is chosen at random for each reel. 

 

BUT … there are compilation errors (errors that the compiler gives you that do not allow the program to run), and run time errors (where the program runs, and either crashes or gives you incorrect results), and logic errors (the program does not do what is expected).  You job is to fix ALL the bugs.

 

Here are the details of how it should work:

- The game starts with the player having 100 coins.

- The user bets coins before any spin (entering the number of coins causes the spin to start).

- If the user just presses RETURN or ENTER, the program should default to 1 coin.

- If the user enters zero, the program should exit.

- For each spin, the bet is first subtracted from the balance, then the symbol for each reel is chosen at random, and the amount to win is looked up in the “Pay Table”.  You win the amount times the bet. 

 

The amount won is added to your number of coins.  Here is the pay table:

 

       Spin                            Number of coins won

       3 Lucky 7’s                 500

       3 bars                         100

       3 anything else             10

       2 of any kind                 2

       Anything else                0

 

- After each spin, the program should tell you:

       The outcome of the spin

       How much you won or if you lost

       Your new balance

- If you win more than 50 coins on any spin, you get a special ‘WOO HOO’ message.

 

Example:  You have 50 coins, you bet 5, and you get two bananas and an orange.  For this spin, 5 should be subtracted because that is your bet, then you get 2 coins for getting two of a kind, times 5 because that was your bet, so you win 10 coins.  50 – 5 + 10 would give you a new balance of 55.

 

There are a total of 10 errors.  You will need to write only one (maybe two) new lines of code.

 

(It might be helpful for you and me, if you put a comment next to any line that you change or add to fix a bug.)

 

--------------------

EXTRA CHALLENGE:   The program does not currently check if you have enough coins to make your current bet, and will allow your balance to go negative.  No respectful casino would allow such a thing.  Your job is to add code that checks to see if the user has enough coins to make the bet that they are trying to make.  If not, output an appropriate message.  Something like:

    Sorry, you do not have that many coins, you only have: xx

   Then the user should be prompted to enter their bet again.

Also, the user should only be allowed to enter a positive integer.  Modify the program to check for and reject anything other than a positive integer.  For example, if the user enters ‘abcde’ or 12.34 or -13 (negative 13), output a message saying that this is not a valid bet, and should allow the user to try again.

(Hint: Consider using try/except  perhaps with a continue statement)

 

------------------------

 

EXTRA EXTRA CHALLENGE:   First, add the ability ask the user their name at the beginning of the program.  Then when the user quits, the program should write out a file (with some name like:  SlotMachineData.txt) that remembers the user's name and their current amount of coins.

When the user starts up the program again, it should look to see if the data file exists.  If it does, the program should read the data from the file.  If not, the user should be asked for their name and given 100 coins to start.