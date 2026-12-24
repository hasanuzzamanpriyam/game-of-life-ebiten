# Game of Life Experiment

A Go implementation of [Conway's Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life) using the [Ebiten](https://ebiten.org/) game library.

## About

This is a small experiment rendering Conway's Game of Life cellular automaton in a window. Cells are randomly initialized, evolve according to the classic rules, and are drawn as yellow squares on a blue background.

## Project Structure

```
game-of-life-ebiten/
├── main.go   # Application entry point (Game of Life logic + Ebiten rendering)
├── go.mod    # Go module definition
└── go.sum    # Dependency checksums
```

## Requirements

- Go 1.22 or higher

## Installation & Usage

1. **Clone the repository**

```bash
git clone https://github.com/hasanuzzamanpriyam/game-of-life-ebiten.git
cd game-of-life-ebiten
```

2. **Run the application**

```bash
go run main.go
```

A window titled "Game of Life" will open showing a 300×300 grid (scaled 2×) where live cells appear yellow on a blue background. The simulation updates automatically every 20 frames.

## How It Works

- Grid size: 300 × 300 cells
- Render scale: 2× (600 × 600 window)
- Initial state: cells randomly alive or dead
- Update rule (classic Game of Life):
  - A dead cell with exactly 3 live neighbors becomes alive.
  - A live cell with fewer than 2 or more than 3 live neighbors dies.
  - Otherwise, the cell's state is preserved.
- Colors: blue background (`RGBA{69, 145, 196, 255}`), yellow live cells (`RGBA{255, 230, 120, 255}`)

## Dependencies

- [github.com/hajimehoshi/ebiten v1.12.12](https://github.com/hajimehoshi/ebiten) — simple 2D game library for Go

## License

This project is open-source and available for personal and educational use.
