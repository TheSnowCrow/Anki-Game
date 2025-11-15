# Anki Flashcard Game

A simple, interactive flashcard game that supports Anki's export format. Study your flashcards with an easy-to-use interface!

## Features

- **📁 File Upload**: Upload `.txt` files exported from Anki Desktop
- **📋 Copy/Paste**: Paste your cards directly into the text area
- **🎴 Flip Cards**: Click cards to reveal answers
- **🔀 Shuffle**: Randomize card order
- **⌨️ Keyboard Navigation**: Use arrow keys and spacebar
- **📊 Progress Tracking**: See how many cards you've reviewed

## How to Use

### Method 1: Upload a Text File
1. Open `index.html` in your web browser
2. Click "Choose Anki Export File (.txt)"
3. Select your exported Anki deck (`.txt` file)
4. Click "Start Game"

### Method 2: Copy and Paste
1. Open `index.html` in your web browser
2. Copy your Anki export text
3. Paste it into the text area
4. Click "Start Game"

## Anki Export Format

The app supports the standard Anki export format:

```
#separator:tab
#html:false
Front	Back
Question	Answer
```

- Lines starting with `#` are metadata
- Each card is one line with front and back separated by a tab
- The `#separator:tab` line specifies tab as the separator

### Example (Spanish Flashcards)

```
#separator:tab
#html:false
Hola	Hi
rojo	red
verde	green
el gato decidió a simplimente mirar	the cat decided to simply watch
```

## How to Export from Anki Desktop

1. Open Anki Desktop
2. Select your deck
3. Go to File → Export
4. Choose "Notes in Plain Text (.txt)"
5. Make sure "Include HTML and media references" is unchecked
6. Click Export
7. Use the exported `.txt` file with this app

## Keyboard Shortcuts

While playing the game:
- **←** (Left Arrow): Previous card
- **→** (Right Arrow): Next card
- **Space** or **Enter**: Flip card

## File Structure

- `index.html` - Main application file (open this in your browser)
- `sample-deck.txt` - Example Anki export file
- `README.md` - This file

## Getting Started

Simply open `index.html` in any modern web browser. No installation or server required!

## Browser Compatibility

Works with all modern browsers:
- Chrome/Edge
- Firefox
- Safari
- Opera

## Tips

- Review cards multiple times for better retention
- Use the shuffle feature to test yourself in random order
- The app tracks which cards you've reviewed (flipped)
- No internet connection required - works completely offline!

## Sample Data

A sample Spanish vocabulary deck is included in `sample-deck.txt`. You can use this to test the app.
