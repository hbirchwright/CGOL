# CGOL

Browser-based HashLife simulator for Conway's Game of Life with drag-and-drop logic gates.

**Live demo:** https://hbirchwright.github.io/CGOL/index.html

## Features
- HashLife engine (memoized quadtree) for fast simulation of large, repetitive patterns
- Drag-and-drop gates on a 150-cell tile grid, with rotation and port alignment
- Input bit streams and output probes, read once per 60-generation clock cycle
- Drop your own `.rle` files onto the page to add parts
- Single `index.html`, no dependencies

## Usage
1. Drag an **Input**, a gate (for example `not-e-e`) and a **Probe** onto the grid so that the green input ports and orange output ports meet between neighbouring tiles.
2. Select an Input and type a bit string, such as `1011`, to set its signal.
3. Press **Build & run** and watch the probe readings under the Probe tile.

Controls: **R** rotates the selected part, **Del** removes it, double-click toggles it on or off, and the mouse wheel zooms.

## Credits
A huge thank you to:

[Nicholas Carlini](https://nicholas.carlini.com/writing/2022/multiplexing-circuits-game-of-life.html), for his writings and research on logic gates and circuits in Conway's Game of Life.

Mario Carneiro, Andreas Lööw, and @myreen, for their work and [Logic Gate Designs](https://github.com/CakeML/game-of-life).

Built with the help of [Claude](https://claude.ai) (Anthropic).
