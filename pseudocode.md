# Pseudocode: how the moving parts of Bayline work

Language-agnostic steps that explain the logic. This is not the source code and is not copied from
it. Any programmer can turn it into the language they use.

**Conventions**

- `clamp01(x)` keeps x between 0 and 1. `lerp(a, b, t)` goes from a to b as t goes from 0 to 1.
- `dt` is the time since the last frame, in seconds.
- `ease(rate)` = 1 − e^(−rate · dt). `value = lerp(value, target, ease(rate))` follows a target
  smoothly at the same speed on any screen.
- `part(x, a, b)` = clamp01((x − a) / (b − a)): how far x has come on its way from a to b.
- `smooth(a, b, x)` is an S-curve: 0 below a, 1 above b. `smooth(x)` means `smooth(0, 1, x)`.
- `smoother(x)` = x³ · (6x² − 15x + 10): an S-curve with an even softer start and end.
- `inOut(x)` is a cubic ease in and out. `overshoot(x, s)` eases out, runs past 1 by an amount set
  by s and comes back.
- `strip(d, half, soft)` is 1 inside a band of half-width `half` and falls to 0 over `soft`.
- A spring has a value, a speed, a target, a stiffness and a damping. Each step:
  speed += ((target − value) · stiffness − speed · damping) · step, then value += speed · step.
- `side` is +1 for a car on the right wall of the hall and −1 on the left.
- `upright` is 1 on a phone held upright and 0 on a wide screen.
- Distances in the showroom, the race and the tunnel are metres. In the hall you enter at z = 0 and
  walk towards minus z. In the stunts section one unit is one pixel of the page.

## Contents

1. [Rooms in one canvas with panes](#1-rooms-in-one-canvas-with-panes)
2. [Building rooms in short turns](#2-building-rooms-in-short-turns)
3. [Warm-up: every part drawn once](#3-warm-up-every-part-drawn-once)
4. [The resolution pacer](#4-the-resolution-pacer)
5. [Even frames on fast screens](#5-even-frames-on-fast-screens)
6. [Sound: noise, tones and an engine](#6-sound-noise-tones-and-an-engine)
7. [The logo as one line](#7-the-logo-as-one-line)
8. [Preloader film: line, car, logo](#8-preloader-film-line-car-logo)
9. [The name that fills while loading](#9-the-name-that-fills-while-loading)
10. [Parking in the header and folding the sheet](#10-parking-in-the-header-and-folding-the-sheet)
11. [The nav light and the gable](#11-the-nav-light-and-the-gable)
12. [Hide on scroll down, return on scroll up](#12-hide-on-scroll-down-return-on-scroll-up)
13. [Slat buttons](#13-slat-buttons)
14. [Materials from part-name endings](#14-materials-from-part-name-endings)
15. [Repainting: colour over a shading picture](#15-repainting-colour-over-a-shading-picture)
16. [Far models: same points, fewer triangles](#16-far-models-same-points-fewer-triangles)
17. [Side pictures with a see-through background](#17-side-pictures-with-a-see-through-background)
18. [Springs under every body](#18-springs-under-every-body)
19. [Forecourt: where the cars wait and how you look round](#19-forecourt-where-the-cars-wait-and-how-you-look-round)
20. [Front wall: blades that turn and fold away](#20-front-wall-blades-that-turn-and-fold-away)
21. [Opening the showroom: one timeline](#21-opening-the-showroom-one-timeline)
22. [Cars driving off and racing in](#22-cars-driving-off-and-racing-in)
23. [Walking the hall](#23-walking-the-hall)
24. [Getting to a bay](#24-getting-to-a-bay)
25. [Light walls](#25-light-walls)
26. [The light wall picture, shared by wall and paint](#26-the-light-wall-picture-shared-by-wall-and-paint)
27. [Reflections worked out, not rendered](#27-reflections-worked-out-not-rendered)
28. [The floor mirror](#28-the-floor-mirror)
29. [The rolling counter](#29-the-rolling-counter)
30. [Walking round one car](#30-walking-round-one-car)
31. [Views, drag and zoom](#31-views-drag-and-zoom)
32. [0 to 100: one curve for seven cars](#32-0-to-100-one-curve-for-seven-cars)
33. [0 to 100: the start sequence](#33-0-to-100-the-start-sequence)
34. [0 to 100: the road comes to the cars](#34-0-to-100-the-road-comes-to-the-cars)
35. [0 to 100: fitting the strip to the screen](#35-0-to-100-fitting-the-strip-to-the-screen)
36. [Wind tunnel: making the air offline](#36-wind-tunnel-making-the-air-offline)
37. [Wind tunnel: packing the air and choosing smoke lines](#37-wind-tunnel-packing-the-air-and-choosing-smoke-lines)
38. [Wind tunnel: tracing a thread of smoke](#38-wind-tunnel-tracing-a-thread-of-smoke)
39. [Wind tunnel: drawing the smoke](#39-wind-tunnel-drawing-the-smoke)
40. [Wind tunnel: the front that swaps cars](#40-wind-tunnel-the-front-that-swaps-cars)
41. [Wind tunnel: pressure colours](#41-wind-tunnel-pressure-colours)
42. [Wind tunnel: the smoke wand](#42-wind-tunnel-the-smoke-wand)
43. [Stunts: the road and the card sizes](#43-stunts-the-road-and-the-card-sizes)
44. [Stunts: throw, roll and stop on a card](#44-stunts-throw-roll-and-stop-on-a-card)
45. [Stunts: the tail swing](#45-stunts-the-tail-swing)
46. [Stunts: tyre marks](#46-stunts-tyre-marks)
47. [Stunts: tyre smoke](#47-stunts-tyre-smoke)
48. [Stunts: the room takes the photo's colour](#48-stunts-the-room-takes-the-photos-colour)
49. [Stunts: depth and moving smoke in a photo](#49-stunts-depth-and-moving-smoke-in-a-photo)
50. [Stunts: one photo over the whole screen](#50-stunts-one-photo-over-the-whole-screen)
51. [The needle](#51-the-needle)
52. [The fan](#52-the-fan)
53. [One sheet for all closed films](#53-one-sheet-for-all-closed-films)
54. [A window on the ground](#54-a-window-on-the-ground)
55. [Sun and lamps from the scroll](#55-sun-and-lamps-from-the-scroll)
56. [The wall](#56-the-wall)
57. [Making the pass](#57-making-the-pass)
58. [Driving to a point](#58-driving-to-a-point)
59. [Letters that fall over](#59-letters-that-fall-over)

---

## 1. Rooms in one canvas with panes

```text
ONE canvas, fixed behind the page
every 3D section registers: its room, its pane (the sticky screen), its track (the tall section)

EVERY FRAME (animation ticker):
    IF this is not a frame to draw (see "Even frames"): add its time to unusedTime ; stop
    dt = min(0.05, unusedTime) ; unusedTime = 0
    IF the canvas changed size: resize the renderer ; mark every room for resizing

    FIRST measure everything, THEN draw        # the other way round = one layout per room
    FOR each section:
        paneBox  = pane's box on screen, or none if the pane has left the page
        trackBox = track's box, or the pane's box
        anyMoving = anyMoving OR trackBox.top differs from last frame

    IF the preloader covers the page: draw only 1 frame in 8        # nobody sees it yet
    IF the logo drives to the header: every 2nd frame at full pace, # it needs the chip too
                                      and send nothing new to the chip

    FOR each section with a paneBox:
        visible = paneBox overlaps the screen by more than 1 px
        tell the room whether it is visible ; IF not: next
        IF paneBox changed size: resize the room (width, height, pixel ratio)
        IF it has a track: progress = clamp01(-trackBox.top / (trackBox.height - paneBox.height))
        let the room move on by dt
        viewport + scissor = paneBox, flipped (the chip counts from the bottom), clipped to screen
        draw the room
    scissor off
    IF something was drawn AND nothing else is going on:
        tell the sharpness guard (frameGap, anyMoving)
```

---

## 2. Building rooms in short turns

```text
turnLength = 40 ms while the preloader covers everything
             10 ms once the showroom can be seen
              5 ms while visiting
             12 ms while a section waits for its room

betweenPieces():                               # long jobs call this between small pieces
    IF less than turnLength since the last frame: go on at once
    ELSE wait for the next animation frame, then one more task   # the frame is drawn first
         at most 150 ms                         # a tab in the background draws no frames
    remember now

START:
    load the 3D code at once
    wait until the preloader's car has risen (1 s into the film), at most 2.5 s
    make the showroom, with nothing else going on
    FOR each room in page order (0 to 100, wind tunnel, stunts, films, all seven, booking,
                                 footer):
        wait while the doors are opening OR the logo has not parked
        makeRoom(it)

makeRoom(room):                                # once per room, whoever asks first
    shared reflections ready? (made once, before the first room)
    load its code chunk ; make it ; size it for this screen ; load its files
    warm it up (next section) ; hand it over

WHEN a section is about 2.5 screens away:
    turnLength = 12 ms ; makeRoom(its room) now, ahead of the queue
    WHEN done AND no other section is waiting: turnLength = 5 ms
```

---

## 3. Warm-up: every part drawn once

```text
# The first time a part is drawn the page stands still: its shader is built, its shapes
# and pictures travel to the graphics chip. All of that happens here, beforehand.

alreadyOnChip = a weak set of shapes, shader programs and pictures

warmUp(room, only = the whole room):
    FOR each distinct material in "only":
        compile it for the screen ; betweenPieces()
        IF the room has a floor mirror: compile it for the mirror too ; betweenPieces()
    REPEAT every 15 ms UNTIL every shader program says it is ready

    batch = [] ; weight = 0
    FOR each part that is drawn:
        IF its shape, shader and pictures are all in alreadyOnChip: skip
        add them to alreadyOnChip ; batch += part
        weight += triangles + 4000
        IF weight > 8000: queue(batch) ; batch = [] ; weight = 0
    queue(batch)
    wait until every queued batch has been drawn

AT THE START OF EVERY FRAME (canvas loop, before the real drawing):
    take one batch                    # if someone waits: as many as fit in half a turn
    hide every other part ; show the batch ; culling off ; shadow maps must update
    draw into a 2 x 2 pixel corner of the screen
    IF the room has a mirror: draw once more into a 2 x 2 half-float picture
    put every setting back            # the real frame then paints over the corner
```

---

## 4. The resolution pacer

```text
ratio  = screen's pixel ratio, at most 1.75 (touch: 1.5)
lowest = 0.8 (touch: 1)
lateScore = 0 ; normalGap = 16 ms ; failedTests = 0 ; pauseFrames = 0

EVERY DRAWN FRAME with frameGap ms, only while nothing else is going on:
    IF frameGap >= 150 ms OR failedTests > 2: ignore     # the tab was away, or we gave up
    IF a test runs:
        add frameGap ; IF fewer than 40 frames yet: return
        IF their average < normalGap before * 0.92: keep the new ratio ; return
        failedTests += 1 ; pauseFrames = 900
        ratio = the old ratio                       # pixels were not the problem
        return
    normalGap += (frameGap - normalGap) * 0.05
    IF pauseFrames > 0: pauseFrames -= 1 ; return
    lateScore = max(0, lateScore + (frameGap > 19.5 ms ? 2 : -1))   # a late frame counts double
    IF lateScore <= 50 OR ratio <= lowest + 0.05: return
    waitedMs += frameGap
    IF something on the page moves AND waitedMs < 1200: return   # change it while all is still
    start a test: remember the old ratio and normalGap
    ratio = max(lowest, ratio * 0.82)
    resize the canvas and every room
```

---

## 5. Even frames on fast screens

```text
# A fast screen asks for 120 or 144 frames. A computer that cannot keep up draws one
# quick frame and one slow one by turns, and that looks worse than a steady half.

n = 1 ; screenFrame = 16.7 ms ; testingFull = false ; chances = 2 ; quietFrames = 0

EVERY SCREEN FRAME, drawn or not:
    otherWork = a room is being built OR warmed up OR logo not parked OR not our frame
    frameGap = now - previous ; previous = now ; IF frameGap < 2 OR frameGap > 100 ms: return
    keep frameGap
    IF testingFull AND NOT otherWork AND frameGap > 1.5 * screenFrame: lateOnes += 1
    IF NOT testingFull AND NOT otherWork AND n > 1 AND chances > 0:
        quietFrames += 1
        IF quietFrames > 120: testingFull = true ; lateOnes = 0 ; clear the kept gaps
    EVERY 48 KEPT GAPS:
        screenFrame = the 4th shortest kept gap        # the very shortest may be a slip
        IF testingFull AND lateOnes > 48 * 0.1:
            testingFull = false ; quietFrames = -1200 ; chances -= 1   # next try much later
        clear the kept gaps ; lateOnes = 0
    n = 1 IF testingFull OR screenFrame > 9 ms
        ELSE round up (11.5 / screenFrame)        # 120 and 144 Hz: 2 ; 240 Hz: 3

isOurFrame():                                     # same answer for all who ask this frame
    IF already asked this frame: return the same answer
    ours = n == 1 OR now - lastOurs > (n - 0.5) * screenFrame   # by the clock, not a count
    IF ours: lastOurs = now
    return ours

Smooth scroll asks first in the frame, then the 3D canvas: scroll and picture move together.
```

---

## 6. Sound: noise, tones and an engine

```text
ONCE, on the first click that can make sound:
    audio context ; master volume 0.7 -> compressor -> speakers
    whiteNoise = 2 s of random samples
sound button: master glides to 0 or to 0.7, time constant 0.08 s

noiseBurst(startDelay, length, fromHz -> toHz, filter, Q, loudness, fadeIn, side):
    loop whiteNoise through the filter ; its frequency slides exponentially
    volume 0.0001 -> loudness within "fadeIn" -> 0.0001 at the end
    place it left or right by "side"
oscBurst(...): the same with one oscillator instead of the noise

passingCar(side, startDelay):                    # the pitch falls as it goes by
    FOR (factor, level) IN (1, 0.16), (1.5, 0.08), (2.02, 0.07):
        sawtooth 205 * factor -> 118 * factor Hz, 1.15 s, fadeIn 0.42 s
    noiseBurst 1500 -> 420 Hz, 1.1 s, fadeIn 0.42 s

engineSound(rpm, throttle 0..1):                  # a straight six: three bangs a turn
    IF it is not running AND throttle < 0.02: return
    ONCE: four oscillators -> low-pass (Q 2.5) -> volume -> master
          x1 sawtooth 0.5 ; x0.5 triangle 0.42 ; x2.01 sawtooth 0.16 ; x0.25 sine 0.22
    base = max(650, rpm) / 20
    every oscillator glides to base * factor ; low-pass glides to 220 + 3.2 * base
    IF throttle > 0.02: volume -> 0.05 + 0.13 * throttle, quickly
    ELSE:               volume -> 0, slowly ; IF quiet for 3 s: stop all and take it down
```

---

## 7. The logo as one line

```text
LOGO = three strokes + the name, inside a 1440 x 400 box, all kept as points

stroke(points, thickness pairs):
    smooth Catmull-Rom curve through the points, 16 steps per span
    measure the length along it ; resample into 96 equal steps
    halfWidth(i) = between the two nearest (share, width) pairs, eased with smooth(), / 2
    band = every point pushed out by halfWidth on one side,
           then back along the other side          # one closed outline that can be filled

nameShape("BAYLINE"):
    pen = start
    FOR each letter:
        outline points in cap-height units ; curves cut into 5 steps
        each point moves right by 0.215 * its height above the baseline   # the 12.13° lean
        pen += letter width - 0.068 + kerning for this pair            # A and Y pulled close

HEADER:    all bands and letters as ONE SVG path, filled with the text colour
PRELOADER: draws the same points on its canvas
           -> the film's car can be swapped for the header's logo without a jump
```

---

## 8. Preloader film: line, car, logo

```text
# One drawing that depends only on the time t, so a ghost can ask where it was earlier.
# Depth: each point of the side drawing sits half the car's width (270 units) out from
# the middle, less at both ends and towards the roof. The far side is its mirror.

carAt(t):
    spread  = overshoot(part(t, 0, 0.34), 1.1)              # the line shoots out
    raised(x) = overshoot(part(t, 0.34 + 0.00025 x, 1 + 0.00025 x), 1.7)
                                                            # tail first, nose 0.36 s later
    spin    = -2 turns * (1 - overshoot(part(t, 0.16, 1.72) ^ 1.35, 0.55))
    depth   = smooth in over 0.12..0.42 s, out over 1.14..1.6 s   # 0 = the flat logo
    tilt    = 0.32 * depth                                  # a little towards the eye
    AFTER 1.6 s, s seconds later: height *= 1 - 0.13 * e^(-9 s) * sin(22 s)   # on its springs
    + waiting turns and the drive (next sections)

screen point = perspective with the eye 2700 units away ; logo = 19% of width, 190..360 px

EVERY FRAME (in the worker):
    the sheet
    IF depth > 0: 8 ghosts at t - i * 24 ms, bare lines in trail blue, fading out
    IF depth > 0: lines across the body, two wheels with 5 spokes turning 9 rad/s,
                  kidneys and lamps in front ; each only where it faces the eye
    the near side as filled bands
        line weight 0.3 -> 1 over 1.1..1.6 s, plus a +50% swell at the stop
    the name (next section)
    while it stands: a blue light of 5 short pieces runs along the body, once every 1.52 s
frame time at most 0.05 s while it waits     # a late frame only slows the film
         at most 0.12 s once it drives       # the page is open under it: keep to the clock
```

---

## 9. The name that fills while loading

```text
reported = 0 ; lastNews = 0 ; fill = 0

WHEN the page reports progress p, and p > reported: reported = p ; lastNews = t
    0.14 at once ; 0.3 when the 3D code is in
    0.45 + 0.5 * (cars that have pulled up / 7) once the showroom can be seen
    1 when all cars are there, OR 2.5 s after the showroom showed, OR at 15 s

EVERY FRAME, once the logo stands (t > 1.96 s):
    goal = 1 IF reported >= 1
           ELSE min(0.94, reported + 0.2 * (1 - e^(-(t - lastNews) / 3)))   # creeps on
    rate = clamp((goal - fill) * 6, 0, 0.9) per second       # when reported is 1: 0.5 .. 2.6
    fill += rate * dt
    IF fill >= 1 AND no turn is half done: leave for the header
    ELSE IF fill < 0.8 AND 1.55 s since the last turn began:
        a turn of 0.85 s, overshooting a little: once round, the next one over the roof

THE NAME, from t = 1.46 s:
    first 0.62 s: 5 horizontal strips shoot in from alternate sides (1500 units away),
                  35 ms apart, 0.42 s each, ease-out ; then dim to 22%
    after that:   the dim name + the full name clipped at a leaning edge
                  edge = lerp(left of the name, right of the name, fill)

SKIP or Esc: reported = 1 ; the film's clock runs 2.4 x until the drive starts
```

---

## 10. Parking in the header and folding the sheet

```text
goal = the header's logo box and bar box, measured on the real header (laid out, invisible)
       measured again when the window or the bar changes size      # the font changes its width

drive, d = part(t, leftAt, leftAt + 1.3 s):
    travel = inOut(part(d, 0.1, 0.94))
    bend  = (middle + 6% of the width, min(middle, goal + 6% of the height))
    place = quadratic curve: middle -> bend -> goal, at "travel"
            + sideways swing of 170 units * sin(PI * part(d, 0, 0.3))   # out to the right
    scale = log-blend(film size, header size, travel) * (1 + 0.42 * sin(PI * travel))
    spin += half a turn over d 0.06..0.46, half a turn back over 0.6..0.97 with overshoot
    depth on over 0..0.12, off over 0.8..0.97 ; bank = 0.3 * sin(PI * part(d, 0.22, 0.9))
    landed, s seconds later: height *= 1 - 0.2 * e^(-9 s) * sin(26 s), over 0.28 s

AT d = 0.24: the page under it can be used ; a passing-car sound ;
             the cars on the forecourt pull up again for whoever can see them now

SHEET, f = part(t, leftAt + 0.39 s, leftAt + 1.33 s):
    four corners glide (inOut) from 60 px outside the screen to the bar's corners:
        top corners over f 0.2..1 ; bottom right over 0..0.86 ; bottom left over 0.14..1
        # the lower edge tilts up from the right as it folds
    keep the bar's lean at both ends
    a blue edge along the bottom, 9 px thinning to 3 px             # becomes the header floor

AT 1.3 + 0.28 s: finished -> the header shows its own logo, plate and floor in the same place
                 remove the film two frames later  # the header is painted under it by then
REDUCED MOTION: no drive, no fold ; the logo stays put and all fades out in 0.3 s
```

---

## 11. The nav light and the gable

```text
springs: leftFoot, rightFoot ; peakX 190/15 ; standUp 260/19 ; floorFill 90/19

MEASURE only when the bar, a link or the page changes size:
    each link's left and right edge in the bar ; each section's top and scroll length

TARGETS:
    IF the preloader still holds it OR narrow screen:
        feet = both ends of the bar ; standUp = 0
        floorFill = 1 while held ; page progress on narrow screens
    ELSE chosen = link pointed at OR link being driven to OR current link
        feet = chosen link's edges (the button: flat, right foot at the foot of its lean)
        floorFill = clamp01((scroll - section top) / section scroll length)
        stretchedBy = (right - left now) / (right - left wanted) - 1
        standUp = 0 for the button, ELSE clamp01(1 - 1.3 * stretchedBy)   # flat on its way

EVERY FRAME while awake, in sub-steps of 4 ms:
    leading foot 300/30 ; trailing foot 150/21.5         # it stretches, then catches up
    just after landing: both feet 46/13.4, the peak moves with them   # a slow first crossing
    peakX target = middle of the feet ; step every spring
    IF everything is still: snap to the targets ; sleep until scroll or a change

DRAW, only if the numbers changed (bar is 56 px, line at 55):
    lagBy = clamp(peakX - middle of feet, -16, 16) * standUp
    walls rise to lerp(55, 18, standUp) ; peak at lerp(55, 7, standUp)
    path  = left foot -> left wall top -> peak -> right wall top -> right foot
            wall tops shifted by lagBy, the peak by 1.3 * lagBy   # the roof is pulled along
    inside fill opacity = clamp01(1.2 * standUp - 0.2) ; pool of light = 0.13 * standUp
    floor bar = from left foot, (right - left) * floorFill wide

CLICK on a link: standUp speed -= 6                      # the roof dips and springs back
```

---

## 12. Hide on scroll down, return on scroll up

```text
previous = scroll ; distance = 0 ; holdUntil = 0

ON SCROLL:
    scrolled = clamp(scroll, 0, end of page)          # a phone bouncing past an end is no turn
    moved = scrolled - previous ; previous = scrolled
    distance = distance + moved IF it goes the same way, ELSE moved  # how far in one go
    IF scrolled < 80:                             show
    ELSE IF logo not parked OR now < holdUntil:   distance = 0
    ELSE IF distance > 24:                        hide, unless keyboard focus is in the bar
    ELSE IF distance < -12:                       show

WHEN a header link is clicked:            holdUntil = now + 2.3 s   # the page is driven there
WHEN the window's WIDTH changes:          holdUntil = now + 0.5 s   # a turned phone scrolls
WHEN anything in the bar gets keyboard focus: show
NEVER hidden while a car fills the page or the menu is open

hide: up by its own height + 20 px, 0.45 s, ease-in
show: 0.65 s, the site's ease-out
```

---

## 13. Slat buttons

```text
WHEN a reason starts or ends (mouse over, keyboard focus, lit from outside):
    shouldTurn = any reason is on
    IF shouldTurn did not change OR reduced motion: stop
    IF slats are turning: reverse every animation from where it is ; stop
    IF NOT shouldTurn: stop
    count = clamp(round(width / 13 px), 5, 26)
    start = the cursor's position counted in slats (0 without a cursor)
    create the slats

WHEN the slats exist:
    stagger = min(26 ms, 260 ms / count)
    longest = max(start, count - 1 - start) * stagger
    FOR slat i:
        slatDelay = |i - start| * stagger
        turn 0 -> 180 degrees, 0.46 s, after slatDelay, then wait (longest - slatDelay)
                                                     # all of them end together
    WHEN all have finished forwards:  one plain face in the back colour   # no seams
    WHEN all have finished backwards: remove the slats                    # plain again

EACH SLAT = two faces, front and back, each holding the WHOLE button
            shifted left by i / count of its width and clipped to the slat
            back face turned 180 degrees ; hidden from behind
```

---

## 14. Materials from part-name endings

```text
ON LOAD of a car file:
    FOR each part:
        role = the text after the double underscore in its name (or its parent's name)
        material = the one shared material for that role on this car      # few shaders
                   (a part with its own pictures gets its own, per model version)
        see-through roles (glass, lenses) draw after the solid parts
    wheels = the four corner groups ; front ones steer
    body group -> into the sprung group

ROLES: paint, glass, clear lens, red lens, orange lens, front lamp, rear lamp, tyre,
       plain (colour from its points, roughness and metal from the first texture coordinates),
       anything else keeps its pictures
EVERY material: shade = baked shadowing from the second texture coordinates
       paint: lerp(0.5, 1, smooth(0, 0.62, shade))        # long panels: keep it gentle
       other: lerp(0.06, 1, shade)

HEADLIGHTS, ONCE per car:
    points of front lamp and lens parts well forward (z > 1.2) and to the side (x > 0.3)
    keep only the top 24 cm of them                       # the headlights, not the fog lamps
    one soft round glow at their middle, 12 cm ahead ; mirror it to the other side
EVERY FRAME, each glow:
    facing = how much the lamp points at the camera (each one turned a little outward)
    opacity = lamp level * max(0, facing)^2.5 * 0.8      # only when it looks at you
LAMP LEVELS: front lamp glows 5 x level (or the clear lens 1.5 x, IF there is no lamp part)
             rear lamp 0.85 x                             # brighter washes out to pink
```

---

## 15. Repainting: colour over a shading picture

```text
PAINT PICTURE: its colour is shading only (white on plain paint, darker in the panel gaps)
               its transparency says what is there: solid = paint, 0.63 = stripe, 0 = badge

PER PIXEL of a paint part:
    pic   = the picture here ; level = its transparency
    paint = smooth(0.68, 0.96, level)                       # 1 only where it is solid
    cover = lerp(paint, smooth(0.1, 0.55, level), plain)    # plain paints cover stripes too
    tint  = colour * lerp(white, pic colour, paint)         # shading only on the paint
    base  = lerp(pic colour, tint, cover)
    # paint: colour x shading ; stripe: the picture, or flat colour IF plain ; badge: the picture
    then the clear-coat lighting on top

WHEN a paint is chosen:
    colour goal = its colour ; plain goal = 1 IF it is plain ELSE 0
    metalness = its metal ; roughness 0.4 ; clear coat 1, coat roughness 0.03
EVERY FRAME until there:
    colour += (goal - colour) * ease(5) ; snap when the difference is under 0.002
    plain  += (plain goal - plain) * ease(5)
the light wall glides to the paint's light colour in 0.8 s
the choice is stored per car and every section reads it
```

---

## 16. Far models: same points, fewer triangles

```text
FOR each lighter model file:
    FOR each part:
        how = wheels and hubs: keep 16%, may move 3% of the part's size
              everything else: keep 34%, may move 0.7%
        IF the part has up to 80 triangles: keep it as it is      # cheap already
        extra per point: normal (weight 0.5), colour (1),
                         texture place (2 IF the part has a picture, ELSE 0.5)
        new triangles = simplify(points, triangles, extra, aim, how far it may move)
        IF nothing is left: an empty entry                         # nothing of it to see
    write: header length, header (where each part's triangles are), packed triangle lists

IN THE BROWSER:
    load the lighter model and this file together
    each part gets a second shape: the SAME points with the new triangle list
    # no second copy of the points, only a short list of numbers
    swap to it while the floor mirror is drawn, and for good where cars are small
```

---

## 17. Side pictures with a see-through background

```text
FOR each car:
    white studio light all round, one sun ; the car side-on, nose to the right
    its floor shadow at 0.62 strength, so it stays in the picture, soft
    camera 34 m away, lens just wide enough for 2.14 m of height    # same scale for all
    pixel ratio 1 while shooting ; put the screen's size and ratio back afterwards
    wait 0.8 s                                  # the floor shadow is a picture of its own
    render 3120 x 1280 on white -> A ; on black -> B ; shrink both to 1560 x 640
    FOR each pixel:
        alpha  = 1 - (A - B) / 255, averaged over red, green and blue
        colour = B / alpha, or 0 where alpha is almost 0           # undo the black behind
    save as WebP, quality 84, alpha quality 90
```

---

## 18. Springs under every body

```text
the body hangs in a sprung group ; wheels and shadow stay on the floor
state: pitch, roll, sink, and a speed for each

push(p, r, s): add p, r, s to the three speeds

EVERY FRAME, in steps of at most 8 ms:                 # a stiff spring needs small steps
    FOR (value, stiffness) IN (pitch, 130), (roll, 110), (sink, 150):
        speed += (-stiffness * value - 7.5 * speed) * step
        value += speed * step
    pitch = clamp(pitch, -0.06, 0.06) ; roll = clamp(roll, -0.07, 0.07)
    sink  = clamp(sink, -0.07, 0.06)                    # metres
    tilt the body by pitch and roll, lift it by sink

WHEELS: turn = distance rolled / height of the wheel's centre (at least 0.2 m)
        front wheels and their hubs also steer ; hubs get the steering only

PUSHES:
    parked after racing in   ->  pitch 0.55, roll -0.75 * side, sink -0.6
    a sweep to another bay   ->  roll 0.28 * direction * random(0.75 .. 1.25)
    rolled out / rolled back ->  pitch 0.4 / -0.3, sink -0.3
```

---

## 19. Forecourt: where the cars wait and how you look round

```text
ONCE per car k:
    i    = its place in the row on its own side: 0 by the door .. 1 outermost
    x    = side * lerp(4.3 + 9.2 i, 1.45 + 5.9 i, upright)    # from the middle
    z    = 12 + i * lerp(3.9, 2.1, upright)                   # in front of the wall
    yaw  = side * lerp(0.13 + 0.15 i, 0.07, upright)          # outer ones turn out more
    # four cars on the right, three on the left: i is shared out per side,
    # so the row is as wide on the left as on the right

CAMERA:
    distance = clamp(16 + 16.8 / (tan 16° * aspect), 42, 84)    # the whole row fits
    eye      = on a circle round the door at that distance, at angle "orbit"
    height   = 1.5 + 2.6 * |orbit| + 0.3 * pointer.y             # rises as you go round
    aim at the wall, lerp(3.7, 4.6, upright) m up ; lens 32°

DRAG:     orbit = clamp(orbit - dx / width * 1.4, -0.7, 0.7) ; spin = 0
RELEASE:  spin  = clamp(-flick in widths per second * 1.4, -2, 2)

EVERY FRAME:
    orbit = clamp(orbit + spin * dt, -0.7, 0.7) ; spin *= e^(-2.6 dt)
    IF the pointer is on the front wall:
        glance goal = 1 ; spot = where the pointer meets the wall
    IF nobody pointed for 3 s:                                  # the wall plays by itself
        spot drifts towards (6 sin(0.55 t), 3.6 + 1.6 sin(0.83 t))
        glance goal = 0.5 + 0.3 sin(1.1 t)        # 0 with reduced motion
    glance += (goal - glance) * ease(6)
    light from the door = 0.4 * glance
```

---

## 20. Front wall: blades that turn and fold away

```text
BLADES: 0.5 m wide, 1.04 m tall, filling the gable ; each has a random seed 0..1
T       = seconds since the door was opened, 0 -> 4.4      # it can run backwards as well
bounce(t) = 0 IF t <= 0, ELSE 1 - e^(-5.2 t) * cos(7.5 t)  # overshoots, then settles

FOR EACH blade at (x, y), IN THE SHADER:
    d      = distance from the click point
    hover  = glance * 1.05 * e^(-(distance to the pointer spot)² / 6)
    swell  = 0.2 * max(0, slow wave(x, y, time) - 0.25), fading out as T reaches 0.4
    turn   = max(hover + swell, 1.5 * bounce(T - 0.085 d - 0.1 seed))   # radians
    n      = how many blades lie between it and the edge of the gable
    slide  = smoother(clamp01((T - 1.2 - 0.1 * (1 - |x| / 11) - 0.035 y - 0.06 seed) / 1.15))
             # outer and low blades leave first
    stack  = side of x * (edge of the gable at this height - 0.35 - 0.065 n)
    x now  = lerp(x, stack, slide)                  # piled 6.5 cm apart, like a curtain
    rotate the blade by "turn" round its upright axis

LIGHT THROUGH THE GAPS: 22 thin shafts across the door, 24 m long
    strength = sin(min(turn there, 90°)) * dust noise * light from the door
    fades out while T goes 1.3 -> 2.4
SIGN:        brightness * (1 - smooth(0.2, 1.6, T))      # the name goes out as it turns
GLOW BEHIND: fades out while T goes 1.15 -> 2.4

Everything is a function of T, so a blade and the light passing it always agree.
```

---

## 21. Opening the showroom: one timeline

```text
WHEN asked to open (click, tap, wheel down, flick up, Arrow Down, the button):
    IF the cars are not all there: remember where ; button says "Opening when they are
        all here" ; open as soon as the last one arrives ; stop
    IF already opening: play the timeline 2.6 times faster ; stop
    IF reduced motion: every car in its bay, every frame lit, camera inside ; stop

TIMELINE, in seconds, one clock for everything:
    0     cars' clock 0 -> 6.9, linear          # drives pulling away and racing in
    0     glance -> 0 in 0.5
    0     orbit -> 0 in 2.4, ease in-out        # back to the front of the building
    0.25  front wall T 0 -> 4.4 in 4.4, linear  # the blades follow T
    0.3   lamps over the waiting cars -> 0 in 1.4
    0.33  light from the door -> 1.15 in 0.7, ease out
    2.5   entry 0 -> 1 in 4.7, ease in-out      # the camera walks in
    4.4   light from the door -> 0.2 in 2
WHEN it ends (about 7.2 s): inside ; floor mirror smaller ; unlock the page

CAMERA WHILE entry < 1:
    position = lerp(forecourt eye, doorway eye, entry)
    height  -= 0.35 * sin(π entry)                         # a dip, like a step
    yaw      = lerp(forecourt yaw, doorway yaw, entry)
    pitch    = lerp(forecourt pitch, doorway pitch, smooth(0.1, 0.95, entry))
    lens     = lerp(32°, doorway lens, entry) + 13° * sin(π entry)
    roll    += 0.018 * sin(2π entry)
```

---

## 22. Cars driving off and racing in

```text
c = the cars' clock from the timeline, in seconds

PULLING AWAY, car k:
    a    = clamp01((c - 0.06 * (k div 2)) / 1.6)
    move = (path from its waiting place to 12 m past the camera) * a^2.3   # gentle, then flat out
    nose lifts while a < 1 ; tyre smoke while a < 0.5
    WHEN a = 1: hide it                                      # it is behind you now

RACING IN, car k (bay 0 nearest the door, bay 6 deepest):
    start = 1.75 + (6 - k) * 0.28                            # longest way first
    long  = 3.2 + 0.14 k
    a     = clamp01((c - start) / long) ; IF a = 0: still pulling away
    e     = 1 - (1 - a)^2.35                                 # fast in, braking all the way
    z     = lerp(36 m behind the forecourt camera, bay z, e)
    x     = side * lerp(3.5 + 0.25 * (k mod 3), 5.1, smooth(0.8, 0.985, e))
    slide = smooth(0.86, 1, e)
    yaw   = lerp(facing down the hall, nose 34° to the aisle, slide)     # handbrake turn
    wheels roll by the distance moved, steer into the slide
    springs: nose dips while e is 0.7 .. 0.97 ; body rolls with sin(π slide)
    smoke while the slide runs
    sound "pass" once it is within 8 m of you ; "skid" as the slide starts
    WHEN a reaches 1: front wheels stay at 0.22 rad ; push the springs
                      lower its lamp in 1.5 s ; sound "settle"

FRAMES, from the fourth one on:
    WHEN the leading car is 4 m short of frame i, once:
        brightness 1.5 -> 0.25 -> 1.15 in 0.05, 0.06, 0.07 s, then 0.72 in 0.9 s, ease out
```

---

## 23. Walking the hall

```text
stops: 0 doorway, 1..7 the cars, 8 the far end ; one screen of scroll per stop
goal = scroll progress through the section * 8

stand(i):                                     # where you stand at stop i
    doorway: middle, 4 m in front of the wall line, eye 1.75, pitch 2.4° up
             lens lerp(46, 62, upright)
    far end: middle, eye 1.9, 3 m past the last bay ; pitch 1.5° ; lens lerp(44, 60, upright)
    car k:   long = car length / 4.6
             x    = -side * lerp(2.5, 7.6, upright) * lerp(1, long, 0.9)    # across the aisle
             z    = bay z + lerp(2.9, 4.2, upright) * lerp(1, long, 0.6)    # towards the door
             eye lerp(1.2, 1.5, upright) ; look at the car ; pitch lerp(-0.4°, -3.5°, upright)
             lens lerp(35, 50, upright), + 4° on a phone on its side
             picture shift = -side * 0.13 * (1 - upright) of the width       # car to its side

EVERY FRAME:
    t     += (goal - t) * ease(9)
    speed += (change of t per second - speed) * ease(10)
    i = floor(t) ; f = smoother(t - i)
    place = stand(i) blended into stand(i + 1) by f, value by value
    place.x *= 1 - 0.35 * sin(π f)                    # cut the corner through the middle
    lens  += min(13°, 6 * |speed|)                    # speed widens the view
    roll   = -0.028 * clamp(speed, -2.4, 2.4)         # and leans it
    yaw   -= 0.07 * pointer.x ; pitch += 0.025 * pointer.y      # pointer followed with ease(5)
    IF near a stop on a phone: shift the picture up 10% of the height, for the card below
    EACH parked car: follow += (side * 0.5 * clamp(t - its stop, -1, 1)
                                + 0.1 * clamp(speed, -2, 2) - follow) * ease(4)
                     its yaw = parked yaw + follow                # it turns with you
```

---

## 24. Getting to a bay

```text
go to stop i (duration d = 1.7 s unless given, direction):
    scroll to that stop with expo(t) = 1 - 2^(-9t), over d
    IF a direction is given AND you are not already there: light wave(direction)

light wave(direction):                              # a wave of light the way you go
    wave starts 12 m behind you, runs ahead at 62 m/s, strength 1
    EVERY FRAME: strength *= e^(-1.1 dt)
                 each frame's light = its own * (1 + 1.5 * strength * e^(-(distance / 5)²))
    every car: push its springs sideways ; play a whoosh

DRAG on the picture, inside the hall:
    under 7 px it is still a click
    stop now = start stop - (finger x - start x) / (half the screen width)   # follows at once
    velocity = px per ms, smoothed ; zero IF the finger held still for 90 ms
RELEASE:
    direction = against the drag
    IF |velocity| > 0.25 OR moved more than 0.22 of a stop:
        go to the next stop that way, at least one from the start, 1.5 s, with light wave
    ELSE back to the start stop, 1.5 s
CLICK: car under the pointer (ray against each car's box)
       the car you stand at -> open it up close ; any other -> go there, 1.9 s, with light wave
ARROW LEFT / RIGHT: go to the nearest stop - 1 / + 1, with light wave
DIAL: go to that car's stop, 1.9 s, with light wave ; needle = t / 8 of the dial's width
STANDING at a car for 450 ms (not on touch): load its full model, draw it once off screen,
    then swap it in IF you are still there
```

---

## 25. Light walls

```text
EVERY FRAME, for each bay k:
    near = |t - (k + 1)|
    want = 0              IF not inside yet
           1              IF this car is open OR t < 0.4 OR near < 0.46
           0              IF near > 0.56
           unchanged      otherwise                  # the gap stops it from flickering
    WHEN want changes: remember the direction you are walking ; play the rattle
    open moves towards want at 0.72 per second (opening) or 0.95 (closing)
    the car's paint sees its wall by smooth(0.1, 0.8, open)
    light thrown into the hall = wall colour * open * (1.6 for stripes, 0.95 otherwise)

FOR EACH blade of that bay, IN THE SHADER:
    o     = its place along the bay: -1 deep end .. 1 door end
    late  = 0.5 - 0.5 * o * direction              # the wave runs the way you were going
    a     = clamp01(2 * open - 0.85 * late)
    turn  = 1.5 * sin(90° a) + 0.12 * sin(180° a)  # a small overshoot half way
    b     = S-curve of clamp01(2.3 * open - 1.3 + 0.08 seed)        # starts after the turn
    end   = bay middle + sign(o) * (6.5 - 0.22 - 0.8 * (1 - |o|))   # stacks at both ends
    place along the wall = lerp(its own place, end, b)

WALL COLOUR, glides in 0.8 s:
    light = the paint's light colour ; pale = its red and green are both above half
    To match:  pale -> grey wall (0.8, 0.82, 0.86), near-black letters
               else -> light * 1.25, white letters (1.3)
    White:     grey wall ; letters = near-black IF pale, ELSE light * 0.9
    Stripes:   dark wall (0.16, 0.17, 0.2), three stripes, white letters (1.25)
```

---

## 26. The light wall picture, shared by wall and paint

```text
wall(along, height, blur):            # along = metres from the bay middle, as you read it
    y      = clamp01(height / 6.5)
    cove   = 0.3 + 0.95 e^(-3.4 y) + 0.3 e^(-6 (1 - y))      # bright at floor and ceiling
    cove  *= 1 - 0.45 * smooth(1.5, 6.5, |along|)            # darker towards the ends
    colour = glow * cove
    IF stripes:
        bands, leaning 0.32 m per metre up, 1.9 m wide, 2.3 m apart, around the middle:
            light blue (0.16, 0.5, 0.95), dark blue (0.02, 0.07, 0.42), red (0.85, 0.02, 0.05)
        colour = colour * 0.35 + bands * (0.75 + 0.5 cove)
    joints every 2.2 m across and 2.17 m up: 30% darker, gone as blur grows
    IF inside the name's box (6.7 x 2.42 m, middle 3.6 m up, 0.7 m away from the door):
        colour = mix(colour, letters, the name's picture, read blurrier as blur grows)
    RETURN colour

THE WALL draws wall(its own point, 0).
THE PAINT asks wall(where its reflected ray meets the wall, softness of that reflection).
One function for both, so the reflection can never disagree with the wall.
```

---

## 27. Reflections worked out, not rendered

```text
FOR a point on the paint, with surface direction n and view ray v:
    r    = v reflected in n
    soft = roughness² * 0.8 + min(0.35, how fast n bends across one pixel) + 0.0015
           # where the surface bends faster than the pixels, spread it instead of sparkling

    FRAMES: FOR the next 5 portal frames along r (every 6.5 m):
        h = where r crosses that frame's plane, after travelling distance s
        d = distance from h to the frame's line of light (roof slope, or a leg)
        light += strip(d, 0.055, 0.012 + soft * s) * that frame's brightness * e^(-0.018 s)
    LAMP:  IF r goes up: h = where r reaches 5.5 m, e = 0.03 + soft * s
           light += strip(h.x - lamp x, 1.7, e) * strip(h.z - bay z, 3, e)
    WALL:  IF r heads for this car's own wall: h = where it meets the wall 11.5 m out
           light += wall(h, 0.05 + soft * s) * (h within 5.6 m of the bay middle) * wall open
    RING:  only while the car is up close: a band 2.35 m up, 5 m out
    FLOOR: IF r goes down: dark close to the car, paler from 0.6 to 7 m away

    PAINT, clear-coated:
        colour += light * (0.055 + 0.945 * fresnel)
        colour += (frames + lamp + ring, a little blurrier) * paint colour * (0.35 + metalness)
        IF metalness > 0.05: colour += (hall light + wall) * paint colour * metalness
    OTHER PARTS: light * (their own base reflectance, rising with fresnel)

    ON THE FORECOURT (z above -5 m, fully by 4 m):
        add the night picture: sharp along r, blurred along n for the colour
```

---

## 28. The floor mirror

```text
EVERY SECOND FRAME (or when the size changed):
    mirror camera = the main camera flipped through the floor (y -> -y)
    flip its lens sideways too                 # a mirror image leans the other way
    hide: the floor itself, the light shafts, the car shadows
          and, inside, every car more than 39 m away
    every car: show its lighter model with the far triangles
    draw into a picture at 0.5 of the screen (touch 0.4)
    put everything back
    picture size: 0.38 while opening (touch 0.32), 0.3 once inside

FLOOR PIXEL:
    uv     = where this floor point lands in the mirror picture (+ a small ripple outside)
    blur   = inside 0.012 + 0.03 * spots ; forecourt 0.004 + 0.012 * spots
    angle  = a random turn per pixel                     # grain instead of bands
    sample 9 times on a golden-angle spiral of that size, 0.45 as wide as tall
    each sample at most 4 bright                         # no single hot pixel smears
    floor  = concrete lit by the hall + average * (0.12 + 0.75 * fresnel)
```

---

## 29. The rolling counter

```text
padded(n) = n with leading zeros to 4 places          # 650 -> 0 6 5 0

FOR car k:
    to   = padded(its horsepower)
    from = padded(horsepower of car k - 1, OR of car k + 1 for the first car)
    FOR each drum j, 0 (left) .. 3 (right):
        a column 0..9, each digit 1.5 letters tall, in a window one digit tall
        AT REST: show from[j]                          # the number next door
        WHEN the card becomes current: slide to to[j]
             over 1.1 s, the site's ease-out, delay 0.12 + 0.08 * (3 - j)   # right drum first
        WHEN it stops being current: slide back to from[j] while the card fades out
    drum 3: amber with dark digits ; the others: dark with light digits
    the whole number is also in the page as text, for screen readers

Because "from" is the neighbour, the drums always turn towards the car you walk to.
```

---

## 30. Walking round one car

```text
OPEN car k:
    IF within 1.2 stops AND motion allowed: go to its stop in 0.9 s ; ELSE jump there
    hold the page
    roll-out 0 -> 1 in 1.7 s ; close-up 0 -> 1 in 1.9 s (both linear, shaped below)
    car: lerp(5.1, 2.3, smoother(roll-out)) m from the middle, 2.1 * smoother(roll-out) forward
    orbit starts at angle -side * 6°, height 0.13 rad, spin -side * 0.55 rad/s
    start = direction from the car to the place you stood

EVERY FRAME while close-up > 0:
    r    = lerp(6.3 * max(1, 1.85 / aspect)^0.85, 10, upright)
           * lerp(1, car length / 4.6, 0.8) * zoom
    goal = point on a sphere of radius r round the car, 0.62 m up, at the orbit angles
           kept 0.6 m inside the side walls and at least 0.3 m above the floor
    from = angle of the hall camera, seen from the car
    ONCE per trip, choose the way round:
        way = shortest turn from start to goal
        IF |way| > 2.4 rad AND it turns towards the wall side: go round the aisle side instead
    e        = smoother(close-up)
    angle    = from + way * e
    distance = lerp(hall distance, goal distance, e) ; height = lerp(hall height, goal height, e)
    camera   = car + (sin angle, cos angle) * distance       # round the car, never through it
    view     = turn from the hall view to "look at the car" by 1 - (1 - e)^(1 + 0.9 |way|)
               # the longer the way, the sooner it turns to the car and keeps it in view
    lens     = lerp(hall lens, lerp(36, 46, upright), e)
    picture shift = e * (0.145 * (1 - upright) of the width left, 0.235 * upright of the height up)

CLOSE: roll-out and close-up back to 0 in 1.3 s ; choose the way back afresh ; release the page
```

---

## 31. Views, drag and zoom

```text
orbit: a = angle round the car, b = height angle (0.01 .. 1.2 rad)

DRAG:    a -= dx / min(width, 1100) * 5 ; b += dy / height * 2.2 ; idle = 0 ; held
RELEASE: spin a = clamp(flick px per s * 5 / min(width, 1100), -5, 5), with the drag
         spin b = clamp(vertical flick in heights per s * 2.2, -2, 2)
         IF the finger held still for 90 ms: no spin
EVERY FRAME, while not held:
    idle += dt ; a += spin a * dt ; b += spin b * dt
    spin a *= e^(-2.4 dt) ; spin b *= e^(-4 dt)               # it spins on and slows
    IF idle > 2.5 s AND motion allowed:
        spin a += (0.12 - spin a) * 0.8 dt                    # a slow turn by itself
    b = clamp(b, 0.01, 1.2)
WHEEL: zoom = clamp(zoom * (1 ± min(0.06, |wheel delta| * 0.0007)), 0.72, 1.25)
KEYS:  Arrow Left / Right = a drag of 60 px, then let go without a flick

VIEWS, (angle from the car's nose, height angle):
    Three quarter (0.62, 0.14) ; Front (0, 0.1) ; Side (90° on the aisle side, 0.07)
    Rear (π - 0.5, 0.14) ; Top (90° on the aisle side, 1.2)
    target a = car's heading + angle, plus whole turns so it goes the short way round
    glide a and b there in 1.2 s, ease in-out ; spins = 0
    idle = -4                                                 # the slow turn waits 6.5 s
```

---

## 32. 0 to 100: one curve for seven cars

```text
FOR EACH car: T = its 0 to 100 time in seconds (2.3 to 4.5)

speedShare(t):                                   # share of 100 km/h
    x = clamp01(t / T)
    RETURN 1.42 * x - 0.42 * x^2                 # strong off the line, fading as it nears 100

DRAWN_100 = 100 km/h in metres a second * 0.53   # shorter than life, or they leave the picture

distanceAt(t):                                   # the same curve, added up
    x = t / T   (not below 0)
    IF x < 1: RETURN DRAWN_100 * T * x^2 * (0.71 - 0.14 * x)
    ELSE:     RETURN DRAWN_100 * (t - 0.43 * T)  # steady at 100 from then on
    # once all are at 100, two cars are DRAWN_100 * 0.43 * (difference in times) apart:
    # the gaps on the road are the gaps in time

BOARD, per car, at time t:
    bar    = speedShare(t), full once t >= T
    number = round(speedShare * 100) "km/h"   ->   T "s" once t >= T
    place  = how many cars have a smaller time   # equal times share a place

3D CLOCK after the slowest car is at 100:
    extra = t - slowest
    clock = slowest + 0.16 * extra + 0.5 * (1 - e^(-extra / 0.6))   # roll on together, no dead stop
```

---

## 33. 0 to 100: the start sequence

```text
WHEN a race begins:
    raceNumber = raceNumber + 1 ; thisRace = raceNumber     # a newer start cancels this one
    IF reduced motion: show the finish, clock at 4.5, stage "done", stop
    stage "reset":  paper covers the view (0.22 s)
    WAIT 320 ms                                   # behind the paper
    put every car back on the grid ; clock "0.0"
    stage "lamps":  paper fades (0.45 s)
    WAIT 380 ms
    FOR n = 1 TO 5:
        light lamp n ; headlights aim for n / 5
        WAIT 300 ms
    WAIT 260 ms
    IF raceNumber != thisRace: stop
    stage "go": remember the start moment ; lamps out, clock in

    EVERY FRAME until done:
        t = seconds since the start moment
        clock = min(t, slowest) with one decimal
        FOR EACH lane: write bar, number, unit only IF they changed since last frame
        IF t >= slowest: stage "done" -> "Race again" appears, the closing sentence comes in

EVERY FRAME: headlight glow += (aim - glow) * ease(9)
FIRST RACE: WHEN 60% of the view is visible AND the cars are loaded (or 3D failed): begin, once
```

---

## 34. 0 to 100: the road comes to the cars

```text
EVERY FRAME, t = the 3D clock:
    lead[i] = distanceAt(t) of car i               # where its nose is
    centre  = (largest lead + smallest lead) / 2
    road offset = centre                           # the cars stay in shot, the road slides
    car i stands at lead[i] - centre
    streak = min(0.3, metres the centre moved this frame * 0.5)   # grain drawn out by speed

ROAD PIXEL at (across, along):
    lane = which of the seven lanes, by across
    pale tarmac with worn patches ; dashes 3 m in every 7 m ; solid lines at both edges
    start grid: one line across, a slot per car, the car's name in front of its slot
    rubber: two dark bands from the grid, fading out over 15 m, never ahead of that car's rear tyres
    IF this lane's car is past 100:
        fill from where it reached 100 up to 1.6 m behind its nose with its colour
        write its time at the start of the fill: ink on light colours, white on dark ones
    fade into paper with distance (from about 17 m)

PER CAR:
    lift = 0 before the start
         = min(1, 9 * t) * (1 - 0.6 * t / T)            while it pulls
         = -0.35 * e^(-5 * s) * cos(9 * s)              after 100, s = seconds since
    body tilts by -0.02 * lift radians                  # nose up, then one soft rock
    shiver up and down 2.5 mm until it is at 100
    wheels turn with the road + 1.8 m * (1 - e^(-t / 0.3))   # a little wheelspin off the line

SHADOWS: the cars never turn, so draw each car once, flattened along the sun, into a picture
         and lay it under the car: sharp at the tyres, softer further out
```

---

## 35. 0 to 100: fitting the strip to the screen

```text
SAFE AREA in screen units -1..1, measured only when the page changes size:
    wide screen:  top = under the words + 30 px ; bottom = 5% up ; left and right = ±0.94
    upright:      bottom = just above the clock
    on its side:  top = 74 px down ; left = right of the words + 34 px ; right = 176 px in

KEY VIEWS (race time: angle off the noses, height angle, lens):
    wide:    -0.4 s: 0.30, 0.10, 38°   1.5 s: 0.22, 0.075, 37°   3.5 s: -0.14, 0.15, 30°
             4.5 s: -0.46, 0.20, 27°
    tall:    0 s: 0.20, 0.50, 30°      4.5 s: -0.24, 0.78, 28°
    tallness = clamp01((1.25 - width / height) / 0.5)

EVERY FRAME:
    view = S-curve blend between the two nearest keys, wide and tall mixed by tallness
         + slow drift + a little turn and lift from the scroll
    from the view: the camera's forward, right and up directions
    nameRoom = 4 m * (1 - clamp01(t / 1.5))^2      # the painted names count only at the start
    FOR every corner of every car's box (front corners on the ground moved forward by nameRoom):
        depth = distance along forward ; x = along right ; y = along up
        needed distance so that x fits between left and right, y between bottom and top
    distance = the largest of those                # the tightest corner decides
    shift sideways so the group is centred
    shift up or down so the spare height goes mostly above the cars
```

---

## 36. Wind tunnel: making the air offline

```text
TRIANGLES: open the site in a real browser, wait for the cars, write each one out as
           triangles in metres, nose forward

SHAPE, per car, on a grid of cells:
    sprinkle points over each triangle, closer than half a cell ; mark the cells they hit
    mirror left onto right                         # the simulation computes one half only
    IF open car: everything with bodywork above, below and on both sides counts as full,
                 except the cabin, which stays open down to the seats
    close the car's floor at its measured height
    close gaps of 5 cm ; every cell the outside air cannot reach is solid
    surface direction = slope of a blurred copy of the solid
    keep the right half ; mark the solid cells, and the surface direction in air cells beside them

SIMULATE on the graphics card, 19 directions per cell (lattice Boltzmann), 2.5 cm cells by default:
    inlet, roof and outer side: air at wind speed
    floor: a rolling road moving at wind speed     # no boundary layer the real car would not have
    middle plane: a mirror ; far end: what arrives leaves
    next to the body: bounce back, but 97% of the air along the surface slides on
    eddies: viscosity grows where the flow is strained, so it stays stable
    wind: ramp up over 900 steps ; settle ; then average every 5th step
          (2.5 cm cells: 9,600 steps to settle, 12,000 more averaged)
    OUT per cell: mean velocity, how much it shakes, pressure coefficient
```

---

## 37. Wind tunnel: packing the air and choosing smoke lines

```text
BAKE, per car:
    resample to 8 cm cells: 32 across (half the tunnel), 40 up, 155 along
    inside the body: copy the nearest air cell     # a thread that grazes the paint still reads air
    distance to the body: signed, smoothed, clipped to ±1.2 m
    six layers: along, up, sideways, turbulence, pressure, distance
    FOR EACH layer: blur a little ; divide by its fixed unit ; round to a signed byte
    store each row across as differences to the cell before   # small numbers pack well
    gzip  ->  about 150 to 190 KB a car

STARTING POINTS, once for all four cars:
    a grid of 44 x 58 points, 5 cm apart, across the inlet, each moved up to 2.2 cm at random
    FOR EACH car:
        move every point 420 steps of 3 cm with the air
        nearest = the closest it ever came to the body
    worth = average over the cars of e^(-nearest / 0.13 m)      # lines that brush a car
    pick 560 at random, weight = worth^1.15 + 0.05             # mostly near, a few far ones
    alternate left and right of the middle
```

---

## 38. Wind tunnel: tracing a thread of smoke

```text
IN A WORKER, per car:
    fetch ; gunzip with the browser's own stream
    add the differences back up ; multiply each layer by its unit
    pressure: blur twice along every axis       # or the lines of equal pressure would wander
              ; store as half floats -> 3D texture
    FOR EACH of the 420 starting points: follow the air from 7.6 m ahead of the car's middle

windAt(point): blend the 8 cells around it ; on the left half, turn the sideways part round

FOLLOWING THE AIR from a point p:
    clock = 0
    REPEAT 130 times (17.2 m in all):
        v = windAt(p) ; speed = max(0.1, |v|)
        write: p, clock, speed, turbulence, closeness = e^(-2.4 * distance to the body)
        half = windAt(p + v * (step / speed) / 2)              # midpoint step
        p     += half * (step / |half|)                        # a fixed LENGTH, not a fixed time
        clock += step / |half|                                 # so points stay evenly spaced
        IF distance(p) < 5 cm: push p out along the slope of the distance
        p.height = at least 1.2 cm

The wand follows the air the same way, from its own points, forward and backward.
```

---

## 39. Wind tunnel: drawing the smoke

```text
ONE DRAW CALL: one ribbon per thread, one instance per ribbon, 130 points each
    every point reads position, arrival time, speed, turbulence, closeness from two data textures

PER POINT (vertex):
    IF two cars are swapping: blend old and new thread by smooth(-0.8, 0.8, z - edge)
    wobble = moving noise * turbulence^2 * 0.3       # wakes tremble, clean air does not
    width  = 7.5 mm in the world, but never under about one pixel or over five times that
    s = speed as a share of the wind
    colour = s < 1: red (1.0, 0.11, 0.07) -> pale blue (0.74, 0.86, 1.0) over 0.3 .. 0.86
             s > 1: pale blue -> blue (0.12, 0.48, 1.0) over 1.04 .. 1.42
    strength = lerp(0.3, 1, closeness), less where it lies between the camera and the car
             * fade in over the first 7% of the thread, out over the last 20%
             * 0 until the growing reach of the smoke has passed this point's arrival time
    beat = (arrival time - wind clock) / period + offset   # period 2.4 to 5.6, per thread
           # arrival time already holds the local speed: pulses run fast where the air is fast

PER PIXEL:
    f = fract(beat) ; pulse = f^3, cut off sharply at the end
    a = (1 - across^2) * strength * (base + pulse)
    add (colour * a)^2.2                             # added as it looks, so it stays crisp

EVERY FRAME:
    wind speed glides to 4.6 + 4.5 * scroll push      # reduced motion: 0.7, no push
    wind clock += wind speed * dt
    reach grows by dt * (6 + reach * 0.9), up to 60   # the smoke pours in faster and faster
```

---

## 40. Wind tunnel: the front that swaps cars

```text
MIDPOINTS = 0.13, 0.34, 0.55, 0.75 (share of the scroll) ; WIDTH = 0.10
progress = glides to the scroll with ease(9), jumps if more than 0.3 away

pairAt(progress):
    new car = the last one whose midpoint - WIDTH / 2 <= progress
    old car = the one before it (none for the first)
    k    = clamp01((progress - midpoint + WIDTH / 2) / WIDTH)
    edge = lerp(3.4 m, -7.6 m, 0.35 * smooth(0, 1, k) + 0.65 * k)   # nose to well past the tail

PER PIXEL of a car's body:
    past = (pixel's z - edge) + three small sines                # a ragged edge, not a ruler
    new car: discard where past < 0 ; old car: discard where past > 0
    uncovered = 1 within 0.7 m of the edge, 0 from 1.9 m  (new car and the first car)
    show pressure by max(button amount, uncovered)                # just uncovered: pressure first
    add blue light * 2.2 * e^(-26 * |past|)                       # the bright edge
    FIRST CAR before its edge: near black with a faint blue rim   # hidden, the smoke finds it

ALSO AT THE EDGE:
    a soft sheet of blue light stands there while k is between 0 and 1
    the wall figure shows the old number behind the edge, the new one ahead, glowing at the line
    the wall is only bright when the camera looks from the side
    shadows and headlights of the old car fade out, of the new one in, over k 0.2 .. 0.55
```

---

## 41. Wind tunnel: pressure colours

```text
the pressure coefficient (cp) round the car lives in a 3D texture

PER PIXEL of the body:
    cp      = read 7 cm out from the surface, along its normal
    neutral = grey blue (0.62, 0.68, 0.76)
    IF cp > 0: hue = lerp(neutral, red  (0.92, 0.035, 0.03), smooth(0.02, 0.72,  cp))  # air pushes
    ELSE:      hue = lerp(neutral, blue (0.02, 0.2,  0.86), smooth(0.03, 0.75, -cp))  # air pulls
    contours = thin lines where cp crosses a step of 1/7, darkening by half
               left out where they would crowd together or where cp hardly changes
    shape light = (0.3 + 0.7 * how much it faces up) * ambient occlusion
    surface = hue * shape light * (1 - 0.5 * contours) + soft blue rim + lamp reflections
    colour  = lerp(paint, surface, amount)

amount glides to the button (0 or 1) with ease(7)
headlights dim while the pressure is shown
```

---

## 42. Wind tunnel: the smoke wand

```text
WHEN the cursor or a finger moves over the pane: touch point = it ; quiet = 0

EVERY FRAME (every second frame on touch, with twice the dt):
    IF quiet < 6 s:
        ray from the eye through the touch point
        walk along it, up to 70 steps, from near the car:
            stop at the floor ; skip points more than 2.4 m to the side
            d = distance to the body here
            rating = d + 0.22 * distance from the car's middle      # prefer the middle of the car
            keep the point with the lowest rating
            IF d < 9 cm: stop                                      # it met the car
            step by max(5 cm, 0.7 * d)
    ELSE:
        aim point = on a slow looping path across the nose         # strolls by itself
    keep the aim point inside the tunnel
    nozzle += (aim point - nozzle) * ease(11)  (ease(2.5) when strolling)

    FOR 30 threads (20 on touch), spread over a disc of 15 cm round the nozzle:
        follow the air downstream and upstream from it, 100 points of 15 cm in all
    send the two small data textures to the graphics card
```

---

## 43. Stunts: the road and the card sizes

```text
ONE UNIT = ONE PIXEL: lens 30°, camera at (screen height / 2) / tan(15°)

ON RESIZE (wide screen ; [upright screen]):
    visible height = screen height - what the address bar hides
    rise and fall  = 4.5% of visible height        [4.5% of width, 14 to 34 px]
    in and out     = 5.5% of width, 30 to 110 px
    wavelength     = 86% of width, 820 to 1900 px
    road depth     = 170 [150] * clamp(visible height / 870, 0.5, 1.15)   # road in front of cards
    card height    = 48.8% of visible height (47.5% under 560 px)
                     [min(45% of visible height, 112% of width, the room under the words)]
    card width     = height * ratio     [ratio at most 1, width at most 84% of the screen]
    spacing        = 2% of width, 14 to 40 px
    loop length    = all widths + all spacing

ROAD POINT (x along, v toward you):
    w      = (x + road offset) * 2π / wavelength
    height = road line + rise and fall * sin(w)
    depth  = in and out * sin(w + 1.9)
    lean the road back 1.08 rad, tilted with the slope of the wave
road offset = slide position * 0.5              # the road passes at half the cards' speed

fold(d) = d folded into -loop/2 .. +loop/2      # no end, in either direction
card offset = fold(card x - slide position)
draw a card only within half a screen + 120 px + 62% of its width of the middle
```

---

## 44. Stunts: throw, roll and stop on a card

```text
slide position = pushed + scroll share * reach ; reach = 60% of width, 420 to 1100 px

WHILE HELD: pushed += how far the hand moved
EVERY FRAME: v += (measured speed - v) * ease(22 while held, 16 after)

RELEASE:
    carry = 0 IF |v| < 40 px/s ELSE clamp(v / 2.3, ±45% of the loop)
    target = carry + offset to the card nearest (position + carry)
    rate = clamp(v / distance to target, 1.7, 8)  IF |v| > 150 AND it is heading that way
           ELSE 6
           # rate * distance = v at the start: a hard throw keeps its own speed into the stop

EVERY FRAME WITH A TARGET:
    pushed += (target - pushed) * ease(rate) ; drop the target under 0.4 px

ARROW BUTTONS: target = next card from where it is already heading, rate 4.2
NOBODY AT THE WHEEL for 2.5 s:
    coast speed glides to 30 px/s with ease(1) ; back to 0 with ease(5)
    while the cursor is on a card or a card has keyboard focus
ARRIVAL, once: offset from -1.55 screen widths to 0 in 2.3 s, strong ease-out
TAP = a press that moved 6 px or less -> open the card under it, the one nearest the middle
REDUCED MOTION: rate 40 (almost a jump), no coasting, no arrival
```

---

## 45. Stunts: the tail swing

```text
PER CARD, once: snap = 9 + random * 4           # each car reacts a little differently

EVERY FRAME, per card:
    desired     = clamp(v * 0.00046, -0.66, 0.66) radians      # faster slide, further out
    swingSpeed += ((desired - swing) * snap^2 - 0.8 * snap * swingSpeed) * dt
    swing      += swingSpeed * dt
    # a spring with little damping: the tail swings out, overshoots, comes back

ORIENTATION:
    tilt with the slope of the road
    turn by -swing about an axis tipped 0.36 rad toward you   # the tail comes round
    face along the road's curve (85% of its angle)
FLEX:   curve the card by |swing| * 17% of its width         # the sheet flexes as it slides
LIGHT:  darker by 30% * |sin(swing)|
GLINT:  a narrow streak of light at 0.67 + 2.6 * swing across the card
DEPTH:  photo shift = (swing - road curve) * 0.075 - cursor * 0.018, as a share of the view
SCALE:  1 + 3.5% near the middle + 2% when hovered
WHEEL ICON: turns with the middle card, -210 degrees per radian
REDUCED MOTION: desired = 0 and no shift
```

---

## 46. Stunts: tyre marks

```text
LOOP = max(4096, 2.2 * screen width) px of road ; 1024 slots spread round it
each slot keeps, for the left and the right tyre: darkness, and where across the road

EVERY FRAME, per card on the road:
    slip = smooth(0.1, 0.42, |swing|) * smooth(120, 700, |v|)
    FOR the left and the right tyre (38% of the card's width from its middle):
        across = where the turned tyre stands, kept on the road
        here   = its place along the road
        IF slip > 0.04 AND the last place is known AND the step is under 500 px:
            FOR every slot from the last place to here:
                darkness = max(darkness, slip) ; position = across
        last place = here

EVERY FRAME: darkness drops by 24 out of 255 each second   # about ten seconds to fade
             clear slots that are out of sight   # or they would come round on the next loop

ROAD PIXEL: darken by the slot's darkness where the pixel is near its stored position,
            with a soft, slightly ribbed edge and the tarmac's grain
```

---

## 47. Stunts: tyre smoke

```text
TWO POOLS of clouds: behind the cards (180, touch 70) and in front of them (110, touch 40)
each cloud: start point and time, drift, size ; a new cloud takes the oldest slot

EVERY FRAME, per tyre (slip as in the tyre marks):
    IF random < slip * dt * 36   (touch: 14):
        pool  = in front with a chance of 25%, else behind
        start = the tyre's point on the road, a little up and toward you
        drift = along: -0.16 * v, ±60 px at random ; up: 40 to 170 px ; toward you: 0 to 60 px
        size  = 80 to 210 px * (0.6 + 0.7 * slip)          # drift and size scale with the road

ON THE GRAPHICS CARD, per cloud:
    age = now - start time ; k = age / 2.2 s
    where = start + drift * (1 - e^(-2.2 * age)) * 0.45, plus up by k * size / 2
    drawn size = (0.35 + 1.5 * sqrt(k)) * size ; slowly turning
    alpha = (1 - k)^2, fading in over the first 6%
    colour = grey, 30% of the way to the room's colour
    no depth test                                # a cloud cut by a card would show a hard edge
CLOUD PICTURE: drawn once, layered noise that thins out toward the edge
```

---

## 48. Stunts: the room takes the photo's colour

```text
EVERY FRAME:
    A, B = the two cards nearest the middle
    mix    = smooth(0.12, 0.88, |A's offset| / (|A's offset| + |B's offset|))
    target = lerp(A's colour, B's colour, mix)
    IF a photo is open: target = its colour
    room colour += (target - room colour) * ease(7)        # reduced motion: at once

ROOM (one flat sheet behind everything):
    bright in the middle (colour * 1.25), dark at the edges (colour * 0.3)
    * slow clouds of noise that drift as the slide moves
    + a tiny dither                                        # no bands in the dark gradient
ROAD: wet patches take the colour, stronger toward the back
SMOKE: 30% of the way to it
```

---

## 49. Stunts: depth and moving smoke in a photo

```text
DATA PICTURE per photo: red = how near, green = smoke

PER PIXEL of a card:
    spot  = the point of the photo this pixel shows
    spot += (near(spot) - 0.4) * shift           # shift from the tail swing and the cursor
                                                 # near parts slide, far parts stay
    smokeMove = (photo's own drift + swirling noise * 0.07) * smoke(spot)
    c1 = fract(time * 0.17) ; c2 = fract(c1 + 0.5)          # two copies, half a cycle apart
    colour = lerp(photo(spot - smokeMove * c1), photo(spot - smokeMove * c2), |2 * c1 - 1|)
             # each copy pushes the smoke on and is faded out before it has gone too far
    darken the foot and the top left corner under the words ; white words on top
    add the glint ; times the card's light

REDUCED MOTION: time stands still, so the smoke does too
```

---

## 50. Stunts: one photo over the whole screen

```text
WHEN a card is opened:
    glide the slide so that card is in the middle (rate 3.4)
    amount: 0 -> 1 in 1.15 s, eased in and out
    fetch the large picture (wide, or tall on upright screens)
        WHEN it arrives: fade it in over 0.5 s ; keep the last three, free the rest

EVERY FRAME, for a card with amount > 0:
    size        = lerp(card size, screen size, amount)
    position    = lerp(its place on the road, the middle of the screen, amount)
    orientation = blend from its road orientation to flat, by amount
    window      = lerp(the card's part of the photo, as much as fits around the car, amount)
                  but never more than the photo holds
    words on the card: gone by amount 0.35
    IF amount = 1 AND nothing is sliding: hide road, room and smoke   # nothing else is visible

NEXT OR PREVIOUS (way = +1 or -1):
    new card slides from way * screen width to 0 in 0.95 s
    old card slides to -0.3 * way, its light to 0.25 ; then the slide jumps to the new card
BACK TO THE ROAD: amount -> 0 in 0.95 s ; 0.5 s when the page was scrolled more than 3.5%
```

---

## 51. The needle

How scroll becomes a needle that overshoots, knocks at the limiter and lights the films it passes.

```text
beats in all = 0.95 (title) + 6 (from film 1 to film 7) + 0.62 (resting on film 7) = 7.57

goal from scroll progress p (0..1):
    b = p * 7.57
    IF b < 0.95: goal = -0.5 + 0.5 * smooth(0.4, 0.95, b)      # from the stop pin to film 1
    ELSE: k = which film's beat b falls in
          goal = k + smooth(0.62, 1, b - 0.95 - k)             # rests 62% of a beat, then climbs
          (on film 7 it stays)

EVERY FRAME, in three equal small steps:                       # a stiff spring wants small steps
    speed  += ((goal - needle) * 130 - speed * 14) * step
    needle += speed * step
    IF needle < -0.5: needle = -0.5 ; speed = -0.3 * speed     # bounces off the stop pin
fan position += (goal - fan position) * ease(11)               # the films follow, without the swing

red    = films playing ? smooth(5.6, 6, needle) : 0
knock  = red * |(time * 5.4 mod 1) - 0.5| * 0.2               # it hits the limiter, over and over
tremble = playing ? (sin(31 t) + sin(47.3 t)) * 0.0035 * needle : 0  # an engine never holds still
drawn  = needle + knock + tremble
angle  = where "drawn" falls on the scale as it is laid out now # ticks spread out over an open film
r/min at v = v < 0 ? (v + 0.5) * 2000 : (v + 1) * 1000
counter = r/min at (needle + knock / 2), rounded to tens

ON ARRIVAL, once: lights 0 -> 1 in 0.5 s ; sweep 0 -> 1 in 1 s from 0.1 s ; back in 1.15 s at 1.2 s
    angle = lerp(angle, end of the scale, sweep) ; the counter climbs to 7,500 with it
    a film lights up once the needle has passed its middle ; the scale appears behind the needle

stirring = clamp01(|speed| * 1.1 + sweep * 3), rises fast (ease 22), falls slowly (ease 5)
FOR EACH film:
    d = distance from the needle to the film's middle, in slice widths
    rise += (stirring * e^(-2.2 * d * d) * (1 - how open it is) - rise) * ease(14)
    # the needle plucks every closed film it passes: it comes up and brightens for a moment
the needle's red light and its thin shadow fall on the films only while it is stirring
```

---

## 52. The fan

How wide each film stands, and how the open one becomes the whole screen.

```text
whole arc   = 180 degrees (upright 154)
open width  = 66 degrees (upright 56)
closed width = (whole arc - open width) / 6

widths for fan position x (0 = film 1 ... 6 = film 7):
    i = floor(x) ; between = smooth(0, 1, x - i)           # how far from film i to film i + 1
    begun = smooth(-0.5, 0, x)                             # before film 1 all slices are equal
    FOR EACH film k:
        open_k  = (k = i ? 1 - between : 0) + (k = i + 1 ? between : 0)
        width_k = lerp(whole arc / 7, closed width + (open width - closed width) * open_k, begun)
        width_k += hovered_k * closed width * 0.5 * (1 - open_k)       # mouse only
    scale every width so they add up to the whole arc       # the dial never changes size
    lay them side by side from the left end
    UPRIGHT: turn the dial so the needle's spot is straight up

LARGE, t from 0 to 1 (1.15 s in, 0.95 s out, ease in-out):
    open film: its two edges move to -180 and +180 degrees,
               inner radius -> 0, outer radius -> screen diagonal + 80 px
    films before it are swept to -180, films after it to +180       # a fan folding away
    its gaps -> 0 ; figures fade with t, scale and needle 2.4 times as fast

THE PICTURE IN A SLICE:
    lean  = slice middle angle * 0.55 * (1 - smooth(0, 1, open)) * (1 - t)   # closed ones lean
    frame = smallest 16:9 box, turned by lean, that covers the slice
    shift the frame towards the film's own focus point, never past the picture's edge
    depth: closed slices lie deeper ; hover brings them up 0.55, the passing needle 0.8
           (in shares of the dial's depth step, 6% of its radius)
```

---

## 53. One sheet for all closed films

How seven moving slices cost only two video decoders.

```text
the sheet = one small video, all seven films at 672 x 378 in a grid two across, four down
each film reads its own tile, one pixel inside its edge     # no line of the neighbour shows

ONCE: put the sheet's still picture on every slice
WHEN the section is within two screens: fetch the sheet video (touch: the half-size one)
WHEN in sight AND playing: play it ; ELSE: pause it

EVERY FRAME, open = film under the fan position:
    IF open has no video of its own yet: create it (touch: 960 x 540)
    pause every other film's own video
    ON TOUCH: unload own videos more than one film away       # a phone holds only a few
    IF the open film's video is ready and paused:
        IF playing: jump to (sheet time + 0.07 s) mod 10 s ; play     # all films last 10 s
        ELSE:       seek to the sheet's time for one sharp still, then stop
    WHEN a new frame of it has really arrived: mark it clear  # never blend to a black frame
    prepare the next film's own video, without playing it
    sharpness += ((clear ? 1 : 0) - sharpness) * ease(clear ? 9 : 30)
    open slice colour = mix(its sheet tile, its own video, sharpness)

=> however many slices are in sight, at most two videos play: the sheet and the open film
ring on the rim and line in the large view = time of the open film if clear, else the sheet's / 10 s
OUT OF SIGHT: pause both ; the engine sound dies away
```

---

## 54. A window on the ground

The car park camera. Words painted on the ground stay flat and sharp while the cars lean.

```text
PLAN, in metres: the rectangle of ground the pane shows, W across and H down
    metres per pixel from the pane's height ; the cars, the words and the HTML buttons all use it

EVERY FRAME:
    centre = middle of the rectangle
    dusk   = smooth(0.5, 1, night)
    eye    = above the centre at H * 1.75 (upright H * 0.95) * lerp(1, 0.8, dusk)   # lower at night
    eye    moves lerp(1.4, 4.6, dusk) m off centre, the way the noses point
    follow += (bay of the car whose turn it is - follow) * ease(1.8)
    eye    moves along the row by follow * lerp(0.1, 0.42, dusk)   # drifts with the turns
    IF NOT a touch device AND NOT reduced motion:
        eye += pointer x * 3.4 m sideways, pointer y * 2 m up the page (eased 2.6)
    frustum = the four corners of the rectangle as seen from the eye     # off centre
    # the rectangle always fills the pane exactly: flat paint never moves on screen,
    # while everything that stands up from it leans with each move of the eye

DIVE, after a click on a car (0.75 s, ease-in):
    shrink the rectangle to 36% around a point 1.4 m back from that car's nose
    lower the eye to 72% and move it over the nose
    then fade to night colour, open the car in the showroom, put the eye back
```

---

## 55. Sun and lamps from the scroll

The whole sunset happens in the first fifth of the section. The rest of the scroll belongs to the cars.

```text
p = scroll progress through the section ; night = smooth(0.06, 0.21, p)

KEYS by night: 0 noon, 0.3 golden, 0.56 red, 0.76 dusk, 1 night
    each key: ground colour, sun strength, sun colour, sky light on the cars, shadow depth
EVERY FRAME:
    blend the two keys around "night"
    sun height = lerp(1.02, 0.12 rad, clamp01(night / 0.72) ^ 0.7)
                 after 0.76: 1.2 rad, weak and blue                    # night light from high up
    sun stands 24 m away behind one corner ; shadow box only as tall as the cars need
    redraw shadows only WHEN the sun or a car has moved                # they cost the most
    golden corner: strength = smooth(0.05, 0.4, night) * (1 - smooth(0.6, 0.85, night))
    street-light band over the roofs: from -11 to 9 m as smooth(0.45, 1, night) goes 0 -> 1

turn = which seventh of [0.2, 0.84] p falls in, or none
active = car under the mouse, else the turn
FOR EACH car:
    lit goal = 1 IF active, OR IF no car is active AND p >= 0.85 + 0.006 * its place
               0.8 while it is still driving in, else 0
    lights += (goal - lights) * ease(goal > lights ? 16 : 7)
    roll out: 0.6 m IF active (ease 5.5) ; the wheels turn with the distance
    ground: two pools per car, a narrow core and a soft skirt, in its own tint, times night
    rear: a red glow at night ; a darker tyre track where it came in

WHEN active changes:
    its big name starts dark ; light reach = 1.2 m from the car
    EVERY FRAME: reach += (14 + 5 * reach) * dt, up to 60 m    # about half a second to the end
    letter = ink by day ; at night white where the headlights fall, faint in the car's tint elsewhere
```

---

## 56. The wall

How the booking stage repaints itself just ahead of the arriving car.

```text
light(car, paint) = the paint's light colour, or the paint itself
front = how far along the wall the new look has come, in metres, left to right

WALL PIXEL at position z along the wall, height y:
    behind = front - z - (y - 1.2) * 0.32         # the front leans, like the slash
    light  = behind < 0 ? old light : new light
    word   = behind < 0 ? old word  : new word
    add a glow of the new light where behind is close to 0     # the front burns while it moves
    slash: a band 0.74 m each side of a line 1.42 m up, rising 9 degrees to the right
    fins every 0.3 m ; everything fades to night more than 5 m from the car

WHEN a car is picked:
    page colour variable = light(car, its paint)               # the CSS slashes follow at once
    cars on the stage leave to the right: 1.15 s, ease-in
    wait 0.42 s (0.1 s if the stage was empty)
    new car: from 11 m left to its place in 1.9 s, ease-out
    front, over the same 1.9 s: the spot on the wall the camera sees behind a point
        2.4 m ahead of the car's middle (about its nose), eased on to the far end
        # the colour arrives just before the car does
    rim light glides to the new colour: ease(3)
WHEN a paint is picked: repaint the car ; front from 11 m left to 11 m right in 1.1 s, eased
WHEN taken out: the front rides on the wall behind a point 2.2 m back from the car's middle
                (about its tail) ; new word = the driver's name
```

---

## 57. Making the pass

The demo form: a photo taken in one hidden frame, a car that leaves with your name, and a PNG that never leaves the browser.

```text
PHOTO FOR THE PASS
WHEN a new photo is due AND the car stands still AND its paint has settled
     AND the wall has finished AND the lamps are fully on:
    second camera: 34 m to the side, 1.35 m up, aimed 0.82 m up, so narrow that the picture
                   is 5.2 m across, the same as the side pictures     # almost flat, like a print
    hide the other cars and the word on the wall ; centre the slash behind the car
    draw once ; copy the middle 25:12 of the canvas onto the pass's picture
    put everything back ; draw the stage as usual             # same frame, nobody sees it
    on the pass: wipe the photo in over the drawing, left to right, 0.9 s

WHEN "Make my pass":
    IF name is empty: show "The pass needs a name on it." ; focus the field ; stop
    stub tears off (0.7 s) ; stamp lands at 0.55 s ; focus "Save the pass"
    IF the pass is below the stage: scroll up to the stage, 0.9 s
    STAGE:
        headlights 0 -> 1.7 -> 0 -> 1.7 -> 1 at 0, 0.16, 0.3, 0.44, 0.7 s   # two flashes
        at 0.85 s: car to 15 m right in 1.65 s, ease-in ; two red tail-light lines grow behind it
        the wall word becomes the name (only its first word IF longer than 12 letters)

"Bring it back": the form returns, the car drives in again, focus to the name field

SAVE:
    canvas 1080 wide ; picture 1080 x 518 (25:12) ; total height 1010 + 518
    top row, car name, photo (or the side picture over the slash if no photo was taken)
    paint, tear line with a notch at each end, driver, day, stamp tilted -8 degrees
    "Unofficial design concept, not connected to <maker>."
    hand the picture to the browser as a download              # nothing is sent anywhere
```

---

## 58. Driving to a point

The footer car steers like a car: it brakes for the spot, backs up when it has to, and slides in fast turns.

```text
PACE from the car's 0 to 100 time t, at least 3.4 s           # any quicker and nobody could steer
    pull = 27.8 / t * 1.35 m/s² ; top = 8.6 + (6.7 - t) * 0.9 m/s ; slowing down: 15 m/s²

WHEN pressed: route = [floor spot under the pointer]
WHILE held: IF the pointer's spot moved more than 0.2 m: route = [new spot]

EVERY FRAME, in steps of at most 1/100 s:                      # a fast car must not skip a letter
    target = first spot of the route ; far = its distance
    off = angle from the nose to the target, the short way round
    IF |off| > 2 rad AND far < 7.5 m: reverse                  # close behind you: back up
    IF reversing AND |off| < 1.3 rad: forward again
    a = reversing ? off measured from the tail : off
    closest = min(closest, far)
    IF far < 0.22 m (2.2 m for a spot on the way) : next spot
    IF far > closest + 0.35 AND closest < 3 AND not held : next spot      # no circling round it
    stop = spot on the way ? top : sqrt(2 * 6.5 * (far - 0.1))            # brake in time
    want = min(reversing ? 5 : top, stop) * max(0.36, cos(a))             # slow in tight turns
    IF reversing: want = -want
    steer = clamp(a * (reversing ? -1.7 : 1.9), -0.74, 0.74)
    KEYS instead: want = up ? 0.85 * top : down ? -4.5 : 0 ; steer = 0.56 left or right
    speed moves towards want by pull, or by 15 when slowing
    turn rate = speed * tan(steer) / 2.65 m        # wheelbase
    slip -= speed * turn rate * 0.42 * step ; slip fades with ease(4.2)    # the tail steps out
    move along the heading by speed and sideways by slip
    the physics body of the car follows as a moving, unpushable body ; step the physics
    WHILE faster than 0.6 m/s: lay a stripe piece every 16 cm, 1.3 m behind the centre

BODY: nose pitch from the change of speed, roll from speed * turn rate, both small and eased
HEADLIGHTS: aim = heading + clamp(angle to the pointer, -0.3, 0.3), eased 5
```

---

## 59. Letters that fall over

How a hit becomes a fall, and how the page knows how many are down.

```text
EACH letter: a body of one or two boxes, 70 kg + 45 kg per metre of width
             held still (no collisions) until it has landed

WHEN the car's body touches a letter, at most once per 0.45 s for that letter:
    IF the car is slower than 0.8 m/s: nothing
    push = letter mass * min(speed, 9)
    shove = 0.2 * push along the car's way + 0.1 * push up,
            applied 0.72 m above its centre, 0.3 m to one side          # so it goes over, not along
    tip it over its long edge, away from the car             # letters are wide and thin
        spin = 1.2 + 0.12 * min(speed, 9) rad/s
        move its middle along with the spin                  # it turns round its foot
    car speed *= 1 - clamp(0.2 / (weight / 1500 kg), 0.1, 0.3)          # 1,400 kg when not known
    shake the view by speed / 10
    IF first hit: start the clock ; show "Stand them up"

EVERY FRAME, FOR EACH letter:
    IF its up direction has y < 0.6: down = true               # past about 53 degrees, and it stays
                                                               # counted even if pushed upright again
    ELSE IF free AND slower than 1 m/s AND more than 1.1 m from home
            AND not tipped in the last 0.7 s:
        tip it, one way and then the other ; after 3 tries count it as down
    its lamp: 1 standing, 0.12 down, 0.5 while lifted
    on landing, flicker: 1, 0.15, 0.8, 0.05, 0.5, 1, one value per tenth of a second

count = letters down                    (not counted while they are being stood up)
IF count = 7 for the first time: time taken = now - first hit
show "<count> of 7 down", or "All seven down in <time taken> s" with one decimal

STAND THEM UP:
    lift each 1.5 m above home and turn it upright, 0.95 s, 45 ms apart
    send the car to its bay ; wait while it is in the way, at most 3.5 s
    drop each one from where it hangs, 70 ms apart, faster as it falls
```
