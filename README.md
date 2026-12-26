# ÷2 DigiPlay 🎮

**DigiPlay** is a tactile, kinetic number-puzzle web game where numbers behave like physical blocks that split, extrude, and pop with spring physics and procedural Web Audio sound effects.

▶ **Play Live:** https://kgoutham05.github.io/digiplay/

---

## Game Modes

1. **Grid Fill (Halving Puzzle)**
   - Swipe or tap numbers greater than `1` to split them in half into adjacent empty squares until every tile on the grid is filled.
   - Features 6 progressive levels with obstacle tiles, move tracking, undo support, and deadlock detection.

2. **Poly-Split (Shape & Vector Division)**
   - Extrude composite numbers into polyomino formations (`2×2`, `Line`, `L-Shape`, and `Half`) with rotation and live ghost previews to match target silhouettes across 5 levels.

---

## Tech Stack
- **Frontend:** Vanilla HTML5, CSS3 (Grid, Custom Properties, Spring Keyframe Animations), and ES6+ JavaScript.
- **Audio:** Zero-dependency procedural sound synthesizer powered by the **Web Audio API**.
- **Architecture:** Single-file, offline-ready bundle (`index.html`) with no build steps required.

---

## Run Locally

No build tools or dependencies are required—simply open `index.html` in any modern desktop or mobile browser, or clone the repository:

```bash
git clone [https://github.com/kgoutham05/digiplay.git](https://github.com/kgoutham05/digiplay.git)
cd digiplay
```

---

## Future Development Roadmap

- [x] Core **Grid Fill** mode (6 progressive levels)
- [x] Core **Poly-Split** mode (5 progressive levels with ghost previews)
- [x] Procedural Web Audio sound effects & mute toggle
- [ ] Additional game modes (*Merge & Pop*, *Prime Shatter*, *Balance Scale*)
- [ ] Procedural endless level generator & daily challenges
- [ ] Custom level editor & shareable URL seeds
- [ ] Local high-score & star rating persistence (`localStorage`)

---

## Acknowledgments
- **Game Concept & Direction:** Created by **kgoutham05**.
- **AI-Assisted Development:** Prototyped and structured in collaboration with **Google Gemini** (game design framework, procedural Web Audio synthesis, and initial HTML5/CSS/JS implementation).

---

## License
Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.
