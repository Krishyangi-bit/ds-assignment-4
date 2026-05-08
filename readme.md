# 📊 Data Structures Assignment 4

<div align="center">

### Python Implementations of Fundamental Data Structures & Algorithms

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://python.org)
[![DSA](https://img.shields.io/badge/Data%20Structures-Assignment%204-success.svg)]()
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)]()

</div>

---

# 👩‍🎓 Student Information

| Attribute       | Details          |
| :-------------- | :--------------- |
| **Name**        | Krishyangi Dixit |
| **Roll Number** | 2501010156       |
| **Course**      | B.Tech CSE Core  |
| **Section**     | A                |

---

# 📚 Overview

This repository contains Python implementations of important data structures and graph traversal algorithms covered in Data Structures coursework.
The project demonstrates practical implementations, traversal techniques, searching mechanisms, and collision handling methods using clean and modular Python code.

---

# 🚀 Implemented Modules

## 1️⃣ Binary Search Tree (BST)

A Binary Search Tree is a hierarchical data structure where:

* Values smaller than the parent node are stored on the left.
* Values greater than the parent node are stored on the right.

### Features

* Insert nodes
* Search elements
* Delete nodes
* Inorder traversal

### File Location

```text
BST/bst.py
```

### Time Complexity

| Operation | Complexity       |
| :-------- | :--------------- |
| Insert    | O(log n) Average |
| Search    | O(log n) Average |
| Delete    | O(log n) Average |

---

## 2️⃣ Graph using Adjacency List

This module implements a weighted directed graph using an adjacency list representation.

### Features

* Breadth First Search (BFS)
* Depth First Search (DFS)
* Efficient sparse graph storage

### File Location

```text
Graph/graph.py
```

### Advantages of Adjacency List

* Requires less memory for sparse graphs
* Faster edge traversal
* Better scalability compared to adjacency matrices

---

## 3️⃣ BFS & DFS Traversals

This standalone implementation demonstrates the working logic of graph traversal algorithms.

### Algorithms Included

* BFS using Queue
* DFS using Recursion

### File Location

```text
BFS_DFS/traversals.py
```

---

## 4️⃣ Hash Table

A custom hash table implementation that supports efficient key-value storage and retrieval.

### Features

* Insert operation
* Retrieve operation
* Delete operation
* Collision handling using Separate Chaining

### File Location

```text
HashTable/hash_table.py
```

### Collision Resolution

Separate chaining stores multiple key-value pairs inside the same bucket when collisions occur.

---

# 📂 Project Structure

```text
DS_Assign_4/
│
├── BFS_DFS/
│   └── traversals.py
│
├── BST/
│   └── bst.py
│
├── Graph/
│   └── graph.py
│
├── HashTable/
│   └── hash_table.py
│
├── readme.md
└── report.txt
```

---

# 💻 Program Execution

## ▶️ Run Binary Search Tree

```bash
python BST/bst.py
```

### Expected Output

```text
BST inorder: [20, 30, 40, 50, 60, 70, 80]
After delete 20 inorder: [30, 40, 50, 60, 70, 80]
Search 60 exists: True
```

---

## ▶️ Run Graph Traversal

```bash
python Graph/graph.py
```

### Expected Output

```text
Graph BFS from A: ['A', 'B', 'C', 'D', 'E']
Graph DFS from A: ['A', 'B', 'D', 'E', 'C']
```

---

## ▶️ Run Standalone BFS & DFS

```bash
python BFS_DFS/traversals.py
```

### Expected Output

```text
BFS: ['A', 'B', 'C', 'D']
DFS: ['A', 'B', 'D', 'C']
```

---

## ▶️ Run Hash Table

```bash
python HashTable/hash_table.py
```

### Expected Output

```text
Get 6: six
Delete 1: True
Get 1: None
0: []
1: [[6, 'six'], [11, 'eleven']]
2: []
3: []
4: []
```

---

# 🧠 Technical Concepts Used

## 🔹 Breadth First Search (BFS)

* Uses Queue (FIFO)
* Traverses level-by-level
* Useful for shortest path problems

## 🔹 Depth First Search (DFS)

* Uses Recursion / Stack (LIFO)
* Explores deeply before backtracking
* Useful in cycle detection and path traversal

## 🔹 Binary Search Tree

* Maintains sorted order
* Efficient searching and insertion
* Average time complexity remains logarithmic

## 🔹 Hash Table

* Provides fast lookup operations
* Uses hashing to map keys to indices
* Handles collisions using Separate Chaining

---

# 📈 Complexity Analysis

| Data Structure | Operation     | Average Complexity |
| :------------- | :------------ | :----------------- |
| BST            | Search        | O(log n)           |
| BST            | Insert        | O(log n)           |
| Graph          | BFS/DFS       | O(V + E)           |
| Hash Table     | Insert/Search | O(1)               |

---

# ✅ Conclusion

This assignment demonstrates practical implementations of foundational Data Structures concepts using Python.
The project focuses on modular code design, traversal algorithms, efficient storage mechanisms, and optimized searching techniques.

---

<div align="center">

### ⭐ Data Structures Assignment 4

Implemented with Python • Graphs • Trees • Hashing • Traversals

</div>
