# Three-in-a-Row Solver

A fast C++20 solver for **three-in-a-row** logic puzzles (also known as Takuzu / Binairo), built around bitboards and a rule-based deduction engine, with backtracking as a fallback.

On an 18×18 "extra hard" puzzle the solver finds the full solution **purely by deduction (1 call, no guessing)** in about **16 µs** per puzzle.

## The puzzle

An `n × n` grid (`n` even) must be filled with crosses (`X`) and naughts (`O`) so that:

1. No row or column contains **three of the same symbol in a row**.
2. Every row and column contains **exactly `n/2` crosses and `n/2` naughts**.

## How it works

### Bitboard representation
Each row is stored as a `uint32_t` (boards up to 32×32):

- `cells[r]`: bit set means the cell is a cross
- `mask[r]`: bit set means the cell is filled

Transposed copies (`cellsT`, `maskT`) are kept in sync on every placement, so **columns are checked with exactly the same bitwise code as rows**. Validity checks reduce to a few operations, for example:

- three crosses in a row: `row & (row >> 1) & (row >> 2)`
- too many of one symbol: `std::popcount(row) > n/2`

### Solvers

| Solver | Approach |
|---|---|
| `BacktrackSolver` | Plain depth-first search over cells in reading order, pruning on invalid states. This is the baseline. |
| `DeductiveSolver` | Applies logical rules repeatedly until it solves the board, gets stuck, or hits a contradiction. Records every placement so they can be undone. |
| `HybridSolver` | Runs deduction first. If deduction gets stuck, it branches on a cell in the most constrained row, then deduces again. On failure it undoes all deduced placements. |

### Deduction rules
Each rule runs across all rows and columns, using bit shifts on whole lines rather than looping over individual cells:

- **Adjacent pairs**: `XX` forces an `O` on both sides (and the same with symbols swapped).
- **Separated pairs**: `X.X` forces the gap to be `O`.
- **Full line**: once a line has `n/2` of one symbol, every remaining cell must be the other.
- **Required cells**: splits a line into blocks of empty cells. For each block it computes the minimum number of each symbol the block must hold, given its length and the symbols at its ends. When those minimums use up a line's quota, it places the forced symbols directly (including the alternating patterns that a block can only fill one way).

## Building

Requires CMake 3.20+ and a C++20 compiler.

```sh
cmake -S . -B build
cmake --build build
```

The build defaults to `Release` with `-Wall -Wextra`.

## Usage

```sh
build/solver tests/extra_hard.txt
```

This prints the puzzle and then the solved grid as coloured blocks in the terminal (blue = `X`, white = `O`, grey = empty). It then times 1,000,000 solves of the puzzle, after 1,000 warm-up runs.

### Puzzle file format
The first line is the grid size. Each following line is one row, using `X`, `O` and `.` for empty cells:

```
6
X.....
X.X..X
....X.
.....O
.....O
..O.O.
```

## Benchmarks

Times are averages over 1,000,000 solves on a MacBook Air (Apple Silicon), built in Release mode.

| Test | Size | Time per puzzle |
|---|---|---|
| `easy.txt` | 6×6 | 0.62 µs |
| `medium.txt` | 10×10 | 1.79 µs |
| `hard.txt` | 14×14 | 7.7 µs |
| `extra_hard.txt` | 18×18 | 16.3 µs |
| `impossible.txt` | 32×32 | not solved yet |

Progress during development (`HybridSolver` calls on the hard puzzles):

- First hybrid version: **84 calls** on hard and **4** on extra hard
- After fixing naughts deduction: hard solved purely by deduction (**1 call**)
- After adding the required-cells rule: extra hard solved purely by deduction (**1 call**)

## Roadmap

- Solve the 32×32 `impossible.txt` puzzle, using stronger deduction rules and/or better branching heuristics.
- Optional rule: no two rows or columns may be identical (part of standard Takuzu).
- Split the code into a header and source files, and add unit tests for each deduction rule.
