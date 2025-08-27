# Random-Number-Generator-Game
Guess random numbers ranging from 1 to 1 million.
print("Random Number Generator Game")
#Here is the code:
import random
while  True:
    secret = random.randint (1,1000000)

    for attempt in range (1,6):
        guess = int(input(f"Attempt{attempt}: Guess a number between 1 and a 1,000,000:"))

        if guess == secret:
            print("Correct!You guessed the number🎉")
        elif guess < secret:
            print("Too low!Guess again")
        else:
            print("Too high!Relax and guess again")
    else:
     print(f"Game over the number was {secret}")

    play_again = input("Do you want to play again? (yes/no): ").lower()
    if play_again != "yes":
        print("👋 Thanks for playing! Goodbye.")
        break



