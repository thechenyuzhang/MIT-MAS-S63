# Recreating the Past • Two p5.js studies

Two short sketches explore how simple rules change a composition. The John Whitney study moves ten outlined squares over a yellow field. The Vera Molnar study draws a color grid once and stops.

![A frame of the moving square composition](docs/previews/moving-squares.png)

![A run of the color grid](docs/previews/color-grid.png)

## How it works

Inspect [the motion loop](John%20Whitney/sketch.js) and [the grid](Vera%20Molnar/sketch.js). Both pages include their own p5 library. The unused sound add-on is omitted so a missing audio worklet cannot block the canvas.

From the repository root, serve the files locally and open [the Whitney page](John%20Whitney/index.html) or [the Molnar page](Vera%20Molnar/index.html) on port 8000. Change `numSquares` in the first sketch or `grid` in the second and reload.

## Local setup

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## Results and limits

Chromium rendered both canvases offline. The motion study produced an 800 by 600 canvas and the grid an 800 by 800 canvas, both with multiple pixel colors.
