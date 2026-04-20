# Sudoku Solver in C

## Overview

This project implements a backtracking-based solution to the classic Sudoku puzzle using the C programming language. The solver fills a partially completed 9×9 Sudoku board in-place, ensuring that all constraints of the game are satisfied.

The implementation is compatible with platforms such as LeetCode, where the board is provided as a `char**`.

---

## Problem Description

Given a 9×9 Sudoku board, fill the empty cells (denoted by `'.'`) such that:

* Each row contains digits from `1` to `9` without repetition
* Each column contains digits from `1` to `9` without repetition
* Each of the nine 3×3 sub-boxes contains digits from `1` to `9` without repetition

---

## Approach

This solution uses **backtracking**, a depth-first search technique:

1. Traverse the board cell by cell
2. If the current cell is empty:

   * Try placing digits from `'1'` to `'9'`
   * Check if the placement is valid
   * Recursively attempt to solve the rest of the board
3. If a placement leads to a dead end, revert (backtrack) and try the next candidate
4. Stop when the entire board is successfully filled

---

## Key Functions

### `solveSudoku`

```c
void solveSudoku(char** board, int boardSize, int* boardColSize);
```

Entry point. Initiates the recursive solving process.

---

### `next_call`

```c
bool next_call(char** board, int row, int col);
```

Recursively traverses the board and attempts to fill empty cells.

---

### `is_valid`

```c
bool is_valid(char** board, int row, int col, char value);
```

Checks whether placing a value at a given position is valid according to Sudoku rules.

---

## Example

### Input

```
5 3 . . 7 . . . .
6 . . 1 9 5 . . .
. 9 8 . . . . 6 .
8 . . . 6 . . . 3
4 . . 8 . 3 . . 1
7 . . . 2 . . . 6
. 6 . . . . 2 8 .
. . . 4 1 9 . . 5
. . . . 8 . . 7 9
```

### Output

```
5 3 4 6 7 8 9 1 2
6 7 2 1 9 5 3 4 8
1 9 8 3 4 2 5 6 7
8 5 9 7 6 1 4 2 3
4 2 6 8 5 3 7 9 1
7 1 3 9 2 4 8 5 6
9 6 1 5 3 7 2 8 4
2 8 7 4 1 9 6 3 5
3 4 5 2 8 6 1 7 9
```

---

## Notes on Implementation

* The board is modified **in-place**
* Empty cells are represented by `'.'`
* The solution assumes a valid input with a unique solution
* Care must be taken when working with `char**` to ensure proper memory handling

---

## Complexity

* **Time Complexity:** Exponential in the worst case, approximately (O(9^{n})), where `n` is the number of empty cells
* **Space Complexity:** (O(n)) due to recursion stack

---

## How to Run

1. Compile:

```bash
gcc -o sudoku main.c
```

2. Run:

```bash
./sudoku
```

---

## Future Improvements

* Replace recursive backtracking with heuristic optimizations (e.g., constraint propagation)
* Use bitmasks for faster validity checks
* Add input/output handling for file-based puzzles
* Improve performance for worst-case boards

---

## License

This project is open-source and available under the MIT License.

