<div align="center">

<img src="screenshots/01-hero.jpg" alt="The Bayline showroom at night with seven cars on a wet forecourt and the heading The car collection" width="100%">

# BAYLINE

### A car showroom you walk into on a web page.

A one-page 3D showroom for seven cars. You open the building, walk from bay to bay, turn and repaint any car, then watch them race, go through a wind tunnel, slide, and drive into the letters of the footer.

**[Prompts](prompts.md)** &nbsp;·&nbsp; **[Pseudocode](pseudocode.md)** &nbsp;·&nbsp; **[How we made it](how-we-made.md)** &nbsp;·&nbsp; **[Screenshots](screenshots)**

`Next.js` &nbsp; `React` &nbsp; `three.js` &nbsp; `GSAP` &nbsp; `Lenis` &nbsp; `cannon-es` &nbsp; `Plain CSS`

</div>

---

## What is in here

| File | What you get |
|---|---|
| 🧩 **[prompts.md](prompts.md)** | 48 prompts for an AI coding agent, from the master brief to the final check, in the order to paste them |
| ⚙️ **[pseudocode.md](pseudocode.md)** | The logic behind 59 moving parts, in plain steps |
| 📖 **[how-we-made.md](how-we-made.md)** | The whole story: decisions, design, models, speed, phones, testing |
| 🖼️ **[screenshots](screenshots)** | 17 screens in full size |

> **The source code is private and is not in this repo.** Everything here is for building your own version.

---

## The page in one scroll

<div align="center">

**Logo film** &nbsp;→&nbsp; **Open the showroom** &nbsp;→&nbsp; **Walk the seven bays** &nbsp;→&nbsp; **Turn and repaint a car** &nbsp;→&nbsp; **0 to 100** &nbsp;→&nbsp; **Wind tunnel** &nbsp;→&nbsp; **Throw the stunt cards** &nbsp;→&nbsp; **Rev counter of films** &nbsp;→&nbsp; **Day to night** &nbsp;→&nbsp; **Print a pass** &nbsp;→&nbsp; **Knock the letters down**

<table>
<tr>
<td align="center" width="280"><h2>7</h2>cars</td>
<td align="center" width="280"><h2>34</h2>paints to try</td>
<td align="center" width="280"><h2>5</h2>views of each car</td>
</tr>
<tr>
<td align="center"><h2>420</h2>lines of smoke</td>
<td align="center"><h2>14</h2>cards to throw</td>
<td align="center"><h2>1</h2>canvas for all the 3D</td>
</tr>
</table>

</div>

---

## Take the tour

### 1. Walk in

<img src="screenshots/02-hall.jpg" alt="Inside the hall, light walls glowing in the colours of the seven cars" width="100%">

<img src="screenshots/03-bay.jpg" alt="The Porsche 911 in its bay in front of a yellow light wall, with its horsepower on a rolling counter" width="100%">

A small logo drives up and parks in the header. Click the building: the cars pull away, the front wall turns blade by blade and folds aside, and you walk in while the cars race back into their bays. Scroll or swipe from car to car. Behind each one a wall of light opens in the colour of its paint, and its horsepower rolls up on a mileage counter.

<sub>Build it: [prompt 11](prompts.md#11-preloader-one-small-logo-that-parks-in-the-bar), [18](prompts.md#18-showroom-outside-the-building-at-night), [20](prompts.md#20-opening-the-showroom-cars-drive-off-the-wall-folds-open), [22](prompts.md#22-inside-the-hall-seven-bays-and-walking-between-them), [23](prompts.md#23-light-walls-in-the-paint-colour) · How it works: [pseudocode 20](pseudocode.md#20-front-wall-blades-that-turn-and-fold-away), [23](pseudocode.md#23-walking-the-hall), [25](pseudocode.md#25-light-walls)</sub>

<br>

### 2. Walk around one car

<img src="screenshots/04-studio.jpg" alt="The Porsche 911 in Shark Blue with the paint, light wall and headlight controls beside it" width="100%">

<img src="screenshots/05-top-view.jpg" alt="The white Porsche 911 seen from straight above" width="100%">

<img src="screenshots/06-next-car.jpg" alt="The BMW i8 rolling in front of a big blue light wall after Next car" width="100%">

Any car rolls out of its bay. Drag to turn it, zoom, or pick a view: Three quarter, Front, Side, Rear or Top. Change the paint, the wall behind it and the headlights, then go on with Next car.

**Every car can wear any colour.** The model's paint picture holds only the shading, and the colour is multiplied over it. The colour you pick follows the car through the rest of the page.

<sub>Build it: [prompt 15](prompts.md#15-preparing-the-car-models-so-every-car-can-be-repainted), [26](prompts.md#26-one-car-up-close-views-drag-and-zoom), [27](prompts.md#27-paint-light-wall-and-headlights) · How it works: [pseudocode 15](pseudocode.md#15-repainting-colour-over-a-shading-picture), [30](pseudocode.md#30-walking-round-one-car), [31](pseudocode.md#31-views-drag-and-zoom)</sub>

<br>

### 3. 0 to 100

<img src="screenshots/07-race.jpg" alt="Seven cars racing down a light strip, with times and places on the board below" width="100%">

Five red lamps, then all seven leave together. Each car runs by its maker's own 0 to 100 time, in real seconds, from 2.3 s for the Chiron to 4.5 s for the M2.

<sub>Build it: [prompt 29](prompts.md#29-0-to-100-the-page-the-lamps-and-the-board), [30](prompts.md#30-0-to-100-the-race-strip) · How it works: [pseudocode 32](pseudocode.md#32-0-to-100-one-curve-for-seven-cars), [35](pseudocode.md#35-0-to-100-fitting-the-strip-to-the-screen)</sub>

<br>

### 4. Wind tunnel

<img src="screenshots/08-wind-tunnel.jpg" alt="Lines of smoke flowing round a red Ferrari SF90 in a dark blue tunnel" width="100%">

<img src="screenshots/09-pressure.jpg" alt="The Porsche 911 with the air pressure on its body shown in red and blue" width="100%">

Smoke flows round a car you cannot see yet, until a front of light paints it in. Scroll for the next of four cars, steer a plume with the cursor, or show the air pressure on the body. The smoke follows a flow simulation run beforehand on each car's own model.

<sub>Build it: [prompt 31](prompts.md#31-wind-tunnel-baking-the-air-beforehand), [32](prompts.md#32-wind-tunnel-the-scene-and-the-smoke), [33](prompts.md#33-wind-tunnel-four-cars-painted-by-the-wind) · How it works: [pseudocode 36](pseudocode.md#36-wind-tunnel-making-the-air-offline), [38](pseudocode.md#38-wind-tunnel-tracing-a-thread-of-smoke), [41](pseudocode.md#41-wind-tunnel-pressure-colours)</sub>

<br>

### 5. Sideways

<img src="screenshots/10-stunts.jpg" alt="Photo cards of drifting cars on a winding road under the word Sideways" width="100%">

<img src="screenshots/11-stunt-open.jpg" alt="One stunt photo opened over the whole screen: a BMW M5 smoking its tyres on a mountain road" width="100%">

Fourteen stunt photos on cards along a road without an end. Throw them and they slide like the cars in them: tails swing out, tyres smoke and leave marks, and the room takes the colour of the middle photo. Any card opens over the whole screen, with depth and drifting smoke.

<sub>Build it: [prompt 35](prompts.md#35-stunts-the-endless-road-of-cards), [36](prompts.md#36-stunts-depth-and-smoke-in-every-photo), [37](prompts.md#37-stunts-throwing-tails-marks-and-smoke) · How it works: [pseudocode 45](pseudocode.md#45-stunts-the-tail-swing), [49](pseudocode.md#49-stunts-depth-and-moving-smoke-in-a-photo)</sub>

<br>

### 6. Idle to redline

<img src="screenshots/12-films.jpg" alt="A rev counter whose scale is seven short films, with the tunnel film open at 3,000 r/min" width="100%">

A rev counter as wide as the screen, with seven short films for its scale. Scrolling lifts the needle, and the film under it opens like a fan. Seven films, but never more than two videos playing.

<sub>Build it: [prompt 39](prompts.md#39-films-the-rev-counter-of-short-films), [40](prompts.md#40-films-the-fan-the-large-view-and-seven-films-for-the-price-of-two) · How it works: [pseudocode 51](pseudocode.md#51-the-needle), [53](pseudocode.md#53-one-sheet-for-all-closed-films)</sub>

<br>

### 7. All seven

<img src="screenshots/13-all-seven.jpg" alt="The seven cars from above in daylight, with All seven in big letters" width="100%">

<img src="screenshots/14-all-seven-night.jpg" alt="The same car park at night, each car lit by its own headlights" width="100%">

The seven cars in a car park, seen from above. Scrolling is the time of day: the sun sets, then each car lights up its own name. Click a car to see it up close.

<sub>Build it: [prompt 42](prompts.md#42-all-seven-day-to-night-in-the-car-park) · How it works: [pseudocode 54](pseudocode.md#54-a-window-on-the-ground), [55](pseudocode.md#55-sun-and-lamps-from-the-scroll)</sub>

<br>

### 8. Take one out

<img src="screenshots/15-book.jpg" alt="The booking stage in lime green with the Maserati GT2 Stradale and a paper pass" width="100%">

<img src="screenshots/16-pass.jpg" alt="The finished pass for the Porsche 911, stamped Demo pass, not a booking" width="100%">

Pick a car and the whole stage takes its colour. Choose a paint, a name and a day, and the pass prints, the stub tears off and the car drives away. It is a demo: nothing is sent or saved.

<sub>Build it: [prompt 43](prompts.md#43-book-a-drive-the-stage-that-takes-the-cars-colour), [44](prompts.md#44-book-a-drive-printing-the-pass) · How it works: [pseudocode 56](pseudocode.md#56-the-wall), [57](pseudocode.md#57-making-the-pass)</sub>

<br>

### 9. The end

<img src="screenshots/17-the-end.jpg" alt="A lime green GT2 knocking over the 3D letters of BAYLINE, with 3 of 7 down" width="100%">

The name as seven loose letters in a dark hall. Press anywhere and the car drives there, and whatever it hits falls over. The credits are also the list of cars you can drive.

<sub>Build it: [prompt 45](prompts.md#45-the-end-seven-letters-in-a-dark-hall), [46](prompts.md#46-the-end-drive-into-the-letters) · How it works: [pseudocode 58](pseudocode.md#58-driving-to-a-point), [59](pseudocode.md#59-letters-that-fall-over)</sub>

---

## Light enough for the web

| | Before | After |
|---|:---:|:---:|
| One generated car model | 142 MB | **2.3 to 2.7 MB** |
| Longest pause, first visit to the booking section | 340 ms | **about 200 ms** |

The 3D rooms are built while you look at the showroom, so each one is ready before you reach it. How that works is in [how-we-made.md](how-we-made.md#6-keeping-it-smooth).

---

## Build your own

1. **Collect your models, photos and films.** The list is at the top of [prompts.md](prompts.md).
2. **Paste the master brief** into your AI coding agent. It sets the rules for the whole project.
3. **Go prompt by prompt,** in order. Give the agent the matching screenshot each time.
4. **Keep [pseudocode.md](pseudocode.md) in the project,** so the agent can look up the hard parts.
5. **Check every step** on a laptop and on a phone before you paste the next prompt.

It does not have to be cars. Watches, sneakers, bikes or guitars work the same way: good models, one canvas, and a room to walk through.

<div align="center">
<br>

**Start here → [prompts.md](prompts.md)**

<br>

<sub>Bayline is an unofficial portfolio concept with no link to any car maker. The car names and badges belong to their makers.</sub>

</div>
