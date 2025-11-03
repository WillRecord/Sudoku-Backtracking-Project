# Sudoku Backtracking

Coursework for **CM50263 Artificial Intelligence** at the **University of Bath**.

---

## Project Aim

The aim of this project was to create an algorithm that accepts a Sudoku puzzle as a 9x9 NumPy array and returns either:

- A solved Sudoku (as a NumPy array), or  
- A NumPy array filled with `-1` in all locations if no valid solution exists.  

(Programming.vip, 2022)

---

## Problem Breakdown

The Sudoku problem can be recognised as a **Constraint Satisfaction Problem (CSP)** since there are several variables, each capable of taking a number of values subject to specific constraints (Ralph, 2022).

### Formal Definition

- **Variables (X):**  
  \( X = \{ X_1, X_2, …, X_n \} \) — the values in the grid.

- **Domains (D):**  
  \( D = \{ D_1, D_2, …, D_n \} \) — each variable can take values from the subset {1, 2, 3, 4, 5, 6, 7, 8, 9}.

- **Constraints (C):**
  1. Each 3×3 block can contain the numbers 1–9 only once.  
  2. Each row can contain the numbers 1–9 only once.  
  3. Each column can contain the numbers 1–9 only once.  
  4. The initial numbers provided in the puzzle cannot be changed.

---

## Choice of Method

Breadth-first search (BFS) has a space complexity of **O(bᵈ)**, making it unsuitable for Sudoku.  
Based on the lecture material (Ralph, 2022), a **depth-first search (DFS)** algorithm combined with **constraint propagation** was chosen to reduce the domain size.  

This approach — known as a **backtracking algorithm** — is a *complete algorithm* since it explores all possible values, ensuring that if no solution is found, none exists.  

The resulting algorithm solved all *very easy*, *easy*, and *medium* Sudoku puzzles in under a second each.  
However, *hard* puzzles occasionally took longer — up to **90.21 seconds** (tested on an M1 MacBook).  
Six test cases exceeded a 20-second limit (57.28, 39.41, 53.87, 20.09, 42.28 seconds).

---

## Solution Overview

The solution operates as follows:

1. Validate the Sudoku input by ensuring:
   - Non-zero values are within 1–9.
   - No duplicates exist in the same row, column, or block.
2. Find the next empty position.
3. Place a valid number in that position.
4. Re-check the Sudoku’s validity.
5. Move to the next empty cell (via recursion).
6. If no valid value can be placed, backtrack and try a different value in the previous state.
7. Repeat until:
   - The Sudoku is filled (solved), or  
   - All values are exhausted (no valid solution).

Further details are explained below and in the code comments.

---

## Function Breakdown

### `sudoku_solver(sudoku)`
Solves a Sudoku puzzle and returns its unique solution.  
- **Input:** 9x9 NumPy array with empty cells as 0.  
- **Output:** 9x9 NumPy array of integers (solved puzzle), or an array of `-1` if unsolvable.

---

### `entry_valid(sudoku, num, row, column)`
Checks if a given entry is valid by ensuring that:
- The same number does not appear in the corresponding row, column, or 3x3 block.  
- **Returns:** `True` if valid, `False` otherwise.

---

### `next_empty_pos(sudoku)`
Finds the next empty cell in the Sudoku grid.  
- **Returns:** `(row, column)` of the next empty cell, or `(None, None)` if no empty positions remain.

---

### `backtracker_func(sudoku)`
Attempts to solve the Sudoku using recursive backtracking.  
- **Returns:** `True` if successful, `False` otherwise.

---

### `check_row_col(sudoku)`
Verifies that the Sudoku meets row and column constraints.  
- **Returns:** `True` if valid, `False` otherwise.

---

### `check_block(sudoku)`
Checks that each 3x3 block satisfies block constraints.  
- **Returns:** `True` if valid, `False` otherwise.

---

## Future Work and Scope for Improvement

The algorithm could be enhanced with **heuristics** to improve efficiency:

1. **Minimum Remaining Values (MRV):**  
   Choose the variable (cell) with the fewest possible valid values.  
   This reduces the likelihood of exploring incorrect paths early on.

2. **Least Constraining Value (LCV):**  
   When assigning values, prioritize those that constrain other variables the least.

Implementing these heuristics would improve both speed and efficiency.  
An attempt was made to integrate MRV, but it was not completed within the coursework timeframe.

---

## References

- Ralph, B. (2022). *Week 4: Local Search and Constraint Satisfaction*, Lecture Notes, Artificial Intelligence CM50263, University of Bath, March 2022.  
- Programming.vip. (2019). *Basic usage of Numpy.* [Online] Available at: [https://programming.vip/docs/basic-usage-of-numpy.html](https://programming.vip/docs/basic-usage-of-numpy.html) [Accessed 28 March 2023].
