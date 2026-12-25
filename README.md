# Maze Maverick

A Windows console-based numeric maze puzzle game written in **C++**. The player navigates from the top-left cell to the bottom-right cell of an integer grid, avoiding `0` obstacles, so that the path length equals `rows + cols - 2` and the sum of visited numbers matches the target value in the final cell.

## Features

- **Map Generation:** Creates custom-sized grids with non-zero integers (`-3` to `2`), random `0` blocks, and a guaranteed solvable target sum, then saves maps to `maps.txt`.
- **Interactive Gameplay:** Play saved maps step-by-step (`r`, `l`, `u`, `d`) with live green path highlighting, boundary and obstacle checks, play-time tracking, and automatic win/loss validation.
- **Maze Solver:** Highlights a valid solution path directly on the grid.
- **History & Rankings:** Logs games to `history.txt` and displays the last 10 games (`History`), per-user stats (`User info`), and a top-3 `Leaderboard` ranked by wins and total play time.

## Build & Run

> **Note:** Requires Windows (`<windows.h>`, `<conio.h>`) and a GCC/MinGW compiler (`g++`).

```bash
git clone https://github.com/ParmisMiremadi/maze-maverick.git
cd maze-maverick
g++ main.cpp -o maze_maverick.exe
./maze_maverick.exe
```

## Team

Developed as an Introduction to Programming (C++) course project:

- **Mahshid Rajabi Rad** ([@mah05rad](https://github.com/mah05rad))
- **Parmis Miremadi** ([@ParmisMiremadi](https://github.com/ParmisMiremadi))
