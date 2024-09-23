Welcome to the Simple-Game-of-Rock-Paper-Scissors-using-Python wiki!

Step 1: Define the User Input: Ask the user to enter their choice by using the input() function. Convert the user's input to lowercase for case-insensitive comparison.

`user = input("enter a choice (rock,paper,scissors):").lower()`

Step 2: Define the Computer's Choice: Use the random.choice() function from Python's random module to generate a random choice for the computer.

`import random
com = random.choice(["rock","paper","scissors"])`

Step 3: Print the Computer's Choice: Use the print() function to display the computer's choice.

`print("Computers Choice:", com)`

Step 4:Compare the Choices: Use a series of if, elif, and else statements to compare the user's choice and the computer's choice. Define the rules for a win, loss, or draw.

`if user == "rock" and com == "paper":
    print("computer wins")
# Add similar conditions for other possibilities
# ...
# If both choices are the same, it's a draw
elif user == com:
    print("draw")
# If none of the conditions are met, the user's input was invalid
else:
    print("Invalid")`

