# 🧠 Knights — Harvard CS50 AI

A project developed as part of [Harvard's CS50 Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/).

## 📌 Status

**Completed** — Knowledge bases and logical inference implemented for all four puzzles.

## 🎯 Overview

The goal of this project is to solve a series of logic puzzles involving **Knights and Knaves**.

Knights always tell the truth, while Knaves always lie. The challenge is to determine each character's identity based on their statements using propositional logic.

The project uses logical statements and model checking to identify which combinations of facts are consistent with the knowledge base.

## 💻 My Implementation

The CS50 distribution provided the initial project structure and the logic framework, including the `Symbol`, `And`, `Or`, `Not`, and `Biconditional` classes, as well as the `model_check` function.

My main task was to construct the knowledge bases for all four puzzles in `puzzle.py`.

I used propositional logic to represent each character's possible identity and translate their statements into logical expressions. I also applied logical constraints to ensure that each character is either a Knight or a Knave, but never both.

The `model_check` function then evaluates possible models to determine which conclusions logically follow from each knowledge base.

## 🧠 Concepts Applied

- 🧩 Propositional Logic
- 📚 Knowledge Representation
- 🔍 Model Checking
- 🔗 Logical Connectives (`And`, `Or`, `Not`)
- ⚖️ Biconditional Statements
- 🧠 Logical Inference and Reasoning
- 🐍 Python Classes and Data Structures

## 🚀 How to Run

From the `knights` directory:

```bash
python puzzle.py
```

The program evaluates each knowledge base and prints the conclusions that can be logically inferred about the characters.

## 📂 Project Files

| File | Description |
|---|---|
| `puzzle.py` | Knowledge bases for the four logic puzzles |
| `logic.py` | Logical expressions and model-checking framework provided by CS50 |

---

⭐ **Turning logical statements into computational reasoning.**