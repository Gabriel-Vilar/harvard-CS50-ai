# 🔍 Degrees — Harvard CS50 AI

A project developed as part of [Harvard's CS50 Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/).

## 🎯 Overview

The goal of this project is to find the **shortest connection between two actors** based on the movies they have appeared in.

The project models actors and movies as a graph and uses **Breadth-First Search (BFS)** to find the shortest path between them.

## 💻 My Implementation

The CS50 distribution provided the initial project structure, helper functions, and datasets containing information about actors and movies.

My main task was to implement the `shortest_path` function in `degrees.py`.

I used **Breadth-First Search (BFS)** to explore the graph, keeping track of visited actors and their parent nodes. Once the target actor is found, these parent references are used to reconstruct the shortest connection.

## 🧠 Concepts Applied

- 🕸️ Graph Representation
- 🔎 Breadth-First Search (BFS)
- 📥 Queue-Based Search
- ✅ Visited Nodes
- 🔗 Path Reconstruction
- 🐍 Python Data Structures

## 📂 Dataset

The project includes two datasets provided by CS50:

- `small/` — A smaller dataset for testing.
- `large/` — A larger dataset containing more actors and movies.

## 🚀 How to Run

Run the project from this directory:

```bash
python degrees.py small
```

Or use the larger dataset:

```bash
python degrees.py large
```

Follow the terminal instructions to enter the names of two actors and find their shortest connection.

## 📄 Project Files

| File / Directory | Description |
|---|---|
| `degrees.py` | Main implementation, including `shortest_path` |
| `util.py` | Helper classes and functions provided by CS50 |
| `small/` | Small dataset |
| `large/` | Large dataset |

---

⭐ **Learning by building, one algorithm at a time.**