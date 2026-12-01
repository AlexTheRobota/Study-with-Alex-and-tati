---
name: Събиране на смесени числа (takeaway pizzeria)
scope: smeseni/ only. Other lessons in this repo each have their own look.
---

# DESIGN.md: takeaway pizzeria counter

World: Alex's takeaway pizzeria. A mixed number is closed boxes (the wholes) plus one pizza with some slices (the fraction). Adding means boxes with boxes, slices with slices, and boxing any slices that make a whole pizza (the carry). Each task is an order ticket; each finished activity delivers a box.

## Colour
| Token | Value | Role |
|---|---|---|
| `--tile` / `--line` | #FBFBF8 / #E3DCD2 | kitchen-tile ground (64×32 grid) |
| `--kraft` / `--kraft-d` / `--kraft-l` | #C89B6A / #A87A4A / #E2C49E | corrugated cardboard bands that carry whole sections, boxes |
| `--ink` / `--mute` | #231A14 / #5E5248 | text, top bar, rule panels |
| `--tom` / `--tom-d` | #D93A1F / #A82812 | the one action colour: buttons, operators, stamps, sauce |
| `--basil` | #2E7D32 | correct / success |
| `--cheese` | #F6D06B | chef's tip panel, year reveal, selection |
| `--paper` | #FFFFFF | order tickets |
| `--no` | #B3261E | wrong answer |

Kraft and tile sections alternate; the red never fills a section.

## Type
Oswald 600/700 for signage and headings, Manrope 500–800 for text, Rubik Mono One for stamps, order numbers and counters. Fractions are stacked, tabular, weight 800; mixed numbers keep the whole number slightly larger.

## Components
- **Order ticket** (`.ticket`): white paper with a zigzag torn bottom edge and a soft drop shadow.
- **Stamp** (`.stamp`): red ring, rotated −8°, task number in Rubik Mono One; `.sm` for words (ТВОЯ, ТЕСТ).
- **Shop sign** (`.sign`): red label tilted −2° above the hero title.
- **Button** (`.btn`, `.btn.w`): red pill with a 4px darker base; lifts 2px on hover, presses 3px.
- **Kitchen line** (`.kline`): label column + work column, dashed rule between lines; later lines stay locked until the earlier one is right.
- **Mixed input** (`.mix`): whole box + numerator over denominator, green/red states.
- **Drawn pizzas and boxes**: inline SVG (`pizzaSVG`, `boxSVG`), never emoji.
- **Progress**: 12 box slots in the top bar, and a stack of boxes in the footer.

## Motion
One grammar: a slice sliding onto the plate (`back.out`, x −18 → 0 with a small turn), used for correct answers and new steps. Stamps land like a rubber stamp on scroll. Hero: boxes drop in with `bounce.out`; baking moves boxes to the middle stack and slices to the middle plate, and five slices get boxed. Lenis smooth scroll; everything static under `prefers-reduced-motion`.

## 3D
three.js r128: wooden counter with plank lines, kraft boxes with a red logo (stacked boxes alternate a small turn so the count reads), slices built from partial cylinders (crust, sauce, cheese, pepperoni), white plates. HTML price-tag labels above each stack, two hotspots, OrbitControls limited to the front.
