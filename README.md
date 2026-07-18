import random

# List of choices
choices = ["rock", "paper", "scissors"]

# Computer chooses randomly
computer = random.choice(choices)

# User input
user = input("Enter rock, paper, or scissors: ").lower()

# Check if input is valid
if user not in choices:
    print("Invalid choice! Please enter rock, paper, or scissors.")
else:
    print("Computer chose:", computer)

    if user == computer:
        print("It's a tie!")
    elif (user == "rock" and computer == "scissors") or \
         (user == "paper" and computer == "rock") or \
         (user == "scissors" and computer == "paper"):
        print("You win!")
    else:
        print("Computer wins!")