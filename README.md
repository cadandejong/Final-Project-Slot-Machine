# Final-Project-Slot-Machine

# Introduction
My project is a working slot machine, which includes realistic spins, a working bet system, and includes the ability to end the game at anytime you want. The purpose of this project was to explore the possibilities coding brings, while also meeting the final project requirements.

# Overview
The slot machine works the way any slot machine works. You place a bet and machine spins three rows and you have the possibility to multiply your bet depending on the outcome of the spin. You have a starting balance of $100 and each bet subtracts from the balance, but if you win the winnings add to the balance. The are five possible symbols you can get from the slot machine with the possibility of getting three of a kind and multiplying your money. Each three of a kind symbol has a different multiplier: cherry multiplies your bet by three times, lemon multiplies your bet by four times, star multiplies your bet by five times, bell multiplies your bet by ten times, and watermelon multiplies your bet by twenty times. The expected outcome of the slot machine is you are easily able to use it and place bets without any issues and the balance to be calculated correctly. 

# Workflow
The machine operates like this:
  Start--> Enter Bet --> Validate Bet--> Spin Slots --> Calculate Payout --> Update Balance --> Play Again or End

# Methods 
The Python functions use in my code are: 
  - Spin_Row() - this function controls the symbols outputted by the slot machine and ensures the symbols are picked randomly.
  - Print_Row() - this function prints the outcome of the Spin Row() function to the person playing. Without this function you would not know what you spin was.
  - Get_ Payout() - this function controls the payout of the slot machine and the multipliers on getting three of each symbol.
  - Main() - this function controls the whole machine and ties all the other functions together smoothly. The Main() function also controls the "bet" input and output, while also controlling the players balance.

# Repository Structure
There are no other files to my project besides the main slot machine file. 

# How to Run
To run the program, you must have Python installed. Then you will need to download the file "slotmachine.py" and after you complete that you will have to open the file. Once you start the program you will be greeted by the slot machine and given an initial balance of $100. From there, you will be free to play the slot machine! You will not have to download any extra libraries as the only library the program uses is the Python built in "random" library. 

# Input Data and Validation
Users can enter bet depending on how much the player has left in their balance. You can not enter more then you have in your balance because the program will give you the response of "Insufficient funds." If you try to enter a negative number the program will give you the response of "Bet must be greater than 0." If you try to enter something that is not a digit the program will give you the response of "Please enter a valid number." So the only way the slot machine will work is if you enter a valid bet amount. 

# Results 
Some example outcomes would be:
  - If you bet $10 and spin three cherries your payout would be $30.
  - If you bet $20 and spin three bells your payout would be $200.
  - If you bet $50 and spin two cherries and one watermelon your payout would be $0.
  - If you bet $100 and spin three watermelons your payout would be $2000.

# Recommendation / Discussion
The slot machine runs as expected too without any flaws. I have not encountered any issues, while demoing my slot machine. The sloth machine performs up to its intended purpose that I had envisioned it too do. 

# Limitations / Future Improvements
One future improvement would be to add different probabilities for each symbol based off how big the payout is for spinning three of those symbols. For example, spinning three cherries would have a higher probability being spun then three bells or watermelons. Another improvement would be adding better design aspect the output of the machine to make it look better just to add a little bit more affect. 
