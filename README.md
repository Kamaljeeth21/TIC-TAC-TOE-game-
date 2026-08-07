# Tic Tac Toe Game

A classic two-player **Tic Tac Toe** game built with **HTML**, **CSS**, and **vanilla JavaScript**. Player **O** goes first, and the game tracks turns, detects winners across all 8 winning combinations, and supports restarting with either a **New Game** or **Reset** button.

---

## ✨ Features

- 🎮 **Two-player gameplay** – Play locally as Player O and Player X on the same device.
- 🏆 **Winner detection** – Automatically checks all 8 winning line combinations (rows, columns, and diagonals).
- 🖥️ **Responsive board** – The game board uses viewport-based sizing (`vmin`) so it scales nicely across screen sizes.
- 🔄 **New Game / Reset** – Restart the match at any time with the "NEW GAME" or "RESET" buttons.
- 🎨 **Clean UI** – Simple, colorful interface with hover effects and a congratulation message on win.

---

## 🎯 How to Play

1. Open `index.html` in any modern web browser.
2. Players take turns clicking on the empty boxes in the 3×3 grid.
3. **Player O** always moves first, followed by **Player X**.
4. The first player to line up **three** of their marks horizontally, vertically, or diagonally wins.
5. When a winner is found, a congratulation message is shown and the board is locked.
6. Click **NEW GAME** or **RESET** to start a fresh match.

---

## 🛠️ Technologies Used

- **HTML5** – Page structure and game board markup
- **CSS3** – Styling, layout, and responsive design
- **JavaScript (ES6)** – Game logic, turn handling, and winner detection

---

## 📁 Project Structure

```
tic tac toe game/
├── index.html      # Game layout & UI
├── style.css       # Styling for the board and buttons
├── javascript.js   # Game logic (turns, win check, reset)
└── README.md       # Project documentation (this file)
```

---

## ⚙️ How It Works

### Turn Handling
- A boolean `turnO` flag tracks whose turn it is. When `turnO` is `true`, an **O** is placed; otherwise an **X** is placed.
- Clicked boxes are immediately disabled to prevent overwriting.

### Winner Detection
The game checks a predefined array of winning patterns:

```
[0,1,2]  [3,4,5]  [6,7,8]   → Rows
[0,3,6]  [1,4,7]  [2,5,8]   → Columns
[0,4,8]  [2,4,6]            → Diagonals
```

If all three boxes in any pattern hold the same mark, that mark's player is declared the winner.

### Reset / New Game
Both buttons trigger `resetGame()`, which clears the board, re-enables all boxes, and hides the winner message.

---

## 🚀 Getting Started

No installation or build step is required.

1. Clone or download the repository.
2. Double-click `index.html` (or open it in your browser).
3. Start playing!

---

## 📌 Note

This project is a great starting point for beginners learning **DOM manipulation**, **event handling**, and **basic game logic** in JavaScript. Potential enhancements include adding a draw/tie detection, a score tracker, an AI opponent, and sound effects.

