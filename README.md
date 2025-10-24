# Hangman-Game-Python-
A fun **terminal-based Hangman game** written in Python.   The program randomly selects a word from a JSON list, and you try to guess it letter by letter (or guess the full word) before running out of attempts!

Hangman Game
A terminal version of Hangman written in Python. Guess the word letter by letter before you run out of tries.
What it does
The game picks a random word from a JSON file and shows it as underscores. You guess letters (or the whole word if you're feeling confident), and with each wrong guess, another part of the hangman gets drawn. You get 6 attempts before it's game over.
I made this to practice working with files, loops, and JSON data in Python. Plus, Hangman is just a classic game that's fun to recreate.
How it works

Loads words from words.json
Picks one randomly and hides it as underscores
You guess a letter or try the full word
Wrong guesses build the hangman drawing
Win by completing the word, lose after 6 wrong guesses
Play again without restarting

Running it
Clone and run:
bashgit clone https://github.com/gomes26avelino/hangman-game.git
cd hangman-game
python hangman.py
Make sure words.json is in the same folder as the script.
What I learned

Reading and parsing JSON files in Python
Working with lists and random selection
Building a game loop that handles different input types
Tracking game state (guessed letters, remaining attempts)
Basic ASCII art for the hangman drawing

Notes

You need the words.json file for this to work
The game accepts both single letters and full word guesses
It ignores repeated guesses (won't penalize you twice for the same letter)
Case doesn't matter for your guesses
The word list can be swapped out if you want different difficulty levels

Simple, nostalgic, and actually pretty fun to play. Fork it and add features if you want (hints, difficulty levels, score tracking, etc).
