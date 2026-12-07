---
name: Умножение на обикновени дроби (robot car test track)
scope: umnozhenie/ only. Other lessons in this repo each have their own look.
---

# DESIGN.md: robot car test track

World: a test track for a self-driving car. The car covers 9/10 km a minute and every white lane dash is 1/10 km, so multiplying a whole number by a fraction is driving that many minutes. A fraction times a fraction is a rectangle marked out in a 1 dm² parking lot. Each task is a km sign; each finished activity is a checkpoint.

## Colour
| Token | Value | Role |
|---|---|---|
| `--conc` / `--conc2` | #EEEDE8 / #E2E0D8 | concrete ground with a fine speckle |
| `--asph` / `--asph2` | #25282D / #33373D | asphalt sections, title sign, strips, progress road |
| `--ink` / `--mute` | #17191C / #555B63 | text, sign borders |
| `--yel` / `--yel-d` | #FFC21A / #D99E00 | the one accent: road edge lines, buttons, lit dashes, rule panels |
| operators | #9A6B00 on white, #FFC21A on asphalt | `+ − · =` in expressions |
| `--ok` / `--no` | #1E7B3A / #C0261B | correct / wrong, with light tints |

Dark (asphalt) and light (concrete) sections alternate; asphalt sections carry two solid yellow edge lines like a road.

## Type
Overpass (400/600/800/900, the highway-sign letterform) for everything. JetBrains Mono only for the odometer and the checkpoint counter. Fractions stacked, tabular, weight 800.

## Components
- **Sign plate** (`.plate`): white card with an inset black border line, like a road sign.
- **Title sign** (`.sign`): asphalt direction sign with a white inset border and a drawn arrow.
- **Km sign** (`.post`): white numbered plate on a grey pole, the task number.
- **Warning diamond**: yellow diamond with a drawn exclamation, for "first multiply".
- **Button** (`.btn`): yellow pill with an ink border; lifts 2px on hover, presses 2px.
- **Road strip** (`Strip`): asphalt strip with dashes, km ticks and the car; used for task 7, the race and the route.
- **Loop** (`lap`): the car drives around a square or rectangle once its perimeter is right.
- **Cancel game** (`.cxn`): tappable numerators and denominators; cancelled values show struck through.
- **Progress**: 14 dashes on a small road in the top bar with the car moving along; the footer repeats it.

## Motion
One grammar: a correct answer pulls in like a car braking at its mark (x −22 → 0 with a skew that settles, `back.out`). Km signs are planted (scaleY from the base) as each section arrives. Hero: the car drives minute by minute, dashes light yellow, flags drop at each minute. Lenis smooth scroll; everything static under `prefers-reduced-motion`.

## 3D
three.js r128: concrete ground, asphalt road with yellow edge lines, 55 tenth dashes, km signs on poles with HTML labels, a white robot car with a yellow stripe and roof sensor, flags per minute. The camera follows the car; OrbitControls limited to the front.
