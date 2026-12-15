# Prompts: build Bayline section by section

These are the prompts for an AI coding agent, in the order to paste them. Each one builds one part
of the page, from the empty project to the footer. The numbers in them are the ones the finished
site uses, so you can rebuild it closely or change them to taste.

**Tips**

- Paste the master brief first, then one prompt at a time. Let the agent finish and check the
  result before you paste the next one.
- Give the agent the matching screenshot from the contents table. It says more than words about
  the look.
- After every prompt, look at the page on a laptop and on a phone, upright and on its side.
- The hardest moving parts have a matching section in [pseudocode.md](pseudocode.md). The prompts
  name it, so you can paste that section along with the prompt.
- Change the cars, colours and texts to your own. The structure works for any collection.

## What you need to bring

An agent can write the code, the building, the light and the sounds. It cannot make these:

| What | Details |
|---|---|
| Car models | Seven 3D cars. Here: two free models under CC BY 4.0 and five generated with Tripo, about 142 MB each in one piece. Each is cut up and lightened to five files (prompts 15 to 17). |
| One car side picture | About 1560 x 640 with the background removed, to trace the logo from (prompt 10). |
| Stunt photos | 14 photos of cars sliding, about 3000 px wide. Here: free photos from Unsplash and Pexels, each credited on its card. |
| Films | 7 short clips. Each is cut to exactly 10 seconds and saved at 1600 x 900 and 960 x 540. Here: free films from Mixkit and Wikimedia Commons. |
| Typeface | Archivo with its width axis, from Google Fonts. |
| Tools | Blender for the models, ffmpeg for the films, Python with NumPy and SciPy for the wind tunnel's air, Chrome on a computer with a good graphics card, a depth model for the photos. |

## Contents

| # | Prompt | Screenshot |
|---|---|---|
| 0 | [Master brief (paste this first)](#0-master-brief-paste-this-first) | [01-hero.jpg](screenshots/01-hero.jpg) |
| 1 | [The data: seven cars in one file](#1-the-data-seven-cars-in-one-file) | · |
| 2 | [The data: paints and the light behind them](#2-the-data-paints-and-the-light-behind-them) | · |
| 3 | [Design tokens and type](#3-design-tokens-and-type) | · |
| 4 | [Smooth scroll, screen shapes and a tiny store](#4-smooth-scroll-screen-shapes-and-a-tiny-store) | · |
| 5 | [One 3D canvas behind the whole page](#5-one-3d-canvas-behind-the-whole-page) | · |
| 6 | [Building rooms without a stutter](#6-building-rooms-without-a-stutter) | · |
| 7 | [Keeping it smooth: sharpness and even frames](#7-keeping-it-smooth-sharpness-and-even-frames) | · |
| 8 | [Sound without audio files](#8-sound-without-audio-files) | · |
| 9 | [Buttons that turn over in slats](#9-buttons-that-turn-over-in-slats) | · |
| 10 | [The logo: a car drawn as one line](#10-the-logo-a-car-drawn-as-one-line) | · |
| 11 | [Preloader: one small logo that parks in the bar](#11-preloader-one-small-logo-that-parks-in-the-bar) | · |
| 12 | [Header: the narrow showpiece bar](#12-header-the-narrow-showpiece-bar) | · |
| 13 | [Header: the line of light and the small showroom](#13-header-the-line-of-light-and-the-small-showroom) | · |
| 14 | [Header: the phone menu](#14-header-the-phone-menu) | · |
| 15 | [Preparing the car models so every car can be repainted](#15-preparing-the-car-models-so-every-car-can-be-repainted) | · |
| 16 | [One car: materials from part names, wheels, springs and lamps](#16-one-car-materials-from-part-names-wheels-springs-and-lamps) | · |
| 17 | [Lighter models for far cars, and side pictures](#17-lighter-models-for-far-cars-and-side-pictures) | · |
| 18 | [Showroom outside: the building at night](#18-showroom-outside-the-building-at-night) | [01-hero.jpg](screenshots/01-hero.jpg) |
| 19 | [Showroom outside: the cars arrive and you look around](#19-showroom-outside-the-cars-arrive-and-you-look-around) | · |
| 20 | [Opening the showroom: cars drive off, the wall folds open](#20-opening-the-showroom-cars-drive-off-the-wall-folds-open) | · |
| 21 | [Cars race in and take their bays](#21-cars-race-in-and-take-their-bays) | · |
| 22 | [Inside the hall: seven bays and walking between them](#22-inside-the-hall-seven-bays-and-walking-between-them) | [02-hall.jpg](screenshots/02-hall.jpg) |
| 23 | [Light walls in the paint colour](#23-light-walls-in-the-paint-colour) | [06-next-car.jpg](screenshots/06-next-car.jpg) |
| 24 | [Paint and floor that mirror the hall](#24-paint-and-floor-that-mirror-the-hall) | · |
| 25 | [The bay card: rolling horsepower, the dial and the far end](#25-the-bay-card-rolling-horsepower-the-dial-and-the-far-end) | [03-bay.jpg](screenshots/03-bay.jpg) |
| 26 | [One car up close: views, drag and zoom](#26-one-car-up-close-views-drag-and-zoom) | [05-top-view.jpg](screenshots/05-top-view.jpg) |
| 27 | [Paint, light wall and headlights](#27-paint-light-wall-and-headlights) | [04-studio.jpg](screenshots/04-studio.jpg) |
| 28 | [The showroom on phones, with reduced motion and without WebGL](#28-the-showroom-on-phones-with-reduced-motion-and-without-webgl) | · |
| 29 | [0 to 100: the page, the lamps and the board](#29-0-to-100-the-page-the-lamps-and-the-board) | · |
| 30 | [0 to 100: the race strip](#30-0-to-100-the-race-strip) | [07-race.jpg](screenshots/07-race.jpg) |
| 31 | [Wind tunnel: baking the air beforehand](#31-wind-tunnel-baking-the-air-beforehand) | · |
| 32 | [Wind tunnel: the scene and the smoke](#32-wind-tunnel-the-scene-and-the-smoke) | [08-wind-tunnel.jpg](screenshots/08-wind-tunnel.jpg) |
| 33 | [Wind tunnel: four cars painted by the wind](#33-wind-tunnel-four-cars-painted-by-the-wind) | [09-pressure.jpg](screenshots/09-pressure.jpg) |
| 34 | [Stunts: the fourteen photos](#34-stunts-the-fourteen-photos) | · |
| 35 | [Stunts: the endless road of cards](#35-stunts-the-endless-road-of-cards) | [10-stunts.jpg](screenshots/10-stunts.jpg) |
| 36 | [Stunts: depth and smoke in every photo](#36-stunts-depth-and-smoke-in-every-photo) | · |
| 37 | [Stunts: throwing, tails, marks and smoke](#37-stunts-throwing-tails-marks-and-smoke) | · |
| 38 | [Stunts: one photo over the whole screen](#38-stunts-one-photo-over-the-whole-screen) | [11-stunt-open.jpg](screenshots/11-stunt-open.jpg) |
| 39 | [Films: the rev counter of short films](#39-films-the-rev-counter-of-short-films) | [12-films.jpg](screenshots/12-films.jpg) |
| 40 | [Films: the fan, the large view and seven films for the price of two](#40-films-the-fan-the-large-view-and-seven-films-for-the-price-of-two) | · |
| 41 | [Films: preparing the films](#41-films-preparing-the-films) | · |
| 42 | [All seven: day to night in the car park](#42-all-seven-day-to-night-in-the-car-park) | [13-all-seven.jpg](screenshots/13-all-seven.jpg) |
| 43 | [Book a drive: the stage that takes the car's colour](#43-book-a-drive-the-stage-that-takes-the-cars-colour) | [15-book.jpg](screenshots/15-book.jpg) |
| 44 | [Book a drive: printing the pass](#44-book-a-drive-printing-the-pass) | [16-pass.jpg](screenshots/16-pass.jpg) |
| 45 | [The end: seven letters in a dark hall](#45-the-end-seven-letters-in-a-dark-hall) | · |
| 46 | [The end: drive into the letters](#46-the-end-drive-into-the-letters) | [17-the-end.jpg](screenshots/17-the-end.jpg) |
| 47 | [Final check on every screen](#47-final-check-on-every-screen) | · |

---

## 0. Master brief (paste this first)

Paste this before anything else. It sets the page order, the stack and the rules every later prompt
builds on.

```text
Build "Bayline": a one-page 3D showroom for a collection of seven cars. It is an unofficial
portfolio concept. Say so in the header ("Unofficial concept") and in the footer, and never
suggest a link with any car maker.

The seven cars, always in this order: Ferrari SF90 Stradale, Porsche 911 Turbo S Cabriolet,
Lamborghini Revuelto, BMW i8, BMW M2, Maserati GT2 Stradale, Bugatti Chiron Pur Sport.

Page order:
1. Preloader: one small logo on a plain dark sheet. It drives up and parks in the header.
2. Header: a narrow bar, centred, as wide as its content. Hides on scroll down, returns on up.
3. Showroom: a steel building at night with the seven cars in front. Click, and the front wall
   folds open, you walk in and the cars race into seven bays. Scroll or swipe from car to car.
   Any car opens up close: turn it, zoom, repaint it, change the light wall and the headlights.
4. 0 to 100: the seven cars race down a 3D strip by their real 0 to 100 times.
5. Wind tunnel: smoke flows round four cars and paints them in.
6. Stunts ("Sideways"): fourteen photo cards on an endless winding road. Throw them.
7. Films ("Idle to redline"): a rev counter whose scale is seven short films.
8. All seven: a car park seen from above. Scrolling turns day into night.
9. Book a drive ("Take one out"): a demo form that prints a pass. Nothing is sent or saved.
10. The end: the name as seven 3D letters. The car drives where you press and knocks them over.

Stack: Next.js with the app router, React, three.js used directly, GSAP with ScrollTrigger, Lenis
for smooth scroll, cannon-es only for the falling letters. Plain CSS, one file per component.
No UI library, no state library, no audio files.

Rules for the whole project:
- ONE WebGL canvas, fixed behind the page, draws every 3D section into that section's empty pane.
- A paint picked anywhere is the car's paint in every section. One small shared store holds it.
- One typeface: Archivo with its width axis. Headlines wide (125%) and heavy (750).
- Colours: night #05070a behind everything, ink #0a0c0f and paper #eceef1 as the two grounds,
  text #f3f5f7, one accent blue #1c69d4. Every other colour comes from the cars' paints.
- One ease for all motion: a fast start and a long soft landing (cubic bezier 0.2, 0.75, 0.15, 1).
- Two layouts: upright (at most 859px wide and no wider than 5:4) and wide. A phone on its side
  is wide, with less height (at most 520px high).
- Reduced motion: no smooth scroll, no opening film, results shown at once.
- Without WebGL: hide the 3D and show side pictures of the cars. The page still works.
- Aim for 60 frames a second on an ordinary laptop. Build 3D rooms in the background, in short
  turns, never in the middle of a scroll.

Do not build any section yet. Set up the project, the folders and an empty page with the sections
in the order above, then wait for the next prompt.
```

---

## 1. The data: seven cars in one file

Every section reads the cars from one list. Paste this before any section that shows a car.

```text
Create one data file for the seven cars, in the order of their bays. Each car has: id, maker,
name (painted on walls and floors), code (the small print after the name), full name where that
is longer, one line of text, six spec rows, its paints (next prompt) and a credit.

Ferrari      SF90 / Stradale            4.0 l twin-turbo V8 and three motors
             1,000 PS · 800 Nm · 2.5 s · 340 km/h · 1,600 kg
             "Three electric motors help a V8 here. It can also leave the house without a sound."
Porsche      911 / Turbo S Cabriolet    3.7 l twin-turbo flat six
             650 PS · 800 Nm · 2.8 s · 330 km/h · 1,710 kg
             "The engine is behind the back wheels, where it has been since the first one."
Lamborghini  Revuelto (no code)         6.5 l V12 and three motors
             1,015 PS · 725 Nm · 2.5 s · 350 km/h · 1,772 kg
             "A V12 that still runs to 9,500 rpm, and three electric motors to help it."
BMW          i8 / I12                   1.5 l three-cylinder and motor
             362 PS · 570 Nm · 4.4 s · 250 km/h · 1,485 kg
             "Doors that swing up, a carbon cabin and three cylinders doing the work of eight."
BMW          M2 / F87                   3.0 l turbo straight six
             370 PS · 465 Nm · 4.5 s · 250 km/h · 1,495 kg
             "The short one. Three litres, rear drive and not much in the way."
Maserati     GT2 / Stradale             3.0 l twin-turbo V6
             640 PS · 720 Nm · 2.8 s · 324 km/h · Made: 914 cars
             "The racing car came first. This is the one with number plates, and 914 will be made."
Bugatti      Chiron / Pur Sport         8.0 l quad-turbo W16
             1,500 PS · 1,600 Nm · 2.3 s · 350 km/h · Made: 60 cars
             "Geared for corners, not for the record. Sixteen cylinders, four turbos, one fixed
             wing."

The spec rows are Engine, Power, Torque, 0 to 100, Top speed, and Weight or Made. Use the makers'
figures for the car as launched and leave out any you cannot confirm (so two cars show how many
were made instead of a weight). Credits: the i8 and the M2 name the model's maker, link to the
model page and say "CC BY, adapted". The other five say "Tripo".

Each car has five files: <id>.glb (full detail), <id>-lo.glb (lighter, used almost everywhere),
<id>-far.bin (fewer triangles, for small and mirrored cars), <id>-shadow.webp and <id>-side.webp
(a 1560 × 640 side view with a see-through background). Browsers keep them a week, so a car may
carry a version number (the M2 has 3) that goes on the end of its file addresses.
Add small helpers: a car file's address, a car's place by id, the full name (maker plus full
name), the short name, the power as a number, and the light colour of a paint.
```

---

## 2. The data: paints and the light behind them

Every car can be repainted, and every paint brings its own colour of light. This list feeds the showroom, the car park, the booking stage and the footer.

```text
Give every car its paints. The first one is the paint the model came in. Each paint has a name,
a colour, a "light" and a metal amount (0 is plain, 0.7 the most metallic). The light is the
colour of the wall of light behind the car in that paint. For a bright paint it is a brighter
shade of itself. Black and grey paints get another colour, because there the paint itself would
not glow; most whites get one too. The last three M2 paints are "plain": they cover the stripes.

Format: name, paint, light, metal

SF90      Rosso Corsa #a80c10 #c01116 0.1 · Giallo Modena #d69a00 #e0a906 0.1
          Blu Tour de France #12285c #2454c4 0.5 · Grigio Silverstone #45484c #c01116 0.6
          Nero #0b0c0e #e3e8ee 0.2
911       Carrara White #e4e6e6 #e8a30c 0.15 · Guards Red #b0090d #c9121a 0
          Shark Blue #0a56b4 #1c74e0 0.1 · Python Green #4f9a1e #5fb524 0.1
          Jet Black #0b0c0f #e3e8ee 0.4
Revuelto  Nero Helene #0c0d10 #f07800 0.4 · Arancio Apodis #d24a00 #f06400 0.3
          Verde Mantis #4ca00c #5cc014 0.3 · Viola Pasifae #3d1a66 #7a35cc 0.5
          Bianco Monocerus #e6e8e8 #1c69d4 0
i8        Crystal White #e4e8ea #168fd0 0.15 · Protonic Red #8f0d12 #b81219 0.5
          Sophisto Grey #3b3a3c #168fd0 0.6 · Ionic Silver #a9afb4 #168fd0 0.7
M2        M stripes on black #16171a #cc1526 0.4 · M stripes on white #e6e9ea #1c69d4 0
          Long Beach Blue #0f5aa6 #1a78d6 0.5 · Sunset Orange #b83a08 #e0520c 0.4
          Mineral Grey #4a4d52 #cc1526 0.6
GT2       Lime #9dc41a #a8d41c 0.2 · White #e6e8e9 #1c69d4 0 · Night blue #101f4c #2454c4 0.5
          Racing red #a50d12 #c01116 0.2 · Black #0c0d10 #a8d41c 0.3
Chiron    Quartz White #e3e6e8 #1f5fe0 0.15 · French Racing Blue #0a4fb0 #1a6ae0 0.3
          Nocturne Black #0b0c0f #e3e8ee 0.4 · Italian Red #990c14 #bd0f1c 0.4
          Jaune Molsheim #d8a606 #e8b40c 0.1

Keep the chosen paint of each car in one small shared store (car -> paint). A car repainted
anywhere wears that paint in every other section. Nothing about paint is saved between visits.
```

---

## 3. Design tokens and type

The colours, spacing, type and screen shapes that every later prompt relies on.

```text
Set up the look the whole site shares.

Colours:
- night #05070a: behind everything, the 3D clear colour and the browser's theme colour
- ink #0a0c0f and paper #eceef1: the dark and the light ground; text on paper is ink
- text on dark #f3f5f7; quieter text #c3cad3, #b4bcc6 and #a9b2bd; soft ink on paper #5b6470
- blue #1c69d4: the one accent (main buttons, text selection, focus on paper)
- focus ring: 2px #6fb0ff, 3px away from the element; blue on paper
- red only where it means something: #ff4a2b for the red end of the rev counter, #c4141f for
  the demo stamp, #b3121c for a form error
- scrollbar #55606c on #0a0c0f
Every other colour comes from the cars' paints and their lights.

Spacing: one side gutter, 3% of the width, never under 18px or over 48px. Keep 68 to 84px free
at the top of every pinned screen for the floating header.
Motion: one ease for the whole site, cubic-bezier(0.2, 0.75, 0.15, 1).

Type: one family, Archivo, loaded through the framework's font loader with its WIDTH axis and
shown with a fallback while it loads. Headlines: width 125%, weight 750, line height 0.96, letter
spacing -0.028em, balanced lines. Body: 1rem, line height 1.4. Small labels at width 112%. Buttons
weight 600; the big name in the footer and the car on the pass weight 800. Every figure uses
tabular digits, so counters do not wobble.

Tones: every section is marked "dark" or "paper", and a part of a section may say so too. The
header reads the tone of whatever lies under its top edge and changes its colours with it.

Shapes of screen. Ask the same questions in the style sheets and in the scripts:
- upright: at most 859px wide AND no wider than 5:4. Words go above or below the picture.
- phone on its side: at most 520px tall AND wider than 5:4. Smaller type, tighter spacing.
- touch: a coarse pointer. Hover effects only where the device can hover.
A 3D scene decides by the shape of its own pane (width divided by height), not by these rules.
Pinned screens are as tall as the largest viewport. Measure what a phone's address bar may cover
(pane height minus the window's inner height) and lift anything standing on the bottom edge by it.

Without WebGL, mark the page "flat": 3D sections show pictures and plain lists instead.
With reduced motion, cut every CSS animation and transition to almost nothing.
Title "Bayline | The car collection". Description "Open the showroom, walk around every car in
real-time 3D and pick its colour."
```

---

## 4. Smooth scroll, screen shapes and a tiny store

The base every later prompt builds on: one clock for scroll and drawing, three questions about the
screen, and a small shared state that the page and the 3D rooms both read.

```text
Set up smooth scrolling and the small shared helpers the whole site uses.

Smooth scroll:
- Lenis with lerp 0.1, smoothing the mouse wheel only. Touch keeps the phone's own scrolling.
- Drive Lenis from the GSAP ticker and put it FIRST in the ticker's list, so everything drawn in a
  frame uses that frame's scroll position. Turn GSAP's lag smoothing off.
- Update ScrollTrigger on every Lenis scroll event. Tell ScrollTrigger to ignore the resize a phone
  makes when its address bar slides in or out.
- Later, Lenis moves only on the frames the even-frames guard allows (see "Keeping it smooth").
- The page starts held still: the html element carries a "loading" mark, Lenis starts stopped, and
  without Lenis the page gets overflow hidden. Write one "unlock" helper that clears the mark and
  starts Lenis; the showroom calls it when the visitor goes in.
- With reduced motion, do not create Lenis at all.

One scroll helper that every link and button uses. It takes an element, an "#id" or a pixel
position, an offset, a duration (default 1.4s) and an easing (default ease-out quart). It uses Lenis
when Lenis runs, otherwise the browser's smooth scroll, and it respects scroll-margin-top.

Three questions about the screen, asked the same way in scripts and in style sheets:
- touch: the main pointer is coarse
- slim: at most 859px wide AND an aspect ratio of at most 5:4 (an upright phone, a narrow window)
- low: at most 520px high AND an aspect ratio of at least 5:4 (a phone on its side)

A tiny store, no library: one state object, a setState(patch) that tells listeners only when a
value really changed, subscribe, and a React hook built on useSyncExternalStore. Start with:
phase ("loading", then "outside", "opening", "inside"), loaded (0 to 1, cars that have pulled up),
ready (something to look at), curtain (true while the preloader covers the page), parked (the logo
has arrived in the header), failed (no WebGL), sound (on by default). Later prompts add the
showroom's values.

Never read the layout on a scrolled frame unless the prompt says so.
```

---

## 5. One 3D canvas behind the whole page

All 3D on the site comes from one WebGL canvas. Each 3D section is only an empty window onto it.

```text
Draw all 3D on the page with ONE WebGL canvas, fixed behind the page. Every 3D section only holds
an empty "pane" where its room should appear. One renderer, one frame, one measuring pass.

The canvas: fixed, full width, 100lvh high (so it does not jump when a phone's address bar moves),
behind the page content. Renderer with antialias, "high-performance", no stencil, neutral tone
mapping at exposure 1, clear colour #05070a (the page background). Check shader errors only in
development: asking for them makes the page wait for every shader.

Each 3D section registers: a name, its room, its pane (the sticky screen inside the section), its
track (the tall section around it) and a progress callback. Every frame:
1. Measure ALL panes and tracks first, then draw. Never measure between two draws.
2. For each pane on screen: tell the room it is seen, resize it if the pane's size changed, give
   it progress (how far the track has scrolled past its pane, 0 to 1), let it update, then draw it
   with viewport and scissor set to the pane's box. Panes off screen are skipped and told so.
3. Nothing is drawn where there is no pane. dt is the time since the last drawn frame, max 0.05s.
See pseudocode: Rooms in one canvas with panes.

Loading:
- Import the 3D code at once, but build nothing until the preloader film has run for 1s (its car
  has risen), or 2.5s at most. Then build the showroom first, with nothing else going on.
- Then build the other rooms one after the other in page order (0 to 100, wind tunnel, stunts,
  films, all seven, booking, footer), each from its own code chunk, while the visitor is still in
  the showroom. A section that comes within about 2.5 screens says "hurry" and is built next.
- Build nothing while the showroom doors open or while the logo drives into the header.
- While the preloader covers the page, draw one frame in eight. While the logo drives up, draw
  every other frame and send nothing new to the graphics chip.

If WebGL fails: put a "flat" mark on the html element, hide the sections that need 3D, show their
side pictures instead, and let the page be used at once.
Must not happen: a second canvas, a room drawn outside its pane, a stutter when a room appears.
```

---

## 6. Building rooms without a stutter

Rooms are put together while the visitor looks at another one, so the work has to hide between
frames. This is why nothing hitches the first time you reach a section.

```text
Building a 3D room, and drawing it for the first time, both freeze the page if done in one go.
Make both invisible.

Work in short turns:
- Write one helper that long jobs call between two small pieces of work. If less than the allowed
  turn has passed since the last frame, it goes on at once. Otherwise it waits until the next frame
  has been drawn (an animation frame, then a zero timeout), with a 150ms fallback, because a tab
  in the background draws no frames.
- The allowed turn depends on the moment: 40ms while the preloader covers everything, 10ms once the
  showroom can be seen, 5ms while the visitor walks around, 12ms while a section waits for its room.
- Prepare the shared environment reflections once, before the first room, as the first job.

Warm-up, before a room is handed over:
1. Compile every material once for the screen and, if the room has a floor mirror, once for the
   mirror's target. One material per turn. Then wait until every shader reports ready (check every
   15ms).
2. Draw every part that is new to the graphics chip once, two pixels wide: hide every other part,
   switch culling off, force the shadow maps to update, and draw into a 2 by 2 pixel corner. Rooms
   with a mirror also draw into a tiny 2 by 2 target.
3. Group the parts into batches of about 8000 triangles (every part counts 4000 extra). The canvas
   loop draws ONE batch at the start of a frame and then draws the real frame over that corner.
   When someone is waiting, fit in as many batches as half a turn allows.
4. Keep a list of what the chip has already seen (shapes, shaders, pictures). Never send twice.
The showroom warms up each car the same way as it arrives.

Late frames while this runs must not lower the resolution (next prompt).
See pseudocode: Building rooms in short turns, and Warm-up: every part drawn once.
```

---

## 7. Keeping it smooth: sharpness and even frames

Two guards that adapt to the computer: fewer pixels when frames come late, and a steady half rate
on fast screens that cannot hold their full one.

```text
Add two guards that keep the 3D smooth on any computer. Both only judge frames in which nothing
else is going on: no room being built, no warm-up, no preloader, no logo driving.

1. Fewer pixels when frames come late. The aim is 60 frames a second on every screen.
- Start the pixel ratio at the screen's own, at most 1.75 (touch: 1.5). Never under 0.8 (touch: 1).
- Ignore gaps of 150ms or more: that is the tab, not the drawing.
- Keep a "late" count: a frame over 19.5ms adds 2, a frame on time takes 1 off, never below 0.
- When it passes 50, wait until no pane is moving (then a change of sharpness is not noticed), at
  most 1.2s, and lower the pixel ratio to 82%.
- Judge that over the next 40 frames. If they are not at least 8% faster, put the old ratio back
  and rest for 900 frames: pixels were not the problem (a phone in low-power mode draws 30 frames a
  second whatever you do). After three such misses, stop trying.

2. Even frames on fast screens (120 and 144 Hz). A computer that cannot hold 120 draws one quick
   frame and one slow one by turns, and that looks worse than a steady 60.
- Measure the screen: of every 48 gaps between frames, take the 4th shortest (the very shortest
  may be a slip).
- If a frame of the screen is under 9ms, start at a steady pace: move and draw only every n-th
  frame, n = 11.5ms / frame time, rounded up. 120 Hz and 144 Hz: every 2nd. 240 Hz: every 3rd.
- Decide by the clock, not by counting: a frame is ours when (n - 0.5) screen frames have passed
  since the last one drawn, so one late frame does not hold back the next. Everyone who asks in the
  same frame gets the same answer.
- Smooth scroll AND the 3D canvas ask this same question, so scroll and picture move together.
- After 120 calm frames at the steady pace, try the full rate. If more than 10% of 48 frames arrive
  later than 1.5 screen frames, go back. The second try comes about 1300 frames later. Two tries.
See pseudocode: The resolution pacer, and Even frames on fast screens.
```

---

## 8. Sound without audio files

Every sound on the site is made in the browser. Nothing is downloaded.

```text
Make every sound of the site in the browser with the Web Audio API, from noise and oscillators.
There are no audio files.

- Create the audio context only on the first click or tap that can make sound (the Skip button,
  opening the showroom, the sound button). Browsers allow no sound before that.
- One master volume of 0.7 into a compressor. The sound button fades it to 0 and back with a time
  constant of 0.08s. Sound is on by default. Every sound checks that it is on before it plays.
- One two-second buffer of white noise, reused. Two building blocks: a burst of filtered noise and
  a tone. Each has a start delay, a length, a frequency that slides from one value to another, a
  filter type and Q, a loudness, an attack and a stereo pan, with exponential fades.

The sounds:
- pass: something fast goes by. Three sawtooth tones (x1, x1.5, x2.02) falling from 205 to 118 Hz
  over 1.15s with a 0.42s swell, plus noise falling from 1500 to 420 Hz. Takes a pan and a delay.
- open (the showroom's front wall): a low tone from 70 to 28 Hz over 1.1s, 46 tiny clicks about
  27ms apart scattered left and right (the slats), from 1.6s a low rumble rising for 2s, a thump
  at 3.15s.
- skid: narrow noise from 1250 to 760 Hz, 0.62s. settle: a short thud from 95 to 42 Hz.
- lamp: a low blip with a click. tick: a 30ms click for small buttons.
- swipe: noise rising from 240 to 1500 Hz, panned the way you go. wall: 14 quick clicks and a swell.
- engine: a straight six that runs while something holds its revs up. Base frequency = rpm / 20
  (three bangs a turn), never under 650 rpm, with tones at x1, x0.5, x2.01 and x0.25 through a
  low-pass filter that opens with the revs. Loudness 0.05 + 0.13 x push. When push drops to zero it
  dies away, and after 3 quiet seconds it is taken down.
See pseudocode: Sound: noise, tones and an engine.
```

---

## 9. Buttons that turn over in slats

One button for the whole site, built like a small copy of the showroom's front wall.

```text
Build one Button for the whole site, a small copy of the showroom's front wall: pointed at, it
comes apart into upright slats that turn over one after the other, starting under the cursor.

At rest it is a plain flat button with square corners: #1c69d4 with a white word, weight 600,
about 15.6px, at least 48px high, 26px padding each side. Kinds: blue (default); line (no fill, a
1.5px inner outline in the text colour); white (white with an ink word, and its back is blue with a
white word). A "lean" option skews it -12.13 degrees like the logo letters, while the word stays
upright. It is a link when it has an address, otherwise a button. Pressed, it moves down 1px.

The turn:
- Create the slats only when needed. Count = button width / 13px, between 5 and 26.
- Each slat carries its own strip of the WHOLE button, front and back, so the word reads straight
  across the slats while they turn. Perspective 480px, back faces hidden.
- Each slat turns 180 degrees round its upright middle in 0.46s, cubic-bezier(0.45, 0.05, 0.2, 1).
  The one under the cursor goes first; the delay grows with the distance from it by
  min(26ms, 260ms / count) per slat. All of them end at the same moment.
- The back is white with an ink word. On light sections it is ink with a white word.
- When all slats are over, swap them for one plain face in the back colour, so no seams remain.
- Leaving reverses the running animations from where they are, even half way. When all are back,
  remove the slats.
- Keyboard focus turns it too. A "lit" option keeps it turned from outside (the header uses it for
  the current section). A disabled button lets go.
See pseudocode: Slat buttons.

Touch: no slats, only the press. Reduced motion: no slats, the back colours simply show on hover,
focus and lit. Never leave a half-turned button or a seam behind.
```

---

## 10. The logo: a car drawn as one line

The logo is data, not a picture, so the header and the preloader can draw exactly the same points.

```text
Build the logo as data first: points that the header shows as an SVG and the preloader draws on
its canvas, so one can take the place of the other without a visible jump.

The drawing: one car seen from the side, drawn as one flowing line, with the name as its body. I
give you a side picture of a car. Trace it inside a box of 1440 by 400 units. Three strokes, each a
smooth Catmull-Rom curve through 6 to 18 points, resampled into 96 equal steps, with a thickness
that changes along it (given as pairs of "share of the length, width in units", eased between):
- body: from the lip of the boot over the roof and the bonnet down to the chin. Thin at both ends,
  up to 42 units over the roof and the front.
- tail: from the same lip down the back to the rear bumper, up to 32 units.
- glass: the side window, up to 24 units.
Each stroke becomes a filled ribbon: out along one side of the line, back along the other.

The name: "BAYLINE" between the wheels, in Archivo at full width (the expanded cut), capitals 148
units high, its baseline 4 units above the bottom of the box. Letters lean -0.215 per unit up (12.13
degrees), set tight (-0.068 of the cap height), with A and Y pulled close. Store the letter
outlines as points as well, curves cut into 5 steps.

Export one SVG path in currentColor, so it takes the colour of the text around it. Set its height
and let the width follow. Use the same 12.13 degree lean for the header bar and leaned buttons.
Show me the logo at 38px and at 360px wide before we go on.
See pseudocode: The logo as one line.
```

---

## 11. Preloader: one small logo that parks in the bar

The opening. A plain sheet, one small logo, a lot of motion, and then the logo parks in the header.

```text
Build the preloader as one film on a 2D canvas: a plain sheet in #0a0d12 with the logo small in
the middle, 19% of the screen width (190px to 360px). Ink #f3f5f7, trail #3f8cff, blue #1c69d4.
Run it in a Web Worker on an OffscreenCanvas, so it stays smooth while the page builds the 3D.
Browsers without that get the same film on the page. At most 2 dots per pixel, 5.2 million in all.

The film, from its start:
1. A flat line shoots out from the middle to full length in 0.34s, with a small overshoot.
2. It spins two full turns and rises into a car made of lines, tail first, nose 0.36s later. While
   it turns you see it in 3D: lines across the body, wheels with five spinning spokes, the front
   with kidneys and lamps, and eight blue ghosts of where it was a moment ago (24ms apart).
3. At 1.6s it stops dead as the flat logo, sits down on its springs (13%, settling fast), and its
   lines swell for a moment.
4. The name shoots in as five strips from both sides (35ms apart, 0.42s each), then dims to 22%
   and fills from left to right with a leaning edge as the page loads. A short blue light runs
   along the body line every 1.5s.
5. While the name is under 80%, the car turns again every 1.55s: once round, then once over its
   roof, by turns, 0.85s each.
6. When the name is full it turns round and drives to the logo in the header in 1.3s: out to the
   right first, then a wide bend up and to the left, growing a little and banking into the bend.
   It parks exactly on the header's logo with a bounce (0.28s).
7. Meanwhile the sheet folds up into the header's bar, its lower edge rising on the right first,
   with a blue edge that thins from 9px to 3px. A quarter into the drive, the page can be used.
Then the header shows its own logo in the same place; remove the film two frames later.
See pseudocode: Preloader film, The name that fills while loading, Parking in the header.

Progress: 14% at once, 30% when the 3D code is in, then 45% plus half the share of cars that have
pulled up. 100% when all cars are there, 2.5s after the showroom first shows, or at 15s. The name
never stands quite still: without news it creeps on, but not past 94%.
Esc or "Skip" (shown only on keyboard focus, bottom centre) runs the film 2.4 times faster and
fills the name. Screen readers hear "Loading the Bayline showroom". Reduced motion: the logo stands
still, only fills, then fades out in 0.3s. If anything sticks, end it anyway (4s after the page
opens under it, 23s at most). The header stays hidden until the logo has parked.
```

---

## 12. Header: the narrow showpiece bar

The bar the logo parks in: narrow, centred, leaning like the logo, and out of the way on the way
down.

```text
A fixed header 68px tall. Inside it a bar 56px high, 8px from the top, centred and only as wide as
its content, never full width. Behind the content a plate in #0a0d12, skewed -12.13 degrees (the
lean of the logo letters), with a 1px line along its bottom in the text colour at 22%.

Content, left to right, starting 24px in:
- the logo, 38px high, linking to the start of the showroom
- "Unofficial concept" in 12px at 80% opacity, wrapped into two short lines
- a 44px sound button: a speaker with two waves; off, the waves draw out and a cross draws in.
  Only in the showroom. On wide screens it gets its own small leaned plate, 52 by 56px, 8px to the
  right of the bar.
- six links, 15px, weight 600, 14px padding each side: Showroom, 0 to 100, Wind tunnel, Stunts,
  Films, All seven. Leave out any whose section is not on the page.
- a leaned "Book a drive" button (the slat button), as tall as the bar.

Links rest at 74% opacity, full when pointed at or current. Each letter stands in two rows; pointed
at, the letters roll up one row, 0.5s, 20ms apart, starting from the side the cursor came in.
Pointing at the logo makes it drive off to the right while a copy drives in from the left (0.9s,
cubic-bezier(0.7, 0, 0.15, 1)). Mouse only, and not with reduced motion.

Colours follow the section under the bar: watch a thin strip from 32px down to 6% of the screen.
Over light sections the plate turns white and the text ink (#0a0c0f), in 0.4s. In the showroom and
with the menu open it stays dark. The same strip decides the current link. From the booking section
to the end of the page the button is the current one and stays turned over.

Hide on scroll down, return on scroll up. Always shown in the top 80px. Hide after 24px down in one
go, return after 12px up. Hide: up by its height plus 20px, 0.45s, cubic-bezier(0.5, 0, 0.75, 0.4).
Return: 0.65s, cubic-bezier(0.2, 0.75, 0.15, 1). Never hide while a link click drives the page
(2.3s), for 0.5s after the width changes (a turned phone scrolls by itself), while the keyboard
focus is in it, while a car is open, or with the menu open. A phone bouncing past either end of
the page is not a change of direction.
See pseudocode: Hide on scroll down, return on scroll up.

Until the logo has parked, the header is laid out but invisible and cannot be focused. A link click
closes an open car first, lets the visitor in even if the showroom doors are shut, then scrolls
there in 1.8s.
```

---

## 13. Header: the line of light and the small showroom

The showpiece of the bar: a line of light that stands up as the outline of the showroom round the
link you are at.

```text
One line of light runs along the bottom of the bar. Under the current link it stands up into a
small gable, the outline of the showroom building, and the gable's floor fills up blue as you
scroll through that section. Draw it as one SVG over the bar, on screens wider than 1080px.

Shape, in px of the 56px bar: the line runs at 55. Under a link two walls rise from the link's
edges up to 18 and a roof meets in a peak at 7. Draw the same path three times in the text colour:
11px wide at 7%, 5.5px at 16%, and a 1.75px core. Fill the inside with the text colour, 20% at the
top to 3% at the bottom. A soft round pool of light on the plate, 340px wide, follows the gable at
13%. Over white sections only the core line shows.

Floor: a 3px bar in #1c69d4 along the bottom, starting at the left wall, as wide as the gable times
how far you are through that section (0 when its top reaches the top of the screen, 1 when its end
reaches the bottom). Under the "Book a drive" button the line lies flat and ends at the foot of the
button's lean.

Motion: both feet are springs. The one in front pulls harder (stiffness 300, damping 30) than the
one behind (150, 21.5), so the house stretches flat on its way and stands up again when it arrives:
its height is 1 - 1.3 x how much it is stretched. The peak has its own sideways spring (190, 15) and
lags behind, at most 16px. Height spring 260/19, floor 90/19. Step them in 4ms sub-steps. Stop the
loop when all is still; wake it on scroll or on a change.
- Pointing at a link with the mouse, or tabbing to it, moves the house there. Leaving sends it back.
- A click sends it straight to the target, not through every section on the way, and pushes the
  roof down so it dips and springs back.

Arrival: the preloader's blue edge becomes this floor. At first the line lights the whole bar and
the floor is full. Then both ends glide in softly (46, 13.4) to the first link and the house stands
up. The link letters rise into place as the light passes them, right to left (75ms per link, 18ms
per letter); "Unofficial concept" slides in 14px, and the button grows up from its foot.

Measure link positions and section tops only when something changes size, never while it moves.
Write the path only when it differs. Reduced motion: put everything in place at once.
See pseudocode: The nav light and the gable.
```

---

## 14. Header: the phone menu

On phones and tablets the bar spans the screen, and the menu comes down like the showroom's front
wall.

```text
At 1080px and narrower the bar spans the screen with 8px on each side. The light line and gable are
left out; the blue floor shows how far down the whole page you are. The logo is 34px high (32px at
380px and narrower). The sound button sits at the right, next to a menu button.

Menu button, at least 44 by 44px: the word "Menu", which rolls up to "Close" (0.5s), and an icon
of a roof over a floor: two lines meeting in a peak and one flat line. Opening folds it into a
cross: the roof lines turn 11.3 degrees each way and stretch 1.5 times, the floor line shrinks away.

The menu comes down like the showroom's front wall:
1. A full-screen sheet in the plate's colour, made of six upright slats. They turn in from 90
   degrees round their left edge, 0.6s, the rightmost first, 45ms apart, perspective 1100px.
   Closing: 0.4s, cubic-bezier(0.5, 0, 0.8, 0.4), 20ms apart.
2. The outline of the showroom lights up in white, 2px with a 14px glow: two roof lines grow out
   from the middle at 16 degrees (0.7s, after 0.3s), then the walls grow down to the bottom (0.8s,
   after 0.65s). It starts 84px from the top and keeps the side gutter (3% of the width, 18 to
   48px).
3. The six links stand on the left inside the house, large: Archivo at full width, weight 750,
   28px to 54px (8.6% of the width or 5.4% of the height, whichever is smaller). Their letters rise
   from below, 0.75s, after 0.28s plus 55ms per link and 14ms per letter. Closing drops them in
   0.18s.
4. The current link gets a 44 by 3px blue bar under it (0.6s, after 0.8s).
5. "Book a drive" rises 24px and fades in after 0.68s, 54px tall.

Escape closes it. A link closes it and scrolls there. The bar never hides while it is open.
Phone on its side (at most 520px high, wider than 5:4): links in two columns, no house, each link
at least 44px high, text at most 9% of the screen height.
Use real links and buttons: aria-expanded on the menu button, aria-current on the current link,
and the plain word as each link's label while the rolling letters are hidden from screen readers.
```

---

## 15. Preparing the car models so every car can be repainted

The models are the one thing an agent cannot make. This prompt turns seven raw models into cars that can be driven, lit and repainted.

```text
I bring seven car models. Two are free models under CC BY. Five were generated with Tripo and
arrive as one piece each, about 142 MB per file. Help me prepare them in Blender (steps or a
script), so the site can drive, light and repaint every car:

1. Every car stands with its nose along +z, its wheels on the ground at height 0.
2. Cut the four wheels off as their own groups, one per corner (front left, front right, rear
   left, rear right), each turning round its own axle. Brake parts that steer but do not roll go
   into a hub group per corner. Everything that moves with the body goes into one "body" group,
   so the site can put it on springs.
3. Take paint, glass and lamps apart. End every part name with two underscores and what it is
   made of, for example body__paint or wheel_FL__tyre. The endings I need: paint, glass, lens
   (clear headlight cover), red lens, orange lens, front lamp, rear lamp, tyre, and plain (parts
   coloured by their points). Parts that keep pictures of their own keep their own material.
4. Paint over lettering that came out as nonsense.
5. Bake soft shadowing into the second set of texture coordinates. For plain parts, store the
   colour in the points, and roughness and metalness in the first set of texture coordinates
   (roughness in the first number, 1 minus metalness in the second).
6. The picture on the paint holds no colour, only how the colour falls: white where the paint is
   plain, darker in the gaps between panels. Its transparency says what is there: solid is paint,
   0.63 is a stripe, 0 is a badge. The site multiplies the chosen colour over it.
7. Export per car: the full model (only for the car right in front of you), a lighter model for
   everywhere else, and a soft shadow picture for the floor. Compress the models with meshopt.

Check every car before we go on: list its parts by ending, its four wheel groups, and render it
in plain red to show that the paint picture only carries shading.
```

---

## 16. One car: materials from part names, wheels, springs and lamps

Every 3D section uses the same car. Write it once, with the repaint built in.

```text
Write one Car class for every 3D section. It loads a car file once (two rooms may show the same
car) and builds the car from it.

Materials come from the part-name endings, one shared material per ending for each car, so a
second version of the car costs no new shaders:
- paint: clear coat 1, coat roughness 0.03, roughness 0.4, metalness from the chosen paint.
- glass: near-black #07090b, roughness 0.04, 62% opaque.
- lens: almost clear (13%). If the car has no front lamp part, the lens glows #e9f2ff instead.
- red lens #6d0204 at 86%, glows #ff0a08. Orange lens #c24a05 at 80%.
- front lamp: #cfd6dc, a little metallic, glows #e9f2ff at 5 times the lamp level.
- rear lamp: #4a0506, glows #ff0703 at only 0.85 times, because brighter washes out to pink.
- tyre: #0b0b0c, roughness 0.86, and half the shine from the room's lamps.
- plain: white, coloured by its points, roughness and metalness from the first texture coords.
- anything else keeps its own pictures.
See-through parts draw after the solid ones, both faces in one pass. Use the baked shadowing
from the second texture coordinates: gently on paint (never below half), strongly elsewhere.

Repaint (see pseudocode: Repainting: colour over a shading picture): where the paint picture is
solid, colour times picture; where it is a stripe, the picture, unless the paint is "plain",
which covers stripes in flat colour; a badge always keeps its picture. A new colour glides in
(ease 5), and so does the switch to plain.

Wheels roll by the distance driven divided by their height above the ground. Front wheels and
their hubs steer. The body group sits on springs (see pseudocode: Springs under every body).
Find the headlights in the model and put a soft round glow on each front lamp (pale blue-white)
and tail lamp (red). A glow only shows when its lamp faces you (see pseudocode: Materials from
part-name endings).
Also give every car its shadow picture on the floor, 3.4 by 6.4 m, that stays put when the body
moves.
```

---

## 17. Lighter models for far cars, and side pictures

Two small scripts finish the car files: one makes far models with fewer triangles, one takes a side picture of every car.

```text
Write two scripts.

1. Far models (run with "npm run far"). Cars in the floor mirror, cars that are small on screen
   and cars on phones need far fewer triangles. For every lighter model, keep the same points
   and only make a new, shorter list of triangles with a mesh simplifier (meshoptimizer):
   - body parts: aim for 34% of the triangles, a surface may move 0.7% of its part's size;
   - wheels and hubs: 16% and 3%, because from a distance a wheel is a dark ring;
   - leave parts with up to 80 triangles as they are;
   - protect normals, colours and texture places, the texture places more on pictured parts.
   Save one small binary file per car: the length of a header, the header (where each part's
   triangles are), then the packed triangle lists. The site loads it next to the lighter model
   and only swaps the triangle list, so the points are never stored twice. Print "N triangles
   down to M" per car.
2. Side pictures (run with "npm run portraits" while the dev server runs). Open the page in
   Chrome with Playwright and render every car side-on, nose to the right, in a white photo
   studio: camera 34 m away with a very narrow lens, so all seven are at the same scale. Render
   at 3120 by 1280 once on white and once on black, and shrink both to 1560 by 640. The
   difference between the two is how see-through each pixel is, soft shadow included; the
   colour is the black version divided by that. Save as WebP, quality 84, alpha quality 90.
   They stand in for the 3D cars where there is no WebGL, and other sections use them too.

Car files are cached for a week. When a car's files change, raise its version number (data
prompt) so visitors get the new ones.
```

---

## 18. Showroom outside: the building at night

The first picture of the site. It should look like a car photograph taken at night, not like a game.

```text
The page opens on a showroom seen from outside at night: a long steel shed with a pitched roof,
glass rooms on both sides, and seven cars on the wet forecourt. Dark, with long lamps overhead
and light only where it matters. Draw it in the one shared canvas (prompt 5).

The building, in metres: 22 wide, eaves at 6.5, ridge at 12.5, 110.5 long, a portal frame every
6.5 m (18 frames). Later each car gets a 13 m bay, on the right, left, right wall in turn.
- Front wall: dark steel blades, 0.5 m wide and 1.04 m tall, filling the gable. Across it the
  word BAYLINE in big wide letters (Archivo 800, expanded, drawn into a picture once). At first
  the sign is nearly dark; it flickers on when all seven cars are there.
- A line of light runs along the roof edge of one glass wing, up over the gable, down and along
  the other wing. It grows from one end, a seventh for every car that arrives (0.9 s each).
- Glass wings: 15 m long, 4.3 m high, 8 m deep. Do not build their insides. Work out in the
  shader what the line of sight hits behind the glass (a white back wall washed from a slot in
  the ceiling, long ceiling lamps, the same lamps in a polished floor) and put mullions every
  2.3 m over it.
- Behind the closed blades a soft light burns, warm white low in the middle, blue-white at the
  edges, drifting slowly. It shows wherever a blade turns.
- Sky: near-black #05070a, with the building's light hanging low behind it. Add a tiny noise so
  the dark has no bands.
- Forecourt: a dark concrete slab, joints every 6.5 by 5.5 m, wet enough to mirror the building
  and cars with a slight ripple (see prompt 24). It is lit from the front, from the door
  and by lamps over the cars, whose pool of light grows as the cars arrive.
- The cars outside are lit by one small all-round picture of the night, worked out once: three
  long lamps overhead, a wide soft one behind the camera, the lit front of the building, dark
  everywhere else.
All light in and around the hall is one warm white (1.0, 0.95, 0.88). Use neutral tone mapping.
Nothing here may need a second render, except the floor mirror.
```

---

## 19. Showroom outside: the cars arrive and you look around

While the page loads, the cars appear one by one. The visitor can walk round the building and the front wall answers the pointer.

```text
The showroom is the first section: 9 screens tall, with one pinned screen at the large viewport
height. While the doors are shut the page does not scroll, and everything below is inert, also
for the keyboard.

Cars arrive while the page loads. As each car's file comes in (and has been drawn once off
screen, so nothing stutters), it appears in its place and its headlights catch: off, 0.9, 0.1,
0.7, 0.2, in steps of 0.1 s, then they stay at 0.8. When the preloader lifts, play it once more
for whoever is watching: the lamps come on one car after the other (0.35 s, then 0.09 s apart),
the line over the front draws again in 1.3 s, and the sign flickers on 0.7 s later.

The cars wait fanned out on both sides of the door, as wide on the left as on the right even
with one car less, the outer ones turned out a little more: on a wide screen 4.3 to 13.5 m from
the middle and 12 to 15.9 m in front of the wall, on an upright phone closer together so all
seven are in the picture. See pseudocode: Forecourt.

Camera: 32 degree lens, far enough back for the whole row (42 to 84 m). Drag sideways to walk
round the building, up to 0.7 radians each way, rising 2.6 m per radian. Let go and it glides on
and slows. The pointer leans the view a little.

The front wall answers the pointer: blades near it turn open (up to 60 degrees), and the light
inside spills out. A small blue label "Open" follows the cursor while it is on the wall. When
nobody has pointed for 3 s, a spot wanders over the wall by itself and a slow swell runs through
the blades.

Words bottom left, over a dark shade so the reflections do not fight them: "The car collection"
and "Go in, walk around every car and pick its colour." Bottom right, a button that counts the
cars in: "3 of 7 cars here", with a blue bar growing behind the label, then "Open the showroom".
Clicked early it says "Opening when they are all here" and opens as soon as they are. Under it:
"Click the building, or drag to look around" ("Tap the building, ..." on touch). The words rise
64 px into place in 1.1 s as the preloader is cut away. On upright phones they stack, and the
button spans the width.
```

---

## 20. Opening the showroom: cars drive off, the wall folds open

The moment the whole site is about. One timeline, about seven seconds, that nobody can freeze half way.

```text
Open the showroom on a click or tap anywhere on the picture (on the wall, the wave starts where
you clicked), on the button, on a wheel scroll down, on a flick up on touch (more than 90 px up,
less than 60 px sideways), or on Arrow Down or Page Down. Asked again while it runs, it plays
2.6 times faster.

One timeline of about 7.2 s (see pseudocode: Opening the showroom: one timeline):
- 0 s: the cars start up and pull away towards you, past both sides of the camera and out of the
  picture in 1.6 s, noses lifting, tyre smoke at the rear. The view swings back to the front of
  the building in 2.4 s. The lamps over the forecourt fade from 0.3 s in 1.4 s.
- 0.25 s: the front wall opens. Every blade turns on its own axis by about 86 degrees with a
  springy overshoot, in a wave that spreads from the click (0.085 s per metre, a little random
  per blade). From 1.2 s the blades run sideways and stack against both edges of the gable like
  a folded curtain, outer and low blades first, 1.15 s each. The sign goes out as they turn.
- 0.33 s: light falls out of the door, full after 0.7 s, through the gaps as 22 soft shafts with
  drifting dust.
- 2.5 s: the camera walks in through the door, 4.7 s, ease in and out. Half way it dips 35 cm,
  the lens widens by up to 13 degrees and the view rolls a little, like a step.
- 4.4 s: the light from the door calms down over 2 s.
- Meanwhile the cars come back from behind you (next prompt).
At the end the page unlocks, and scrolling walks you through the hall.

Every blade's movement is a function of the time since opening, so blades and the light between
them always agree, and the wall can run backwards. See pseudocode: Front wall.
Sound: a deep thump, a rattle of blades, a rising rush, two cars passing (the sounds from prompt 8).
With reduced motion there is no opening: you are inside at once, every car in its bay. A
visitor who picks another section in the menu also goes straight in.
```

---

## 21. Cars race in and take their bays

While the camera walks in, the seven cars come back from behind you and swing into their bays.

```text
The car with the longest way goes first. The last bay starts at 1.75 s after opening and each
nearer one 0.28 s later. A drive takes 3.2 s plus 0.14 s for every bay further from the door
(bays are 13 m apart, 13 m to 91 m from the door). The last car parks at about 6.6 s.

Each car:
- appears 36 m behind the camera's starting point, already fast, in a lane 3.5 to 4 m from the
  middle, and brakes all the way (it covers 1 - (1 - a)^2.35 of the way at share a of its time);
- near the end swings out to its spot, 5.1 m from the middle, and turns in with the handbrake:
  from facing down the hall to its nose 34 degrees towards the aisle, body rolling into the
  slide, nose dipping under braking, smoke from the rear tyres;
- stops with its front wheels turned (0.22 rad) and rocks on its springs;
- makes a whoosh as it passes you, a short skid as the slide starts, a thud as it settles, each
  panned to its side.

The hall lights up as the first car runs under it. Every portal frame carries a thin line of
light along its roof, and every other frame also down its legs (over a bay there are no legs).
A frame catches when the leading car is 4 m short of it: 1.5, 0.25, 1.15 in quick steps of 0.05
to 0.07 s, then it settles at 0.72 in 0.9 s. The three frames by the door already burn at 0.55.
Over every car, as it stops, a flat lamp (3.4 by 6 m) comes down from under the roof on two rods
to 5.5 m, in 1.5 s, and lights it.

This runs on time, not on scroll. See pseudocode: Cars driving off and racing in, and Springs
under every body.
```

---

## 22. Inside the hall: seven bays and walking between them

Inside, the scroll is a walk from car to car. Swipes, arrow keys and clicks all lead to the same stops.

```text
The section has 9 stops, one screen of scroll each: 0 in the open doorway, 1 to 7 the cars, 8 the
far end. Where you stand (see pseudocode: Walking the hall):
- Doorway: middle of the hall, 4 m in front of the wall line, eye 1.75 m, looking down the hall,
  46 degree lens (62 on an upright phone).
- A car: across the aisle from it, 2.5 m from the middle (7.6 on a phone) and 2.9 m (4.2) closer
  to the door, eye 1.2 m (1.5), looking at the car, lens 35 degrees (50). Longer cars push you
  back a little. Shift the picture 13% of the width towards the car's side, so the car stands on
  its own side and the words get the other (on a phone shift it up 10% instead).
- Far end: middle, eye 1.9 m, 3 m past the last bay.
Between two stops blend everything with a soft S-curve and cut the corner: swing towards the
middle of the hall on the way, by up to 35%. The camera follows the scroll softly (ease 9).
Speed widens the lens by up to 13 degrees and leans the picture up to 4 degrees. The pointer
turns the view a little. Parked cars turn up to half a radian to keep facing you as you pass.

Ways from car to car (see pseudocode: Getting to a bay):
- scroll;
- drag or swipe sideways: half a screen width is one car, and the hall follows the finger at
  once. Let go and it goes on to the next car that way if you flicked (faster than 0.25 px/ms)
  or got more than 0.22 of the way, otherwise back. Holding still 90 ms before letting go is no
  flick;
- Arrow Left and Arrow Right;
- click a car: the one you stand at opens up close, any other you walk to in 1.9 s;
- the dial (next prompts).
Every jump scrolls with a strong ease-out (1 - 2^(-9t)) in 1.5 to 1.9 s, sends a wave of light
along the roof frames the way you go (62 m/s, fading) and gives every car a sideways push.
On touch, vertical swipes still scroll the page; only sideways swipes walk.
After 450 ms at a car, load its full-detail model and swap it in. On phones the full models
wait until a car is opened.
```

---

## 23. Light walls in the paint colour

Behind every car the side wall folds away and shows a wall of light in the colour of its paint.

```text
The side walls are steel blades too: full height (6.5 m), 0.5 m wide. The 13 m of wall behind a
car belongs to it. To open, its blades first turn on their own axis (about 86 degrees, with a
small overshoot), then run along the wall and stack at both ends of the bay, 0.8 m deep. The
turn runs as a wave in the direction you are walking. Opening takes about 1.4 s, closing 1 s.
Each wall plays a short rattle, panned to its side. See pseudocode: Light walls.

When: in the doorway every wall is open, so the whole hall glows in seven colours. Once you walk,
a car's wall opens when you are within 0.46 of its stop and closes when you are 0.56 away; the
gap stops it from flickering. The wall of an open car stays open.

The light wall: one sheet (14.5 by 7.5 m) behind the blades, brightest along the floor and a
little along the ceiling, darker towards its ends, faint joints every 2.2 m. The car's short
name stands across it in big letters, 6.7 by 2.4 m, centred 3.6 m up, 0.7 m away from the door.
Three kinds (chosen up close, later prompt):
- To match (default): the paint's light colour a quarter brighter, white letters. If that colour
  is pale, a light grey wall with near-black letters instead.
- White: a light grey wall, letters in the paint's light colour (near-black if it is pale).
- Stripes: a dark wall with three leaning stripes, light blue, dark blue and red, 1.9 m wide.
Changes glide in 0.8 s.

An open wall throws its colour into the hall: on the floor, the frames and the car in front of
it. The car's paint must mirror its wall exactly (next prompt).
With reduced motion the walls open and close at once.
```

---

## 24. Paint and floor that mirror the hall

The cars must look like real paint in a real hall. Every highlight is worked out, not rendered twice.

```text
The paint shows crisp reflections of the frames, the lamp above and its light wall, sliding over
the body as you move. Do it without drawing the scene again for each car. Every lamp in the hall
is a simple shape, so follow the reflected ray from the paint and see whether it lands on one
(see pseudocode: Reflections worked out, not rendered):
- the lines of light on the frames: check the next five frames along the ray;
- the flat lamp over the car (3.4 by 6 m, 5.5 m up);
- the car's own light wall, using the same function that draws the wall, so they always agree;
- while you walk round a car, a ring of light 2.35 m up and 5 m out, seen only in its paint;
- the floor: dark under the car, paler further off, so the shape of the car reads.
Make each reflection softer with distance and roughness, and spread it where the surface bends
faster than the pixels can follow, so curves do not sparkle. Paint has a clear coat: glassy
reflections over the colour, plus a little of the colour shining under the coat. Metallic paints
also reflect the hall and the wall tinted by their own colour. Outside, use the night picture.

The floor is a mirror: draw the scene again from below the floor into a smaller picture (half
size, 0.4 on touch, 0.3 once inside), only every second frame, and blur it on the floor with 9
samples on a spiral, taller than wide, like a polished floor. Leave out cars more than about
39 m away, and show the far model of every car in it. A dark skirt below the floor edges, only
seen by the mirror, keeps the sky out of the blurred reflection along the walls.
See pseudocode: The floor mirror.
```

---

## 25. The bay card: rolling horsepower, the dial and the far end

The words beside each car, the radio dial along the bottom, and the way out at the end of the hall.

```text
Beside every car, on the other side of the screen, its card:
- a mileage counter for horsepower: four drums of digits with leading zeros ("0650 PS"). The
  last drum is amber (#ff9d3c) with dark digits, the others black. As the car
  comes up the drums roll from the number of the car next door to this one, 1.1 s, the last digit
  first and each one to the left 0.08 s later, so the numbers turn the way you walk. See
  pseudocode: The rolling counter.
- the maker small above the name, the name very large, the code small and grey after it;
- the car's line (at most 38 characters wide);
- three specs, value above label: 0 to 100, Top speed, Torque;
- a button "Walk around it".
The first car's card is on the left, the second on the right, and so on; the car stands on the
other side. A card is current within 0.42 of its stop. Its parts slide in from the side you walk
towards (8% of the width, plus 2% for each later part) and fade in, 0.9 s, 0.055 s apart. Leaving,
they slide out the other way. A soft dark shade sits behind the words.

The dial along the bottom, like an old car radio with a car at every station: 88 px high, small
ticks every eighth of a stop, tall ticks at every stop, each car's name in bold with its maker
under it at its station. An amber needle with a glow follows the scroll exactly. The current
name turns white. A click walks there in 1.9 s. A dark shade 210 px high lies under it.

At the far end the back wall folds open onto a bright white room, like the section that comes
next. Over it, in dark letters, 1.15 s after you arrive: "Now see them move", with the buttons
"Race them to 100" and "Book a drive" (outline), which scroll to those sections.

Phones: the card spans the width above the dial, its button too. The dial goes edge to edge with
names only, narrower type. On short screens hide the car's line. Only the current card can be
reached with the keyboard, and the counter's number is there as text for screen readers.
```

---

## 26. One car up close: views, drag and zoom

"Walk around it" opens the car up close, in the same hall, without a cut.

```text
Open a car from "Walk around it" or by clicking the car you stand at:
- if you are near it, glide to its stop first (0.9 s); from further away jump there;
- the car rolls out of its bay towards the middle, to 2.3 m from the middle and 2.1 m forward, in
  1.7 s, then rocks on its springs;
- the camera walks round to it in 1.9 s. It never passes through the car: it goes round at a
  distance, and from behind the car it goes by the aisle, where there is room. The longer the
  way, the longer it keeps its eye on the car. See pseudocode: Walking round one car;
- the page stops scrolling; the car's wall stays open; a ring of light appears in its paint.

Up close the camera sits on a sphere round the car: about 6.5 m away on a laptop (10 m on an
upright phone), more for long cars, aimed 0.62 m above the ground, always inside the walls and
above the floor. Lens 36 degrees (46 on a phone). Shift the picture left by 14.5% of the width,
for the panel (on a phone up by 23.5%, for the panel below).
- Drag to turn it round and to look from higher or lower (0.6 to 69 degrees above the ground).
  Let go and it spins on and slows down. Left alone for 2.5 s it starts turning slowly by itself.
- The mouse wheel zooms, about 6% per notch, from 0.72 to 1.25 times the distance.
- Five views: Three quarter, Front, Side, Rear, Top. Each glides there in 1.2 s the short way
  round, and the slow turn then waits longer. Dragging clears the pressed view.
- Arrow Left and Right turn it, Escape closes, Up and Down scroll the panel.
See pseudocode: Views, drag and zoom.
"Back to the hall" (top left, arrow nudging left on hover) rolls the car back and walks you back
to your place, 1.3 s, and gives the keyboard focus back to what opened it. The focus moves to
that button 0.9 s after opening.
With reduced motion everything up close happens at once, and the car does not turn by itself.
```

---

## 27. Paint, light wall and headlights

The panel beside the open car: repaint it, change the wall behind it, switch its lamps.

```text
A panel on the right, 420 px wide, from see-through to near-black. It fades in 0.95 s after
opening, when the camera is nearly there, and its parts rise 22 px into place. A dialog called
"<full name> up close". In it:
- the full name and the car's line;
- "Paint" with the paint's name beside it, and one swatch per paint, 56 by 44 px, shaded like a
  paint chip (lighter left, darker right). The chosen one has a white ring;
- "Light wall": three equal buttons, To match, White, Stripes. The chosen one is white;
- "Headlights": a switch, blue when on. It starts on;
- all six spec rows, label left and value right, thin lines between;
- "3D model by Tripo." or, for the two CC BY models, the maker's name and ", CC BY, adapted.";
- at the bottom "Previous" (outline) and "Next car". They go round all seven: the car rolls
  back, you walk to the next bay (1.5 s), and that car rolls out.
Bottom left, the five view buttons in one dark bar (the pressed one white) and "or drag to turn
it". A tick sounds for paint, a click for the wall and the lamps.

Repainting: the new colour glides in (about half a second), and the light wall follows the new
paint's light colour in 0.8 s. The choice is kept per car and every other section shows it.
Headlights: the switch sets the open car's lamps fully on or off. In the hall the car you stand
at burns at 0.9 and the others at 0.4. Each lamp has a soft glow that only shows when it faces
you, so turning the car makes the glows come and go.

Laptops under 830 px high: tighten the panel, let the middle scroll inside it, keep Previous and
Next stuck to the bottom. Phones: the panel is the lower half of the screen, the views sit
centred just above it, the hint goes, and the back button moves into the top left corner. A
phone on its side: the panel takes 44% of the width.
```

---

## 28. The showroom on phones, with reduced motion and without WebGL

A last pass over the whole showroom, on every shape of screen.

```text
Go through the showroom on these shapes and fix anything that does not fit: upright phones (up to
859 px wide and no wider than 5:4, or anything taller than wide), low laptops (under 660 px high),
short narrow screens (under 640 px high: hide the car's line and the forecourt note), and phones
on their side (wide, under 520 px high).

- The pinned screen uses the large viewport height. Everything that stands on the bottom edge
  (words, dial, panel) is lifted by the difference between the large and the small viewport
  height, so the address bar never covers it.
- Upright phones: a wider lens, the camera further across the aisle and a little higher, the
  picture shifted up so the car sits above its card, the forecourt cars closer together, a
  longer distance round an open car.
- Phone on its side: the header takes a good share of the height, so widen the lens by 4
  degrees, keep the card beside the car at 46% of the width, and make the dial 58 px high.
- Touch: a 0.4 size floor mirror without multisampling, full-detail models only for an open car,
  "Tap" instead of "Click". In the hall vertical swipes scroll and sideways ones walk. On the
  forecourt, during the opening and round an open car, the picture takes every gesture.

Reduced motion: no opening (straight inside), walls and paint change at once, no wave of light,
no wandering spot on the front wall, no slow turn up close, no smooth scrolling, and opening a
car jumps there instead of gliding.
Without WebGL: hide the 3D, make the section one screen tall, and show the seven side pictures in
a row that scrolls sideways, under the title only.

Then test: open the showroom every way, walk to every car by scroll, swipe, keys, dial and click,
open every car, every view, every paint, every wall, the headlights, Previous and Next all the
way round, Back, and the far end. Then again on a phone and with reduced motion.
```

---

## 29. 0 to 100: the page, the lamps and the board

The page half of the race: words, five start lamps, a big clock and a timing board. The 3D strip
comes in the next prompt.

```text
Build the "0 to 100" section. Seven cars leave together, and each reaches 100 km/h in the time its
maker gives for it, in real seconds. It sits on the light paper ground (#eceef1) with ink text.

A section 240vh tall (210vh on upright phones) with one pinned screen of 100svh. Inside, a grid of
two rows: the 3D view on top takes all the room that the timing board below leaves free. The whole
thing always fits ONE screen. Until the first race starts, the view is covered by plain paper.

Top left: the heading "0 to 100" (2.8rem to 7.4rem: 6.1% of the width, at most 12.2% of the
height) and "Seven cars leave together. Each one reaches 100 km/h in the time its maker gives for
it." When the race ends, that line moves 14px up and fades, and in its place rises: "The Chiron is
there 2.2 seconds before the M2. Every gap on the road is a gap in time." Work out both names and
the gap from the data.

Top right, in one spot: five start lamps (bars leaning -18 degrees, grey #cfd4da, lit red #e7222e)
and a clock, "0.0" with a small "s", in very wide, heavy, tabular numerals (4.4rem to 13rem: 11% of
the width, at most 21% of the height). Below them an outline button "Race again", hidden while a
race runs.

The start (see pseudocode: 0 to 100: the start sequence): paper over the view in 0.22s; 320ms
later the cars stand on the grid and the paper fades in 0.45s. After 380ms the lamps light one by
one, 300ms apart. 560ms after the fifth they go out, the clock takes their place, counts to 4.5
(the slowest time) and stops there. The headlights come up with the lamps.

The board: seven columns: Ferrari SF90 2.5s, Porsche 911 2.8s, Lamborghini Revuelto 2.5s, BMW i8
4.4s, BMW M2 4.5s, Maserati GT2 2.8s, Bugatti Chiron 2.3s. Each has a bar 8px high on grey #b4bcc6
that fills from the left with the car's colour as its speed climbs, the speed in km/h in big wide
numerals, the model in bold and the maker in light weight. At 100 the number becomes its time
("2.3 s") and its place fades in: First, 2nd, 3rd... Equal times share a place. The winner's
number turns blue #1c69d4. A car's colour is its paint; a white car takes its accent colour.
Under the board: "The times are the makers' own. The pull in between follows one curve for all
seven." Write the numbers straight into the page each frame, and only the ones that changed.

Start the first race by itself, once, when 60% of the view is on screen and the cars are loaded.
Upright phones: the board becomes seven rows (a 3px bar on top, name left, speed and place right);
lamps and clock sit at the bottom left of the view, the button beside them. Under 740px tall, drop
the note. Phones on their side: the words to the left of the road, no maker names, no note.
Reduced motion: no race, show the finish at once. Screen readers hear each car's time and the
closing sentence. Nothing may jump or reflow while the numbers change.
```

---

## 30. 0 to 100: the race strip

The 3D half: seven cars on a painted strip in daylight, a road that comes to them, and a camera
that keeps all of them in the picture on any screen.

```text
Inside the view, draw a 3D strip in full daylight: seven cars side by side, lanes 2.95m apart, on
pale tarmac painted in the page's own colours, so the road runs out into the paper without a
seam. Draw the whole road in one shader on one large plane.

The road: grain that stretches out with speed; white lines, dashes of 3m in every 7m between the
lanes and solid at both edges; a start grid with one line across, a 5.2m slot for each car and its
name painted in front of it; rubber laid down behind each car as it gets going. From the point
where a car reached 100, a band of its colour runs up its lane to the car, with its time painted
at the start of the band, white on dark colours and ink on light ones. The striped M2 lays down its
three stripes. From about 17m away, everything fades into paper.

Motion (see pseudocode: 0 to 100: one curve for seven cars, and 0 to 100: the road comes to the
cars): every car follows ONE speed curve, stretched to its own time. 100 km/h is drawn at 53% of
real speed, or the field would leave the picture. The cars stay in the middle and the road slides
under them. When the slowest car reaches 100, the 3D clock slows to 16% and all seven roll on
together, so nothing stops dead.

Life: the nose lifts about one degree while the car pulls and settles with one soft rock when the
pull ends; a light shiver until it reaches 100; a little wheelspin off the line; headlights up with
the lamps. Tyre smoke off the line: 16 puffs per tyre, born in the first 1.15s, each living 1.6 to
3.2s, growing and fading.

Light: one sun from over the first lane. The cars never turn, so draw each shadow ONCE, flattened
along the sun, sharp at the tyres and softer further out. White lamp bars across the road every
13m, never in the picture, slide along the paint and the glass as the cars pass under them.

Camera: it works out its own distance so that all seven cars, and at the start their painted names,
fit the free part of the view on any screen (see pseudocode: 0 to 100: fitting the strip to the
screen). Over the race it swings from 17 degrees off one side of the noses to 26 degrees off the
other, rising from 6 to 11 degrees, while the lens closes from 38 to 27 degrees. Upright screens
look down the lanes instead, from 29 rising to 45 degrees. Scrolling turns it a little.

Build the scene 2.5 screens before the section, and use the lighter car models on touch screens.
Must not happen: a car cut off at an edge, the road showing behind the words, a seam at the paper.
```

---

## 31. Wind tunnel: baking the air beforehand

The smoke follows real air. This prompt makes it: four scripts that run once on a computer with a
good graphics card, and the small file per car that the page reads.

```text
The smoke in the wind tunnel follows real air: a flow simulation of each car, done once on my
computer and shipped as one small file per car. It is an illustration, not test data. Write four
scripts that run in this order. They need Node with Playwright, Chrome on a computer with a good
graphics card, and Python with NumPy and SciPy.

1. Triangles: open the running site in Chrome, wait until the cars are loaded, and write each of
   the four tunnel cars as plain triangles in metres, nose forward.
2. Shape: turn the triangles into the grid cells they fill. The tunnel is 12.4m long, 3.6m tall
   and 5.6m wide, with the car's middle 5m from the inlet. Make each car one closed solid: close
   its floor at the measured height (GT2 7cm, SF90 17cm, 911 13cm, i8 14cm), close gaps up to
   5cm, and fill every cell the outside air cannot reach. The open 911 keeps its cabin open down
   to the seats. In every air cell that touches the body, store which way the surface faces.
3. Simulate: a 3D lattice-Boltzmann flow, run with WebGPU in Chrome on an empty local page. Only
   half the tunnel: the middle plane is a mirror. Cells of 2.5cm by default. The wind comes in at
   the front, the roof and the outer side; the floor is a rolling road at wind speed; air may
   slide along the bodywork; a simple turbulence model keeps it steady. Ramp the wind up, let it
   settle, then average many moments into mean velocity, how much the air shakes, and pressure.
4. Bake: resample to 8cm cells, 32 across, 40 up and 155 along, and keep six layers: air along,
   up and sideways, turbulence, pressure, and distance to the car. Store each as signed bytes with
   a fixed unit, each row as differences to its neighbour, all gzipped: 150 to 190 KB a car.
   Then choose 560 starting points for the smoke that pass close to the cars, one list for all.
See pseudocode: Wind tunnel: making the air offline, and Wind tunnel: packing the air and choosing
smoke lines.

On the page: fetch and unpack a car's file in a Web Worker with the browser's own gzip stream,
turn the pressure into a 3D texture, and trace the smoke there too (see pseudocode: Wind tunnel:
tracing a thread of smoke). If the worker fails, do the same on the page. If the files cannot be
read at all, hide the section.
Must not happen: the page waiting on the sums, air leaking through gaps into a car's body.
```

---

## 32. Wind tunnel: the scene and the smoke

The tunnel itself and hundreds of threads of smoke, coloured by the speed of the air, drawn in a
single call.

```text
A section 680vh tall (600vh on upright phones) with one pinned screen: a dark wind tunnel in navy
#050b18. At the far end, 11m behind the car, a fan about 7m across in a short duct, lit blue from
behind, its nine blades blurring with speed while five struts stand still. Under the car a belt
2.3 by 7.2m that runs as fast as the wind, a thin ring of 4m radius with 36 ticks, and a dark glossy
floor that mirrors the car and the smoke. A blue light from the fan behind the car, a white one
from above.

The smoke: 420 threads (240 on touch), each 130 points long (110 on touch) over 17.2m, starting
7.6m ahead of the car from the baked starting points. Draw all of them in ONE call: every thread is
a thin ribbon that turns to face the camera, never thinner than about a pixel.
- Colour by speed: air slower than the wind turns red, air at wind speed pale blue, faster air
  deep blue. So the nose and the wake glow red and the roof blue.
- Puffs of light run along every thread at the speed the air really has there.
- Brightest where it brushes the car, faint where it only stands between you and the car, and
  trembling where the air is rough.
- When the scene is ready the smoke pours in from the front. It never just appears.
- Add the threads up in display colours, not in linear light, so they stay crisp.
See pseudocode: Wind tunnel: drawing the smoke.

The wind has a steady pace, and scrolling adds up to as much again: the fan, the belt and the
smoke answer your hand, and calm down after it.

The cursor steers a wand: 30 more threads (20 on touch), lit along their whole length, from a small
disc where your line of sight meets the car. After 6 seconds without a move it strolls across the
nose by itself. On touch a sliding finger steers it while the page still scrolls up and down, and
its sums run every second frame. See pseudocode: Wind tunnel: the smoke wand.

If frames keep coming late here, draw fewer threads, down to 60%. The mirror needs only 40% of
them. Reduced motion: a slow, steady wind that the scroll does not push.
```

---

## 33. Wind tunnel: four cars painted by the wind

What the scroll does: a front runs down the tunnel and swaps one car for the next, with the makers'
own figures beside them.

```text
Four cars go through the tunnel in this order. The figures are the makers' own.
Maserati GT2 Stradale   Downforce at 280 km/h, 500 kg: "With the wing at its steepest, the air
                        presses half a tonne onto the road. You can see what that costs behind it."
Ferrari SF90 Stradale   Downforce at 250 km/h, 390 kg: "No tall wing here. Part of the tail drops
                        down instead, and the step it leaves does the pushing."
Porsche 911 Turbo S Cabriolet   Drag, Cd 0.33: "That is the Turbo S with a roof. This one is open:
                        the air leaps off the windscreen and tumbles over the seats."
BMW i8                  Drag, Cd 0.26: "Low nose, narrow front tyres, flat floor. The air stays
                        close all the way to the tail."

The opening, top left: "The wind / draws the car" on two lines, then "Every line is air,
simulated around the real shape of each car. Move your cursor to steer the smoke." (on touch:
"Slide a finger across to steer the smoke."). At first the GT2 is only a black shape: the smoke
shows you where it is. After 7.5% of the scroll the words leave with the wind: they slide 7vw to
the right, lean -14 degrees and fade.

A front travels down the tunnel with the wind and swaps whatever it passes: the car, the smoke,
and the figure (500, 390, 0.33, 0.26), as tall as the car, on a wall 2.9m beside it. The front is
halfway through each car at 13%, 34%, 55% and 75% of the scroll, and each swap takes 10% of the
scroll. Behind the front the old car, ahead of it the new one, split along a ragged edge with a thin
bright blue line. Just uncovered, the body shows its pressure colours for about a metre, then its
paint. See pseudocode: Wind tunnel: the front that swaps cars.

Bottom left, the current car's note: the label with its figure, the full name (keep "Turbo S"
together on one line), the text. It slides in from 30px. Bottom right: an outline button "Show the
pressure" (then "Show the paint") with a key that appears beside it: a 6px bar from #1c5fe0
through #c9d2de to #e7222e, "Air pulls" at the blue end, "Air pushes" at the red. Then the four
names GT2, SF90, 911, i8, with a line under the current one; a name scrolls to its car in 2.2s
with a cubic ease in and out. See pseudocode: Wind tunnel: pressure colours.

Camera: one smooth curve through eleven poses, never stopping at one: from the front three-quarter
round the side to the rear three-quarter and back, ending in front. Upright screens step back. On
wide screens the car sits 7% of the width right of the middle; on upright phones it sits low under
the title, then rises 10% of the height to clear the note. Cars wear the paint chosen in the
showroom.
```

---

## 34. Stunts: the fourteen photos

The stunts section is built from free photos. This prompt sets up their data and cuts each one
into the four pictures the section needs.

```text
The stunts section shows fourteen free photos of cars sliding, each on its own card. Put them in
one data list. For each: an id, a name, the car, the place, one line, who took it and a link to the
photo's page, the colour it throws on the room, which way its smoke drifts (about 5% of the picture
per cycle), the card's width-to-height ratio, and three rectangles in points of the original,
which is 3000px wide: the part that is kept, the part a card shows (left, top and height), and the
part that fills a wide screen (if there is none, all that is kept).

   name           ratio  colour   car, and the line
01 Drift          0.8    #b5470f  BMW M2: "Tail out, front wheels pointing the other way."
02 Burnout        0.76   #1746a2  BMW M3, Dnipro: "Front brakes held, rear tyres let go."
03 Tandem         1.4    #0d6d94  BMW Z4 and Nissan 350Z, Middlesbrough: "Two cars in one slide,
                                  a door apart."
04 Donut          0.76   #0b7a80  Seen from above: "Full lock, full throttle, one very small circle."
05 Two wheels     1.2    #b01a30  A Red Bull show: "One side up a ramp. The rest is balance."
06 Mountain road  1.2    #2b6459  BMW M5 Competition: "Smoke all the way round the bend."
07 Launch         0.76   #9c1634  BMW 3 Series, E46: "Both rear wheels dig in at once."
08 Precision      1.3    #434a55  BMW 3 Series, E30: "The barrels stay where they are. That is
                                  the point."
09 Crowd pleaser  1      #bb4a10  BMW 3 Series, E30, Slovakia: "Standing still in front, long gone
                                  at the back."
10 Night shift    1.15   #6d4218  BMW 3 Series, E46: "The headlights show how thick it is."
11 Loose ground   0.8    #6b2140  BMW 3 Series, E30: "Less grip, more angle."
12 Chase          1.4    #86600a  BMW 3 Series, E46, and Mazda RX-7, Wrocław: "The first car draws
                                  the line, the second hunts it."
13 Practice       1.25   #1556b4  BMW 3 Series, E30, Rotterdam: "Every black line is one more try."
14 Countersteer   1.05   #3b46a6  BMW Z4, Middlesbrough: "The front wheels look where the car
                                  wants to go."
Name a car only where the photo or its maker says what it is.

Write a Node script with sharp that cuts every original (named after its number on the photo site)
into four WebP files, with effort 6 and smart subsampling:
- the card picture: all that is kept, scaled so the card's own part is 760px high, quality 70
- the same for phones: 560px, quality 66
- the wide picture: the wide part, 2400px wide, quality 68
- the tall picture for upright screens: the full height of the kept part, 52% of that as width,
  centred on the car, 1500px high, quality 66
The cards use the card pictures. The wide and tall ones are fetched only when a photo is opened.
```

---

## 35. Stunts: the endless road of cards

The section itself: a winding wet road without an end, the photos standing on it as cards, and the
room behind them lit by the photo in the middle.

```text
Build "Sideways": a section 200vh tall with one pinned screen. The extra screen is on purpose:
scrolling through it also moves the slide, by 60% of the width (420 to 1100px).

Top left the heading "Sideways" (3.4rem to 10rem, line height 0.8). Top right, 25.5rem wide:
"Fourteen photos on a bend that never ends. Throw them and they slide like the cars on them."
Under it a steering wheel icon, the hint "Drag to drive", and two 48px square arrow buttons
("Previous photo", "Next photo"), white at 16%, solid white on hover.

One 3D scene in which one unit is one pixel: a 30 degree lens, placed so the view is exactly as tall
as the screen (see pseudocode: Stunts: the road and the card sizes).
- The road: dark wet tarmac lying back 1.08 radians from upright, and winding: it rises and falls
  4.5% of the height and swings toward you and away, one bend every 86% of the width (820 to
  1900px). It goes by at half the speed of the cards. Painted on it, again and again, in heavy wide
  capitals, each followed by three chevrons: "TURN IN", "KICK THE TAIL OUT", "STEER THE OTHER WAY",
  "STAY ON THE THROTTLE", worn through. A white line at the back, red and white kerb blocks along
  the front edge, a dark patch under every card. Its wet patches take the room's colour.
- The cards: the photos in a row, all 48.8% of the screen's height on wide screens, 2% of the width
  apart (14 to 40px), standing on the road and following its rise, fall and bend. The row wraps
  round, so it has no end. Each card lies over the one to its left; the middle one is 3.5% larger.
  Each is mirrored in the wet road: blurred, dark, gone after a short way.
- On every card, drawn into its picture in the site's typeface: the number 01 to 14 at the top
  left; along the foot the name (heavy, wide), the line, the car, "Photo by ..." and a white "Open"
  tab with the word cut out of it, over a dark shade. Cards under 270px tall show only the name, the
  car and a plus. All sizes follow the card's height.
- The room behind takes the colour of the photo in the middle (see pseudocode: Stunts: the room
  takes the photo's colour).

Arrival: the cards wait 1.55 screen widths away and drive in over 2.3s with a strong ease-out when
45% of the pane is visible. Left alone for 2.5s, the slide rolls on at 30px a second until the
cursor rests on a card. A sideways wheel or two fingers on a trackpad move the slide, not the page.
Keyboard: one Tab stop on a hidden list of buttons, one per photo with all its words; arrows go
from card to card, and the focused card slides to the middle with a 4px white rim.
Upright screens (taller than wide): words at the top, the wheel and arrows at the bottom by the
thumb; cards at most 45% of the height and 84% of the width, never wider than tall. Screens under
680px tall (560px on their side) drop the line of text. Load the first card first, then outwards.
```

---

## 36. Stunts: depth and smoke in every photo

Still photos that are not quite still: near things move against far ones when a card turns, and the
smoke in the picture keeps drifting.

```text
Make every photo look alive without a video: near things move against far things when a card
turns, and the smoke in the picture keeps drifting.

Write a Python script that makes one small PNG per photo from its card picture, 320px on its long
side, with three channels:
- red: how near each point is. Use the Depth Anything V2 Small model as ONNX on the CPU, fed at
  about 700px (sides rounded to multiples of 14), and stretch the result between its 1st and 99th
  percentile.
- green: where the smoke hangs. I mark it by hand as one to four ellipses per photo (middle, half
  size and angle, as shares of the picture). Blur them by 3% of the width, and thin them out within
  10% of the width of the car, or the moving smoke would drag the car's edges along.
- blue: the car itself, from a background-removal model.
Show me each data picture next to its photo before we use it.

In the card's shader (see pseudocode: Stunts: depth and moving smoke in a photo):
- Depth: move each pixel's look-up point by (near - 0.4) times a small shift that comes from how
  far the card has turned and from the cursor. Near parts slide, far parts stay.
- Smoke: where green is, slide the picture along the photo's own drift plus a little swirling
  noise. Use two copies half a cycle apart and cross-fade them, so it flows for ever without
  stretching. One cycle takes about 6 seconds.
Load the data pictures without colour conversion and without mipmaps.
Reduced motion: the smoke stands still and nothing shifts.
```

---

## 37. Stunts: throwing, tails, marks and smoke

The part people play with: throw the slide, and every card swings its tail out, burns rubber and
smokes like the car on it.

```text
Make the cards behave like the cars on them. See pseudocode: Stunts: throw, roll and stop on a
card; Stunts: the tail swing; Stunts: tyre marks; Stunts: tyre smoke.

Throw: dragging with a mouse or a finger moves the slide with the hand, 1:1. On release, look at
its speed. Under 40px a second it settles on the nearest card. Faster, it rolls on (the speed
divided by 2.3, at most 45% of the row) and stops on the card nearest to where it would have
rolled. A hard throw keeps its own speed into the stop; anything else glides in at one steady
rate. The arrow buttons glide to the next card. A press that moves 6px or less is a tap: it opens
the card under it (the one nearest the middle wins). The cursor is an open hand, a pointer over a
card, and a closed hand while dragging.

Tails: each card turns about a nearly upright axis, tipped 0.36 radians toward you, by an angle that
follows the speed, up to 0.66 radians. A spring drives it, so the tail swings out, overshoots and
comes back; each card is a little quicker or slower than the next, so they never move as one. A
turned card bends slightly, darkens by up to 30%, a narrow streak of lamp light crosses it, and the
depth in its photo shifts. The wheel icon turns with the middle card, 210 degrees per radian.

Tyres: two per card, 38% of its width out from the middle. Once a card is turned past 0.1 radian
and moves faster than 120px a second (full at 0.42 radian and 700px), they lay dark rubber on the
road. Marks fade over about ten seconds and are forgotten once out of sight. The tyres also puff
smoke: clouds that grow, rise, turn and fade over 2.2 seconds, three in four behind the cards and
one in front, tinted a little by the room's colour.

While the slide moves, "Drag to drive" turns into its speed, "N km/h", where N is the pixels a
second times 0.036. It rises at once and falls slowly. On hover a card grows 2% and brightens 12%,
and the slide stops rolling by itself.

On touch: fewer clouds (70 behind and 40 in front instead of 180 and 110), fewer puffs per second,
the smaller card pictures, and the page still scrolls up and down under a vertical swipe.
Reduced motion: no tail swing, no smoke, no drive-in, and moves are nearly instant.
Must not happen: a drag that ends by opening a card, the page scrolling sideways, old tyre marks
coming round again on the next loop of the road.
```

---

## 38. Stunts: one photo over the whole screen

Any card opens over the whole pane, straight out of its place on the road, with the full photo and
its credit.

```text
A click or tap on a card opens it over the whole pane in 1.15s, eased in and out: the slide brings
it to the middle, it lies flat, grows to the full screen, and its window into the photo widens from
the card's part to as much of the photo as fits the screen around the car. Meanwhile fetch the large
picture (the wide one, or the tall one on upright screens) and fade it in over the card's own
picture in 0.5s. Keep only the last three large pictures in memory. Once the photo covers
everything, stop drawing the road, the room and the smoke. The words on the card fade out early in
the move. See pseudocode: Stunts: one photo over the whole screen.

Over its foot, on a fade to near black: the name in big type (2.4rem to 7.4rem), the line, and
"car, place. Photo by <name>" with a link to the photo. They arrive 0.75s after the click, from 40px
to the right, leaning -8 degrees, in 0.7s. Beside them three buttons: previous, next, and a white
"Back to the road". The heading and the controls above leave to the left, leaning -12 degrees.
- Previous, next, the arrow keys or a swipe of more than 50px: the next photo slides in from the
  side over 0.95s while the old one moves 30% of the width the other way and darkens to a quarter.
- Escape or "Back to the road": it goes back onto the road in 0.95s, and the slide stays on it.
- Scrolling the page more than 3.5% of the section closes it quickly, in 0.5s.
- Opened from the keyboard, the focus goes to "Back to the road", and back to the card on closing.
  Everything behind it is inert while it is open.
Upright screens: the words above, the three buttons in one row below them, "Back to the road"
taking the rest of the width, all clear of the phone's address bar.
Reduced motion: it opens and closes at once.
Without WebGL: no slide; the photos stand in a row you can swipe, with their words and credits.
```

---

## 39. Films: the rev counter of short films

A dial as wide as the screen, with seven short films where its scale would be. This prompt builds the dial and the needle; the next one makes the films open and play.

```text
Build "Films", a dark section 760vh tall with one pinned screen. It is a rev counter as wide as
the screen. Where its scale would be stand seven 10-second films, the quietest first. Scrolling
lifts the needle, and the film under it opens. Draw it with three.js, one unit per screen pixel,
so the HTML figures and buttons can lie exactly on top of it.

Top left, under the header: "Idle to redline" / "Seven short films, the quietest first. Scroll,
and the needle climbs." Once a film is open its name and words replace these, with "Film from
<source> <licence>" at the right:
1 Parked       "A BMW with nobody in it. Nothing runs, nothing moves."
2 Kerbside     "One front wheel at the edge of a car park. Still no driver in sight."
3 Tunnel       "Out of the dark and into daylight, a few lengths behind the car in front."
4 Night shift  "A camera down beside the wheel, and a whole drive across town in ten seconds."
5 Wet track    "Two cars slide round a wet practice track at dusk. A drone has to keep up."
6 Smoke        "A 3 Series coupe, E46, goes sideways past empty stands and leaves in its own cloud."
7 Redline      "Spinning in Soweto: old 3 Series, E30, going round until the smoke hides them."

Wide screens: half a dial standing on the bottom edge. Its radius is up to 49.2% of the width,
leaving 10.5% of the height free at the top (74 to 104px). Rim 4.2% of the radius (15 to 38px).
Hub 36% of the outer radius, raised to 206px while that stays under 43%. The films are slices of
the ring with 3px gaps, equally wide from hub to rim; the first and the last run on a little
below the edge. Figures 1 to 7 are buttons just inside the rim; 7 is red.
Scale on the rim: ten ticks to a thousand, longer at each 500, longest at each 1,000; white behind
the needle, grey ahead of it, red over film 7. In the hub: a big counter, "r/min" under it.

Scroll, 7.57 beats in all: 0.95 for the title, one for each step from film to film, 0.62 resting
on film 7. The needle rests on a film for 62% of its beat and climbs to the next in the rest.
It starts at the stop pin (0 r/min) and reads
1,000 on film 1, up to 7,000 on film 7. Round the counter to tens, with a comma.
The needle hangs on a spring: it overshoots, swings back and bounces off the stop pin. The films
follow without the swing. At the red end it knocks against the limiter and the dial shakes by a
pixel. While it moves it throws red light and a thin shadow on the films it crosses and lifts each
one a little as it passes. See pseudocode: "The needle".

Arrival: when the section top is above 32% of the screen, the lights come on in 0.5s and the
needle sweeps once to the end (1s) and back (1.15s). The scale lights up behind it.
Upright: show only the top of a bigger dial (154 degrees), and turn the dial under the needle so
the open film is always on top. Title above, words below, counter inside the arc. Never shrink
the whole half dial into the width of a phone.
```

---

## 40. Films: the fan, the large view and seven films for the price of two

The film under the needle opens like a fan and can fill the screen. One small video plays all the closed slices.

```text
Make the films open and play. See pseudocode: "The fan".

Fan: before the needle reaches film 1 all slices are equally wide. Then the film under the needle
opens to 66 degrees (56 upright) and the other six share the rest. Between two films the widths
blend with an S-curve, and the whole dial never changes size. The open film lies level with the
scale at full light. The closed ones lie deeper and darker, and their pictures lean with their
slice. Crop each film to the smallest 16:9 frame that covers its slice, around a focus point set
per film, so the subject stays in view. The sides of each slab show the film running on, darker.
Behind the dial, the open film's colours glow far out of focus; near the redline the glow turns red.

Mouse: the slice under the cursor gets half a share more room and lights up, and the dial tilts a
little towards the cursor. Click a film: scroll to it in 1s plus 0.16s per film of distance, ease
in-out. Click the open film, or "Watch it large": it opens like a fan over the whole screen. It
sweeps round to a full circle larger than the screen and pushes the others away to both sides,
1.15s in, 0.95s out. Then show its name, words and credit, "Back to the dial", "Pause" or "Play",
and a 3px line along the bottom for how far the film has run. Escape, the button, or scrolling
away closes it, and the focus goes back to where it came from.
Keys: the arrows go to the next or previous film. Touch: a sideways swipe over 42px changes film,
a tap that moves less than 8px picks one, and up and down still scroll.

Playback. All seven films last exactly 10s, so they can run in step. One small "sheet" video holds
all seven side by side, and every closed slice shows its own tile of it. Only the open film loads
its own sharp video: start it at the sheet's time, and blend to it once its first new frame has
really arrived. Pause every other one. So however many slices you see, at most two videos run.
Load the next film's video quietly. See pseudocode: "One sheet for all closed films".
- Show the sheet's still picture first. Fetch videos only within two screens of the section.
- Phones and tablets use the 960 × 540 films and the half-size sheet, and drop any film more than
  one away from the open one.
- A ring around the open film's rim fills as it plays. Everything stops when out of sight.
- With sound on, a straight-six made of oscillators follows the counter, louder as the needle moves.
Reduced motion: no film plays until "Play" is pressed, the needle jumps without a spring, there is
no sweep, and the large view opens at once. Without WebGL: the films one below the other, each
with its own controls.
```

---

## 41. Films: preparing the films

The page only works because every film is exactly ten seconds long and small. A short script makes them.

```text
Write a Node script that cuts the seven films out of their originals with ffmpeg. It takes a
folder of originals, named after each film's source id, and writes into the public films folder.

Every film: exactly 10 seconds at 24 frames a second, no sound, no metadata.
Pieces taken from each original (start / length, in seconds):
- Parked 5 / 10, Kerbside 1 / 10, Tunnel 3 / 10, Night shift 2 / 10, Wet track 60.3 / 10
- Smoke: four pieces, 1.72 / 3.2, 9.05 / 2.7, 11.81 / 2.6 and 14.5 / 1.5. The original is wider
  than a screen, so crop each piece to 2908 × 1636 from its own left edge (420, 466, 700, 380)
  and keep the side the car is on.
- Redline: two pieces, 0 / 2.15 and 3.8 / 7.85.
Parked: the cabin is nearly black, so lift it (gamma 1.5, contrast 1.06, saturation 1.1).

For each film:
- <id>.mp4: 1600 × 900 (Redline 1280 × 720), H.264 high profile, slow preset, CRF 25, at most
  3,200 kbit/s
- <id>-lo.mp4: 960 × 540, CRF 27, at most 1,500 kbit/s, for phones and tablets
- a key frame every half second, so a film can be started at any moment; fast start for the web
- <id>.webp: one still, 1280 wide, quality 74, from second 1 (Tunnel from second 6)
The sheet: all seven at 672 × 378, two across and four down (the eighth tile black), so
1344 × 1512, CRF 26, at most 3,200 kbit/s. sheet-lo.mp4 at half that size, CRF 27, at most 1,300
kbit/s. sheet.webp as its still, quality 70. Scale with Lanczos everywhere.

In the page, read each tile slightly inside its edge, so no film shows a line of its neighbour.
Put a version number on every film address and raise it when the films change.
Credit every film with its source and licence on the page and in the README. Do not use a film
whose licence you cannot name.
```

---

## 42. All seven: day to night in the car park

All seven cars in one car park seen from above. Scrolling is the time of day.

```text
Build "All seven": a section 460vh tall with one pinned screen. All seven cars stand in a car
park seen from straight above. Scrolling is the time of day: the sun sets, then each car in turn
switches its headlights on and lights up its own name, painted on the ground. At the end all the
lights come on together. Click any car to see it up close in the showroom.

Wide layout: the cars side by side, noses down the page, in painted bays 2.6 to 3.25m apart.
Keep 76px free at the top. In front of the noses is a 1.65m strip with each car's name small, then
up to 4.9m of ground for big words: "All" at the left margin and "seven" at the right, on one
baseline. Always show at least 24m of ground across. Use one plan for the 3D and for
the invisible buttons that lie over each car, so they always line up. Keep the heading and the car
names in the HTML for screen readers. The picture is a window lying on the ground: its edges never
move, only the eye above it. See pseudocode: "A window on the ground".

Scroll (share of the section):
- 6% to 21%: night falls. Pale grey asphalt turns golden, then dusky red, violet, almost black.
  The sun drops from about 58 to 7 degrees and the shadows grow long. The low sun warms one corner
  and leaves the far one violet. A band of street light slides across every roof.
- 20% to 84%: the cars take turns, one seventh each. That car rolls out 0.6m, switches on its
  lights, and its big name (centred under it, kept inside the margins, its code small beside it)
  lights up from the car outwards in about half a second. Below: its line and two figures, such
  as "1,000 PS" and "2.5 s to 100". With no car up: "Pick a car to walk around it."
- From 85%: every car's lights, one after the other, 0.6% of the scroll apart.
Headlights paint two pools each, a bright core and a soft skirt, in the car's own tint, from warm
(M2, 911) to laser blue (i8, Chiron). Names are ink by day and white in the light at night.
See pseudocode: "Sun and lamps from the scroll".

Arrival: when the section top passes 45% of the screen, the cars come in from the top, 17m out,
1.9s each, 0.13s apart, strong ease-out, noses dipping as they brake.
Hover a car and it takes the turn. Scrolling more than 1.2% lets go, so a resting mouse never
holds the story back. Click: dive down to the car in 0.75s, fade to night colour, open it there.
The header turns light at sunset: the section is "paper" for its first 54vh, then "dark".

Upright: turn the park a quarter so the cars stack like a list. Each row is a real button (name,
code, maker, power, 0 to 100) standing in its car's beam, "All seven" as a heading on top, and no
painted words. Under 345px wide drop the last figure. Reduced motion: cars parked, lights and names
set at once, no dive. Without WebGL: a plain list with the side pictures.
```

---

## 43. Book a drive: the stage that takes the car's colour

The last stop before the footer is a demo form. This prompt builds the stage with the car and the wall of light; the next one builds the pass.

```text
Build "Book a drive", where the header's button leads: a dark section 138svh tall with one
sticky screen. It is a demo form that prints a pass. Nothing is sent or saved.

Lay the wide screen out in units: one unit is 1vw, but never so large that the pass (about 43
units tall) stops fitting under the header. The pass is 25 units wide, at the right. The rest is
the 3D stage: one car in front of a wall with a slash of light leaning 9 degrees, in the car's
light colour. Top left over the stage, white: "Take" / "one out" (5.4 units). At the bottom:
"Which one?" and seven cards in a row, each with the side picture and the short name.

The wall: dark upright fins every 0.3m, the slash as a lightbox (a little hotter in the middle)
and the car's short name in big letters: white, or dark where the slash behind them is pale. A
polished floor mirrors it all, with a pool of lamp light and the headlights' patches.

When 45% of the stage shows, the lamps catch with a flicker (0.8, 0.1, 0.9, 0.3, then fully on
in 0.6s) and the first car drives in. Pick another car: the old one pulls away to the right
(1.15s), and 0.42s later the new one comes from 11m left (1.9s, slowing down), lights on as it
leaves the dark, nose dipping as it stops. The wall repaints from left to right just ahead of
its nose: new light, new name, a hot line at the front. See pseudocode: "The wall".

The page takes the car's colour: put its light colour into one CSS variable, and let the slash on
the chosen card, the slash behind the picture on the pass and the 3D wall all use it. Mouse only:
a card's slash grows in 0.55s on hover. The chosen card turns paper with ink text, and its
picture moves forward 3% and grows to 1.06.

The camera looks at the side of the car, a little towards its nose. It keeps the car clear of the
pass, the header and the cards (gliding when they change), turns a little with the mouse and
moves in 5% as you scroll through. A car repainted elsewhere on the page comes in in that paint.

Narrower than 1080px, lower than 520px or narrower than 3:2: the stage first (72svh, at most
620px, at least 420px), the pass below it on ink. The cards scroll sideways, 112px each, with
snap. Under 600px wide the heading is one line. Phone on its side: stage full height, 96px cards.
Touch: lighter car models and a smaller floor mirror. Reduced motion: everything is simply there.
Without WebGL: the side picture over a painted slash.
```

---

## 44. Book a drive: printing the pass

The pass is the form. You fill it in where it will be printed, and it is stamped as a demo.

```text
Build the pass: printed paper (paper colour, ink text) with half-round notches where the stub
meets the main part and a dashed tear line between them.

Main part: "Bayline", the maker and "Bay N" in a row; the car's name huge (5, 4.4 or 3.4 units
by its length); a 25:12 picture; "Paint" with the paint's name, and one swatch per paint (a
gradient from lighter to darker, the chosen one ringed in ink).
Stub: "Driver" with a field "Your name" (at most 26 letters); "Day" with the next seven days from
tomorrow as chips (short weekday over the date, the Saturday picked first) and the full day in
the label, such as "Sat 20 December"; the blue button "Make my pass"; and under it "A design
demo. Nothing is sent or saved."

The pass rises out of the floor like a ticket from a printer: from 64svh below, 1.25s, after
0.25s, when 45% of the stage shows. Its shadow follows. With a mouse it tilts towards the cursor,
up to 3 degrees sideways and 2 up or down.

The picture: first the side picture slides in (1s). Then, once the car has stopped, its paint has
settled, the wall is finished and the lamps are fully on, take a real photo of the stage with a
second camera far away and a narrow lens, other cars and the wall word hidden. Wipe it in over
the drawing from left to right in 0.9s. A new car or paint takes a new photo.

"Make my pass" without a name: "The pass needs a name on it." in red, the field marked, focus
there. With a name: the stub tears off (0.7s, ends tilted 1.4 degrees) and shows Driver and Day,
and a red stamp "Demo pass, not a booking" slams down after 0.55s, from twice its size, tilted -6
degrees. Buttons: "Save the pass" and "Bring it back". On the stage the headlights flash twice,
the car pulls away to the right drawing two red tail-light lines, and your name (its first word
if longer than 12 letters) is what it leaves on the wall. If the pass sits below the stage,
scroll up so you see it leave. "Bring it back" brings the car back and the form with it.
"Save the pass" draws the pass again as a PNG 1080px wide, adds "Unofficial design concept, not
connected to <maker>." and downloads it. See pseudocode: "Making the pass".
Never send anything, keep the name, or look like a real booking.
```

---

## 45. The end: seven letters in a dark hall

The footer's stage: the site's name as seven loose solid letters, waiting for a car.

```text
Build the footer's stage: one screen (at least 540px tall), almost black (#020304), with the
site's name as seven loose solid letters, B A Y L I N E, on a polished floor, and a car you can
drive into them. Until the 3D is ready show "Bayline" as text (width 125%, weight 800, 15.5vw).

Letters: trace the seven outlines from Archivo at width 125% and weight 800, as straight lines and
curves, and extrude them: 2.25m tall, 0.74m deep, small rounded edges but a dead flat front and
back. White from the front (#e8ecf1). From the side you see three stripes inside: red, dark blue,
light blue. Gaps from one letter to the next: 0.24, -0.3 (A tucks under Y), 0.06, 0.3, 0.3, 0.3m.
Each letter stands in its own painted bay. One lamp hangs over each, 4.9m up; these and the car's
headlights are the only light. A lamp burns fully while its letter stands, at 12% once it is down.
Upright screens: BAY over LINE in two rows, the camera looking down more steeply.

Arrival: when 45% of the stage shows, the letters drop out of the dark from 8m, 85ms apart,
speeding up as they fall (about 0.55s each). Each lamp flickers as its letter lands, and the view
shakes a little. Then the car (the GT2 Stradale first) drives in from the left and parks in front.

Physics with cannon-es: gravity 13 m/s², friction 0.38, almost no bounce. Each letter is a body
of one or two boxes (A, Y and L have two), 70kg plus 45kg per metre of width. The car is a moving
body of two boxes, body and cabin. Unseen walls at the sides and the front keep everything in the
picture. Step the physics at least 100 times a second, so a fast car cannot pass through a letter.

In a bar at the bottom: "Press anywhere and the car drives there. The letters are not bolted
down." (1.1s after arrival; it goes at the first letter down). Then "3 of 7 down", and once the
last one falls "All seven down in 12.4 s", timed from the first hit.
Buttons: "Stand them up" (after the first hit) and "Back to the top" (a 2.6s scroll).
Stand them up: all letters lift 1.5m and turn upright (0.95s, 45ms apart), wait until the car is
out of the way (the car drives back to its bay, at most 3.5s), and drop back into place, 70ms
apart. Leaving the section puts everything back for next time.
Redraw shadows only when something moved. Reduced motion: letters and car are simply there.
```

---

## 46. The end: drive into the letters

The car drives like a car, not like a cursor, and the credits double as the list of cars to drive.

```text
Make the car in the footer drive. See pseudocode: "Driving to a point".

- Mouse: press, and the car drives to that spot on the floor; hold and move, and it follows.
  Finger: tap to send it, drag sideways more than 12px to lead it; up and down still scroll.
- The spot is the floor under the pointer, kept 0.7m inside the ends of the name and between the
  back row and the front. Treat the bottom 96px, where the buttons are, as the lower edge.
- Under the pointer a parking bay is painted: four corners, joined into a full outline once you
  press. It turns to face the way the car will come in, never more than a quarter turn.
- Its pace comes from the car's own 0 to 100 time: quicker cars pull harder and run faster. It
  brakes in time to stop on the spot, slows for tight turns, backs up when the spot is close
  behind it, and gives up on a spot it cannot reach instead of circling it.
- Steering with a 2.65m wheelbase. In fast turns the tail steps out and comes back. The body dips
  on the brakes, lifts on the gas and leans in turns. Parked, its front wheels follow the pointer.
- Arrow keys while the stage has focus: up drives, down reverses, left and right steer. They cannot
  take the car out of sight. Escape leaves the stage.
- Headlights: two soft cones in the air and one light that casts shadows. They turn up to 0.3 rad
  towards the pointer. The car is lit by whichever letter lamps are near it.
- Behind it the car leaves a band of three stripes, light blue, dark blue and red, that fades
  out over 7s.
Hitting a letter counts only above 0.8 m/s. Push it near the top so it goes over its long edge
instead of sliding. The car loses 10 to 30% of its speed, less when it is heavy, and the view
shakes with the speed. A letter shoved off its spot that is still standing loses its balance after
a moment. See pseudocode: "Letters that fall over".

Under the stage, the credits are also the list of cars: "Pick a car to drive", seven names as
buttons, each with "Model by <maker>" as a link. A bar in a light shade of that car's current
paint runs along the top of the one you drive (0.6s). Pick another: the car leaves to the nearer
side and the new one comes in from the left in its chosen paint. If the stage has nearly left the
screen, scroll up to it first (1.2s). Then two notes:
"The i8 and the M2 were shared on Sketchfab under CC BY 4.0. The other five were generated with
Tripo. All seven were simplified, rescaled and given new paint for this site."
"Bayline is an unofficial design concept made for a portfolio. It is not connected to or approved
by any car maker. The names and badges belong to the companies that make the cars. Figures are
those published for each car when new; check with the maker before relying on them."
Four names then three; seven across from 1280px; two columns on upright phones. From 1000 × 540
the whole footer fits one screen: the credits take what they need, the stage the rest.
```

---

## 47. Final check on every screen

The last prompt. Run it once everything is in, and again after any big change.

```text
Go through the whole page as a visitor would, from the preloader to the footer, on these screens:
a laptop at 1536 x 864 and at 1920 x 1080, a small laptop at 1280 x 720, a phone upright at
390 x 844, the same phone on its side at 844 x 390, and a tablet.

On every screen, check:
- Nothing is cut off. "Next car" and every other button can be reached without scrolling a panel.
- The header shows the right section and hides and returns as it should.
- Every 3D section is ready before you reach it. No pause longer than a frame while you scroll.
- The browser console shows no errors and no failed requests.
- Every button works with the keyboard and shows a focus ring. Touch targets are at least 44px.
- A paint picked in the showroom is the paint of that car in the race, the car park, the booking
  stage and the footer.

Then turn on reduced motion and go through it again: no opening film, no smooth scroll, the race
shows its result, nothing swings or drifts. Then turn off hardware acceleration in the browser:
the 3D sections must give way to side pictures, and the page must still make sense.

Hosting: the site has no server code, so build it as static files. Let browsers keep car files,
films and photos for a week. When a car's files change, raise its version number so visitors get
the new ones. Never put the original, unprepared models in the public folder.

Report what you changed and what you could not fix.
```
