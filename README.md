# Chimney Dash

A Christmas game for 8–12 year olds. Santa's sleigh flies down a snowy street at night, and you drop presents down the chimneys of the houses with a star over them. It's built for phones but works on desktop too.

## Play

Open `index.html` in a browser. There's nothing to build or install. The page loads [three.js](https://threejs.org/) from a CDN, so it needs an internet connection.

| Action | Touch | Keyboard |
|---|---|---|
| Move between left rooftops, street and right rooftops | Swipe left or right | ← → (or A / D) |
| Drop a present | Tap | Space (or ↑ / ↓) |
| Pick a speed on the start screen | Tap Easy, Medium or Fast | 1, 2, 3 |

When you're over a rooftop, a ring shows where a present would land. It turns **green** over a chimney that wants a present and **gold** for a perfect drop.

## Scoring

- Chimney delivery: 100 points; perfect (dead centre): 150
- Deliveries in a row raise a multiplier, up to ×4
- Landing on the roof instead: 25 ("Close!")
- Candy canes over the street: 10 each
- Hitting a bird knocks a present out of your sack and resets the multiplier
- At the end of the street you get 0–3 stars, based on how many starred houses got a present

There's no game over partway through: every street can be finished.

## Speeds

| | Easy | Medium | Fast |
|---|---|---|---|
| Sleigh speed | 8.5 | 13 | 17 |
| Houses per side | 13 | 18 | 22 |
| Birds | 3 | 6 | 9 |
| Chimney hit radius | 1.3 | 1.0 | 0.9 |

These live in the `SPEEDS` table near the top of the script in `index.html`. House spacing and the share of houses wanting presents are in `LEVEL`.

## How it's built

Everything is in `index.html`: plain HTML, CSS and JavaScript, using three.js for the 3D.

- **Models** are built in code from simple shapes, so there are no image or model files. Each house is merged into two meshes, and trees, fences, lamps and fairy lights are instanced, which keeps draw calls low on phones.
- **Effects** come from small shaders: the sky with its northern lights, snow glints and chimney smoke. Soft ground shadows and pools of window light are cheap textured decals.
- **Sound effects** are synthesised with the Web Audio API.
- **Best scores and the last speed you picked** are saved in the browser's `localStorage`.
