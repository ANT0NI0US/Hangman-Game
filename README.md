# Hangman

A classic word-guessing game. Random words are drawn from multiple categories (people, countries, movies, programming), and each incorrect guess adds another part to the hangman drawing.

**Live:** https://hangman-game-liard-nu.vercel.app/

## Stack
- HTML5, CSS3, vanilla JavaScript
- `hangManGame.json` for the categorized word list

## Getting Started
Open `index.html` directly in a browser, or serve the folder with any static server:
```bash
npx serve .
```

## Project Structure
```
index.html
javascript.js       # Word selection, guess tracking, drawing progression, game-over state
hangmanGame.css     # Styles
hangManGame.json    # Words grouped by category
imgs/               # Hangman drawing stages
sounds/             # Guess sound effects
```
