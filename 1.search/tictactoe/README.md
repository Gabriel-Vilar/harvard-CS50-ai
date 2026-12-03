# 🎮 Tic-Tac-Toe — Harvard CS50 AI

A project developed as part of [Harvard's CS50 Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/).

## <escape>📌</escape> Status

<escape>**Completed** —</escape> Core game logic, utility evaluation, and Minimax AI fully implemented.

## 🎯 Overview

The goal of this project is to build an AI that plays Tic-Tac-Toe optimally using the **Minimax algorithm**.

The AI evaluates possible game states through adversarial search to determine the best move for the current player, ensuring it never loses when playing optimally.

## 💻 My Implementation

The CS50 distribution provided the initial project structure, graphical user interface (`runner.py`), and foundational helper functions.

I implemented the core game logic in `tictactoe.py`, including:

| Function | Description |
|---|---|
| `player` | Determines whose turn it is based on the board state |
| `actions` | Returns all available moves |
| `result` | Returns the board state after a move |
| `winner` | Identifies the winner, if any |
| `terminal` | Checks whether the game has ended |
| `utility` | Evaluates the final board state: 1 for X, -1 for O, and 0 for a tie |
| `minimax` | Finds the optimal move using adversarial search |

I also implemented the `max_value` and `min_value` helper functions, which recursively evaluate possible game outcomes to determine the best move.

## 🧠 Concepts Applied

- ♟️ Adversarial Search
- 🌳 Minimax Algorithm
- 🔄 Recursion
- 🎯 Game Theory and State Spaces
- 🐍 Python Data Structures
- 📋 List Comprehensions and Deep Copying

## 🚀 How to Run

From the `tictactoe` directory, with your Python environment active:

```bash
python runner.py
```

The graphical interface will open, allowing you to play against the AI.

## 📂 Project Files

| File | Description |
|---|---|
| `tictactoe.py` | Game logic and Minimax AI implementation |
| `runner.py` | Graphical interface provided by CS50 |

---

⭐ **Building intelligent agents through practical AI concepts.**