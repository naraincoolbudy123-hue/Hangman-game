# Hangman-game
import random

# List of 5 predefined words
word_list = ["python", "developer", "hangman", "coding", "algorithm"]

# Select a random word
chosen_word = random.choice(word_list)

guessed_letters = []
incorrect_guesses = 0
max_incorrect = 6

print("🎮 Welcome to Hangman!")
print("Guess the word one letter at a time.")

while incorrect_guesses < max_incorrect:
    # Display the current progress
    display = ""
    for letter in chosen_word:
        if letter in guessed_letters:
            display += letter + " "
        else:
            display += "_ "

    print("\nWord:", display)

    # Check if the word is completely guessed
    if "_" not in display:
        print("Congratulations! You guessed the word:", chosen_word)
        break

    guess = input("Enter a letter: ").lower()

    # Validate input
    if len(guess) != 1 or not guess.isalpha():
        print("Please enter a single alphabet letter.")
        continue

    if guess in guessed_letters:
        print("You already guessed that letter.")
        continue

    guessed_letters.append(guess)

    if guess in chosen_word:
        print("Correct!")
    else:
        incorrect_guesses += 1
        print("Wrong guess!")
        print("Remaining chances:", max_incorrect - incorrect_guesses)

# Game over
if incorrect_guesses == max_incorrect:
    print("\n Game Over!")
    print("The correct word was:", chosen_word)
