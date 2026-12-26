# Contributing to DigiPlay

Thanks for helping expand **DigiPlay**! Because the game runs without a build step, testing changes is immediate.

## How to Add a New Level

1. Open `index.html` and locate the level arrays in the `<script>` section:
   * `GRID_FILL_LEVELS` for **Mode 1: Grid Fill**
   * `POLY_SPLIT_LEVELS` for **Mode 2: Poly-Split**
2. Append a new level object following this schema:

```javascript
{
  size: 5, // Grid dimensions (size x size)
  hint: "Short instructional tip shown above the board.",
  walls: [[0, 0], [4, 4]], // Blocked [row, col] coordinates
  targets: [[1, 1], [1, 2], [2, 1], [2, 2]], // Poly-Split only: target silhouette cells
  seeds: [[1, 1, 16]] // Starting tiles as [row, col, value]
}
```

3. **Solvability Rule for Grid Fill:** The sum of all starting `seeds` values plus the number of `walls` must equal `size × size` (since every `1` occupies one square at completion).
4. Open `index.html` in your browser, play through the new level from start to finish, and verify Undo (`↩`) and Reset (`↻`) work cleanly.

## AI-Assisted Development
AI coding agents and assistants (such as **Google Gemini**) are welcome for generating new level layouts, prototyping game modes, and refactoring code. Before committing AI-generated changes to `kgoutham05/digiplay`:
- Play-test every modified or added level in the browser to confirm solvability.
- Verify that animations, touch gestures, and Web Audio sound effects work without console errors.
- Optionally credit the assistant in your commit message trailer (e.g., `Assisted-by: Google Gemini`).

## Pull Request Checklist
- [ ] Tested on both desktop (mouse click/drag) and mobile viewport (touch gestures)
- [ ] Confirmed Web Audio sound effects trigger properly without console errors
- [ ] Preserved the existing minimalist UI layout and color tokens
