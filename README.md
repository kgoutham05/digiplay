# DigiPlay 🎮

**DigiPlay** is a tactile, kinetic number-puzzle web game where numbers behave like physical blocks that split, extrude, and pop with spring physics and procedural Web Audio sound effects.

## Game Modes

1. **Grid Fill (Halving Puzzle)**
   - Swipe or tap numbers greater than `1` to split them in half into adjacent empty squares until every tile on the grid is filled.
   - Features 6 progressive levels with obstacle tiles, move tracking, undo support, and deadlock detection.

2. **Poly-Split (Shape & Vector Division)**
   - Extrude composite numbers into polyomino formations (`2×2`, `Line`, `L-Shape`, and `Half`) with rotation and live ghost previews to match target silhouettes across 5 levels.

## Run Locally

No build tools or dependencies are required—simply open `index.html` in any modern desktop or mobile browser.

## Future Development Roadmap

- [ ] Additional game modes (*Merge & Pop*, *Prime Shatter*, *Balance Scale*)
- [ ] Procedural endless level generator & daily challenges
- [ ] Custom level editor & shareable URL seeds
- [ ] Local high-score & star rating persistence (`localStorage`)
