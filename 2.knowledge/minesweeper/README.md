# 💣 Minesweeper — Harvard CS50 AI

A project developed as part of [Harvard's CS50 Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/).

## 📌 Status

**Completed** — Knowledge-based agent and logical inference implemented.

## 🎯 Overview

The goal of this project is to build an AI agent that can play Minesweeper by using logical reasoning to identify safe cells and avoid mines.

Instead of relying on random guesses, the agent maintains a knowledge base containing information about the board and uses logical inference to determine which cells are safe and which contain mines.

## 💻 My Implementation

The CS50 distribution provided the initial project structure, graphical interface (`runner.py`), and foundational classes.

My main task was to implement the AI agent in `minesweeper.py`, particularly the `MinesweeperAI` class.

The implementation includes:

- `add_knowledge`: Updates the knowledge base whenever a safe cell is revealed, using the nearby mine count to create new logical sentences.
- `make_safe_move`: Selects a known safe cell that has not been played yet.
- `make_random_move`: Chooses a random available move when no known safe move exists.
- `mark_safe` and `mark_mine`: Update the agent's knowledge about individual cells.

I also implemented the `Sentence` class methods to manage logical relationships between cells, identify known safe cells and mines, and derive new knowledge from existing sentences.

## 🧠 Concepts Applied

- 🤖 Knowledge-Based Agents
- 🧩 Knowledge Representation
- 🔍 Logical Inference
- 📐 Set Operations and Subsets
- 🔗 Constraint-Based Reasoning
- 🎯 Decision-Making Under Uncertainty
- 🐍 Python Classes and Data Structures

## 🚀 How to Run

From the `minesweeper` directory, with the required dependencies installed:

```bash
python runner.py
```

The graphical interface will open, allowing you to watch the AI agent play Minesweeper.

## 📂 Project Files

| File | Description |
|---|---|
| `minesweeper.py` | Game logic and AI agent implementation |
| `runner.py` | Graphical interface provided by CS50 |

---

⭐ **Teaching an AI to reason before making its next move.**