# Three-in-a-Row Solver

A fast C++20 solver for **three-in-a-row** logic puzzles (also known as Takuzu or Binairo). It uses bitboards and a rule-based deduction engine, and falls back to guided search when deduction gets stuck.

It solves an 18×18 "extra hard" puzzle in about **18 µs**, using only 3 search calls. On the same puzzle, plain backtracking gives up after a million.

## The puzzle

An `n × n` grid (`n` even) must be filled with crosses (`X`) and naughts (`O`) so that:

1. No row or column contains **three of the same symbol in a row**.
2. Every row and column contains **exactly `n/2` crosses and `n/2` naughts**.

## How it works

### Bitboard representation

Each row is stored as a `uint32_t`, which allows boards up to 32×32:

- `cells[r]`: a set bit means the cell is a cross
- `mask[r]`: a set bit means the cell is filled

Transposed copies (`cellsT`, `maskT`) are kept in sync on every placement, so **columns are checked with exactly the same bitwise code as rows**. Validity checks come down to a few operations, for example:

- three crosses in a row: `row & (row >> 1) & (row >> 2)`
- too many of one symbol: `std::popcount(row) > n/2`

### Solvers

| Solver | Approach |
|---|---|
| `BacktrackSolver` | The baseline. A plain depth-first search over cells in reading order, pruning invalid states, capped at 1,000,000 calls. |
| `DeductiveSolver` | Applies logical rules repeatedly until it solves the board, gets stuck or hits a contradiction. It records every placement so they can be undone. |
| `HybridSolver` | Deduces first. When stuck, it branches on the empty cell whose row and column have the fewest free cells, trying first the symbol those lines have fewer of. Then it deduces again. On failure it undoes everything it placed. |

### Deduction rules

Each rule runs across every row and column. It works with bit shifts on whole lines rather than looping over cells, and skips lines that are already full.

- **Adjacent pairs**: `XX` forces an `O` on both sides (and the same with the symbols swapped).
- **Separated pairs**: `X.X` forces the gap to be `O`.
- **Full line**: once a line has `n/2` of one symbol, every remaining cell must be the other.
- **Required cells**: splits a line into blocks of empty cells. For each block it works out the minimum number of each symbol the block must hold, given its length and the symbols at its ends. When those minimums use up the line's quota, every block must hold exactly its minimum. A block that needs none of a symbol is filled with the other one. A block with only one valid arrangement, such as `X|OOXOO|X`, is filled in full.

## Building

Requires CMake 3.20+ and a C++20 compiler.

```sh
cmake -S . -B build
cmake --build build
```

The build defaults to `Release` with `-Wall -Wextra`.

## Usage

```sh
build/solver <puzzle file> [warm-up runs] [timed runs]
```

```sh
build/solver tests/extra_hard.txt               # solve once
build/solver tests/extra_hard.txt 1000 100000   # benchmark
```

The defaults are 0 warm-up runs and 1 timed run. The program prints the puzzle, then the solved grid as coloured blocks in the terminal (blue = `X`, white = `O`, grey = empty), then the average time per solve.

### Puzzle file format

The first line is the grid size. Each following line is one row, using `X`, `O` and `.` for an empty cell:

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

Setup: Apple Clang, CMake Release build (`-O3`), on an Apple Silicon MacBook Air. Hybrid times are averages over 100,000 solves after 1,000 warm-up runs. Every solution was checked independently against the puzzle's rules and its given cells.

| Test | Size | Hybrid: time per puzzle | Hybrid: calls | Backtracking: calls |
|---|---|---|---|---|
| `easy.txt` | 6×6 | 0.85 µs | 1 | 288 |
| `medium.txt` | 10×10 | 2.3 µs | 1 | 1,866 |
| `hard.txt` | 14×14 | 8.9 µs | 1 | gave up at 1,000,000 |
| `extra_hard.txt` | 18×18 | 17.6 µs | 3 | gave up at 1,000,000 |
| `impossible.txt` | 32×32 | not solved yet | | |

A call count of 1 means the puzzle was solved by deduction alone, with no guessing.

### Development notes

- The first hybrid version needed **84 calls** on hard and **4** on extra hard.
- Fixing the naughts deduction let deduction alone solve the hard puzzle.
- Adding the required-cells rule brought extra hard down to 1 call. However, two of its forced-pattern cases turned out to be **unsound**: they forced one arrangement when a block had several valid ones. They were corrected or removed, so extra hard now takes 3 calls, but every deduction is correct.
- `boardMask()` computed `(1 << n) - 1`, which is **undefined behaviour** at `n = 32` because it shifts a 32-bit value by 32. On ARM the shift wraps, which gives a mask of 0 and silently switches off every deduction rule on 32×32 boards. It now shifts an all-ones value right by `32 - n` instead.

## Roadmap

- Solve the 32×32 `impossible.txt` puzzle, with stronger deduction rules and/or better branching.
- Add brute-force unit tests for each deduction rule: for small blocks, list every valid arrangement and check that each cell the rule places is the same in all of them.
- Optional rule: no two rows or columns may be identical (part of standard Takuzu).
- Split the code into header and source files.
