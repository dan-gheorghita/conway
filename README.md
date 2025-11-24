# conway.py

**Conway's Game of Life Implementation in Python**

This code simulates the Game of Life, a cellular automaton devised by the British mathematician John Horton Conway. The game is a zero-player game, meaning that its evolution is determined by its initial state, requiring no further input.

**Overview**

The game is implemented on a 2D grid, with each cell represented by a `#` (alive) or a space (dead). The game's rules are:

1. Any live cell with fewer than two live neighbors dies (underpopulation).
2. Any live cell with two or three live neighbors lives (normal life).
3. Any live cell with more than three live neighbors dies (overpopulation).
4. Any dead cell with exactly three live neighbors becomes a live cell (reproduction).

**Code Breakdown**

The code consists of the following sections:

1. **Initialization**: The game initializes a 2D grid of size `WIDTH x HEIGHT` with random cell values.