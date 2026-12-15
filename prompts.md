# Prompts: build your own Bayline

Short prompts for an AI coding agent, one for each part of the page, in the order to paste them.
They say what to build and how it should feel. The details are yours to decide, so your site
will not be a copy.

**Tips**

- Paste the master brief first, then one prompt at a time, and check the result before the next.
- Give the agent the matching screenshot from the table below.
- Look at every step on a laptop and on a phone.
- For the hard parts, give the agent the matching section of [pseudocode.md](pseudocode.md).

## What you need to bring

| What | Details |
|---|---|
| Car models | Seven 3D cars. Free models or generated ones, prepared in Blender (prompt 5). |
| Stunt photos | A set of free photos of cars sliding, credited to their makers. |
| Films | A few short car films, all cut to the same length. |
| Typeface | One family with a width axis. Bayline uses Archivo. |

## Contents

| # | Prompt | Screenshot |
|---|---|---|
| 0 | [Master brief](#0-master-brief-paste-this-first) | [01-hero.jpg](screenshots/01-hero.jpg) |
| 1 | [Cars, paints and design](#1-cars-paints-and-design) | · |
| 2 | [Smooth scroll and one 3D canvas](#2-smooth-scroll-and-one-3d-canvas) | · |
| 3 | [Preloader: the logo that parks in the bar](#3-preloader-the-logo-that-parks-in-the-bar) | · |
| 4 | [Header: the narrow bar](#4-header-the-narrow-bar) | · |
| 5 | [Car models you can repaint](#5-car-models-you-can-repaint) | · |
| 6 | [Showroom: outside and the opening](#6-showroom-outside-and-the-opening) | [01-hero.jpg](screenshots/01-hero.jpg) |
| 7 | [Showroom: walking the hall](#7-showroom-walking-the-hall) | [02-hall.jpg](screenshots/02-hall.jpg) |
| 8 | [One car up close](#8-one-car-up-close) | [04-studio.jpg](screenshots/04-studio.jpg) |
| 9 | [0 to 100](#9-0-to-100) | [07-race.jpg](screenshots/07-race.jpg) |
| 10 | [Wind tunnel](#10-wind-tunnel) | [08-wind-tunnel.jpg](screenshots/08-wind-tunnel.jpg) |
| 11 | [Stunts](#11-stunts) | [10-stunts.jpg](screenshots/10-stunts.jpg) |
| 12 | [Films](#12-films) | [12-films.jpg](screenshots/12-films.jpg) |
| 13 | [All seven](#13-all-seven) | [13-all-seven.jpg](screenshots/13-all-seven.jpg) |
| 14 | [Book a drive](#14-book-a-drive) | [15-book.jpg](screenshots/15-book.jpg) |
| 15 | [The end](#15-the-end) | [17-the-end.jpg](screenshots/17-the-end.jpg) |
| 16 | [Final check](#16-final-check) | · |

---

## 0. Master brief (paste this first)

```text
Build a one-page 3D showroom for a collection of seven cars, as a portfolio concept. Say clearly
that it is unofficial and has no link to any car maker.

Page order: a short logo preloader, a narrow header, the showroom (outside, then inside with one
bay per car, and any car up close), a 0 to 100 race, a wind tunnel, a stunt photo slide, a strip
of short films, all seven cars from above, a demo booking form, and a playful footer.

Stack: Next.js, React, three.js, GSAP with ScrollTrigger, Lenis. Plain CSS, one file per part.
Use one WebGL canvas behind the page for all the 3D. Dark night look, one accent colour, one
wide typeface. It must work on phones, with reduced motion, and without WebGL.

Set up the project and an empty page with these sections. Wait for the next prompt.
```

---

## 1. Cars, paints and design

```text
Put the seven cars in one data file: maker, name, a one-line story, a few real figures from the
maker, and a handful of paints for each car. A paint picked anywhere on the page should stay the
car's paint everywhere. Then set up the design: a dark and a light ground, one accent colour,
one wide typeface for headlines, one easing for all motion.
```

---

## 2. Smooth scroll and one 3D canvas

```text
Add smooth scrolling for the mouse wheel and leave touch scrolling to the phone. Draw all 3D with
one canvas fixed behind the page: each 3D section only holds an empty window, and its scene is
drawn into it. Build the scenes in the background while the visitor looks at the first section,
so nothing stutters later. If frames come late, lower the sharpness a little.
```

---

## 3. Preloader: the logo that parks in the bar

```text
A plain dark screen with one small logo of a car. Make the logo come to life in a few lively
moves while the page loads, and show the loading in the logo itself. When it is done, the logo
drives up and parks in its place in the header, and the screen folds away. Keep it smooth while
the 3D loads behind it. Let visitors skip it.
```

---

## 4. Header: the narrow bar

```text
A narrow bar, centred, only as wide as its content: logo, links to the sections, a sound button
and one main button. Show which section you are in with a small animated touch that suits a
showroom. Hide the bar when the visitor scrolls down and bring it back on the way up. On phones,
open the links in a full-screen menu.
```

---

## 5. Car models you can repaint

```text
Prepare the seven car models for the web. Separate wheels, paint, glass and lamps, and name every
part by what it is made of, so the site can pick the material from the name. Keep the paint's
shading but not its colour, so any colour can be put on it. Make a lighter copy for cars that
are far away or small. Never ship the heavy originals.
```

---

## 6. Showroom: outside and the opening

```text
The first screen: a showroom building at night with the seven cars waiting outside, the site's
name on its front, and a button to go in. Let the visitor look around a little by dragging.
On click, the cars drive off, the front wall opens in a striking way, and the camera walks in.
It should feel like a car photo at night, not like a game.
```

---

## 7. Showroom: walking the hall

```text
Inside, the cars drive into one bay each. Scrolling or swiping walks the visitor from car to car.
Behind the car you stand at, a wall of light glows in the colour of its paint, and a card beside
it shows the name, the power and a few figures, with a "Walk around it" button. Add a small dial
along the bottom to jump to any car.
```

---

## 8. One car up close

```text
"Walk around it" brings one car to the middle and the camera round it. The visitor can drag to
turn it, zoom, and pick a few fixed views. A side panel changes the paint, the light wall behind
the car and the headlights, and shows the figures. Previous and Next go through all seven cars,
and a back button returns to the hall.
```

---

## 9. 0 to 100

```text
All seven cars race down a 3D strip, each by its maker's 0 to 100 time, in real seconds. Start it
with a row of start lamps. A board below shows each car's speed, then its time and place. Add a
button to race again. The whole race must fit one screen, on a laptop and on a phone.
```

---

## 10. Wind tunnel

```text
A dark tunnel where lines of smoke flow round a car you cannot see at first, until the car is
revealed. Scrolling brings the next car. Let the cursor or a finger steer some smoke, and add a
button that shows the air pressure on the body. Show the maker's own aerodynamic figure for each
car, and say the smoke is an illustration.
```

---

## 11. Stunts

```text
Photo cards of cars sliding, standing on a winding road without an end. The visitor throws them
with the mouse or a finger, and they slide like the cars in them, with smoke and tyre marks.
The room takes the colour of the photo in the middle. Any card opens over the whole screen.
Credit every photo on its card.
```

---

## 12. Films

```text
A rev counter as wide as the screen, with short car films where its scale would be. Scrolling
lifts the needle, and the film it stands on opens up and plays. The open film can be watched
large. Keep it light: do not let every film play at once.
```

---

## 13. All seven

```text
All seven cars in a car park, seen from above. Scrolling is the time of day: the light goes from
day to night, and the cars switch on their lights one by one. Clicking a car takes the visitor to
it in the showroom.
```

---

## 14. Book a drive

```text
A demo booking form that prints a pass. The visitor picks a car, and the stage behind it takes
the car's colour. They choose a paint, type a name and pick a day, and the pass prints with a
clear "demo, not a booking" stamp. Nothing is sent or saved.
```

---

## 15. The end

```text
The site's name as big 3D letters in a dark hall. The visitor presses anywhere, the car drives
there, and the letters it hits fall over. Count how many are down and add a button to stand them
up again. Put the credits for the models, photos and films underneath.
```

---

## 16. Final check

```text
Go through the whole page on a laptop, a small laptop, a phone upright and on its side, and a
tablet. Nothing may be cut off, nothing may stutter, and the console must stay clean. Check it
with reduced motion and without WebGL too. Then build the site as static files to host it.
```
