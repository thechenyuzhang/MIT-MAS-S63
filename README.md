# Recreating the Past · One rule in motion, one held still

In Zach Lieberman's studio course at MIT, I used p5.js to study how artists build rhythm from repeated shapes. I gave one sketch a clock and stopped the other after a single frame. Looking at them together helped me see how much variation can come from a rule that never changes.

| John Whitney study | Vera Molnar study |
|---|---|
| ![Outlined squares in motion](docs/previews/moving-squares.png) | ![One rendering of the color grid](docs/previews/color-grid.png) |
| Ten outlines move over a yellow field. A still captures one instant. | The grid is drawn once. Reloading gives another opportunity to inspect the rule. |

## John Whitney · Let each outline keep its own time

The [reference noted in the sketch](https://archive.org/details/196175JohnWhitneyAnthology) starts at about 19:55 in the anthology. For my [motion study](John%20Whitney/sketch.js), ten squares move across an 800 × 600 field. Each has a separate speed for translation and another for changes in size. Clearing the yellow background every frame lets an overlap disappear as quickly as it forms.

Try setting `sizeSpeed` to zero in `generateSquares`. The outlines still bounce off the edges. Watch an overlap and ask how much of the apparent motion came from expansion.

## Vera Molnar · Put the variation inside the grid

In the [grid study](Vera%20Molnar/sketch.js), an 800 × 800 canvas has six positions on each axis. Each of the 36 centers receives one color and seven irregular quadrilaterals. The drawing stops after **252 outlines**. The corners vary inside their quadrants while the centers stay fixed.

Change the spread `d` while keeping `grid` fixed. A smaller spread exposes more of the lattice. To compare the same random draws across edits, put `randomSeed(1)` at the start of `draw()`. This is a suggested experiment. The saved sketch samples a new composition on reload.

These are studies of compositional ideas. The specific motion rules and counts describe the programs here.

<details>
<summary>Open both sketches locally and find the additional studies</summary>

Both pages include a local copy of p5.js. Start a local server at the repository root.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the moving squares](http://127.0.0.1:8000/John%20Whitney/) or [the color grid](http://127.0.0.1:8000/Vera%20Molnar/) in a browser. The corresponding [motion page](John%20Whitney/index.html) and [grid page](Vera%20Molnar/index.html) select their own scripts. Chromium rendered both canvases offline. That check covered canvas size and color variation.

The Whitney folder also contains a [name animation](John%20Whitney/name.js) with a [recorded preview](https://github.com/user-attachments/assets/b0d669e5-a960-47b8-85d5-0c19ae2d6046) and a [rotating cube sketch](John%20Whitney/rotating-cube.js). The name study loads a remote font. See the [p5.js guide for VS Code](https://p5js.org/tutorials/setting-up-your-environment/#vscode) for editor setup.

</details>
