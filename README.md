import random

def hangman():
    # Small list of predefined words
    words = ["python", "program", "hangman", "code", "alpha"]
    word = random.choice(words)  # Randomly pick one word
    
    guessed_word = ["_"] * len(word)  # Hide the word with underscores
    attempts = 6  # Limit incorrect guesses to 6
    guessed_letters = []  # Keep track of guessed letters
    
    print("Welcome to Hangman!")
    print("Guess the word: ", " ".join(guessed_word))
    
    while attempts > 0 and "_" in guessed_word:
        guess = input("Enter a letter: ").lower()
        
        if len(guess) != 1 or not guess.isalpha():
            print("Invalid input. Please enter a single letter.")
            continue
        
        if guess in guessed_letters:
            print("You already guessed that letter.")
            continue
        
        guessed_letters.append(guess)
        
        if guess in word:
            for i in range(len(word)):
                if word[i] == guess:
                    guessed_word[i] = guess
            print("Correct! ", " ".join(guessed_word))
        else:
            attempts -= 1
            print(f"Wrong guess! Attempts left: {attempts}")
            print(" ".join(guessed_word))
    
    if "_" not in guessed_word:
        print("🎉 Congratulations! You guessed the word:", word)
    else:
        print("😢 Out of attempts! The word was:", word)


# Run the game
hangman()
