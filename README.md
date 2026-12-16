# Recreating the Past · Two p5.js studies

What changes when the rule that draws a picture keeps running? These course sketches explore two different answers with squares, color and repetition.

| John Whitney study | Vera Molnar study |
|---|---|
| ![Outlined squares in motion](docs/previews/moving-squares.png) | ![One rendering of the color grid](docs/previews/color-grid.png) |
| Ten outlines move over a yellow field. A still captures one instant. | The grid is drawn once. Reloading gives another opportunity to inspect the rule. |

These sketches come from Zach Lieberman's Recreating the Past course at MIT. The exercise is to identify an artist's compositional rule, express it in a small program and see which visual properties survive a change to that rule.

## Implementation

Inspect [the motion loop](John%20Whitney/sketch.js) and [the grid](Vera%20Molnar/sketch.js). Both pages include their own p5 library. The unused sound add-on is omitted so a missing audio worklet cannot block the canvas.

From the repository root, serve the files locally and open [the Whitney page](John%20Whitney/index.html) or [the Molnar page](Vera%20Molnar/index.html) on port 8000. Change `numSquares` in the first sketch or `grid` in the second and reload.

## Run locally

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## Verification and limits

Chromium rendered both canvases offline. The motion study produced an 800 by 600 canvas and the grid an 800 by 800 canvas, both with multiple pixel colors.

Try changing one parameter and keeping a before-and-after frame. For the moving squares, capture both frames at a comparable point in the motion. For the grid, distinguish a change in density from the variation between runs.
