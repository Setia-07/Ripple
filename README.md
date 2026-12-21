# Ripple

A one-page website that finds the best dry route across a flooded 3x3 street grid, and shows which city services fail at your start point.

Built with plain HTML and CSS only. No JavaScript, no frameworks, no external fonts or links.

## Features

- **3x3 grid:** rows A to C, columns P to R. Pick a row and a column for the start and for the end.
- **Best route:** the shortest route (along the start row, then along the end column), or a warning if the start or end is under water.
- **Rainfall:** light, heavy or extreme rain floods more rows from the bottom.
- **Flood depth:** a gauge shows the water depth at your start point.
- **Chain reaction:** shows which services (power, pumps, signals, hospital access) fail at that depth.
- Responsive layout, keyboard-friendly, light and dark mode.

## Run it

Open `Ripple.html` in a browser.

## How it works

- Hidden radio buttons store your choices. CSS reads them with `:checked` and `:has()` and saves them as numbers (custom properties) such as `--start-row` and `--rain`.
- The route is drawn with CSS `calc()`, using those numbers for position and length. The number of roads is counted with a CSS counter.
- Rainfall floods rows from the bottom: heavy rain floods row C, extreme rain floods rows B and C. A start or end in a flooded row has no dry route.
- Depth (cm) = rainfall (mm) x 0.6 - ground height. Ground height is 90, 40 and 10 cm for rows A, B and C.
- This is a simplified model for learning, not an official warning.

## Files

| File | Purpose |
| --- | --- |
| `Ripple.html` | Page structure |
| `Ripple.css` | Styles and CSS-only interactions |
| `README.md` | This file |

## Browser support

Needs a recent browser that supports `:has()` and CSS math functions (Chrome, Edge, Safari and Firefox).
