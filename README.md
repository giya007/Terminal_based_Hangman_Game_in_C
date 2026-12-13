# Hangman in C

 ## Demo
[▶ Watch the demo video](https://drive.google.com/file/d/1Id1SakKPkDS4uj_9GuADuzki0OJsEMrU/view?usp=sharing)

A terminal word-guessing game. You get a hint, guess one letter at a time, and have six wrong guesses before the figure is complete.
 
```
  +---+
  |   |
  O   |
      |
      |
      |
=========
 
Wrong Guess!
 
t _ _ _ _
```
 
## Features
 
- Random word from a built-in list of 14 fruits and animals, each with a hint
- ASCII hangman that updates after every wrong guess
- Screen redraws each turn, so the game stays in one place
 
## Getting started
 
Requires GCC and a Linux terminal.
 
```bash
gcc hangman_game.c -o hangman
./hangman
```
 
## How to play
 
1. Read the hint and the word length.
2. Type a lowercase letter and press Enter.
3. Reveal the whole word before your six lives run out.
 
## How it works
 
The secret word stays in `correct_word`, while `word_holder` starts as a row of underscores. Each guess is compared against every position of the secret word, and matches are copied into `word_holder`. No match costs a life. You win when no underscores remain.
 
| Function | Purpose |
|---|---|
| `selectWord` | Picks a random word and its hint |
| `initWordHolder` | Fills the display string with underscores |
| `displayWordHolder` | Prints the current progress |
| `checkGuess` | Reveals matching letters and reports a hit or miss |
| `checkWin` | Checks whether any underscore is left |
| `drawHangman` | Prints the figure for the current stage |
 
## Known limitations
 
- Repeating a wrong letter costs another life
- Input is case-sensitive, and digits or symbols count as wrong guesses
- The word list is hardcoded
 
## Possible improvements
 
- Track guessed letters and show them on screen
- Accept uppercase input with `tolower()`
- Load words from a file
- Add difficulty levels and scoring
 
