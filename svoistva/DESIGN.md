---
name: Свойства на събирането (building-set booklet)
scope: svoistva/ only. Other lessons in this repo each have their own look.
---

# DESIGN.md: building-set instruction booklet

World: a toy building-set instruction booklet. Fractions are plastic bricks whose length is their value. Each task is a numbered step on a white page that sits on a studded baseplate.

## Colour (full palette, four brick roles)
| Token | Value | Role |
|---|---|---|
| `--page` | #FFFFFF | booklet page, daylight ground |
| `--sky` / `--sky2` | #EAF3FB / #D6E8F7 | parts boxes, worked steps, segmented controls |
| `--ink` | #1B1C20 | text, step numerals, rules panel |
| `--mute` | #4F5866 | secondary text (≥4.5:1 on white) |
| `--line` | #C9D6E3 | card borders, empty tower slots |
| `--red` / `--red-d` | #D9261C / #A81A12 | brick, baseplate, title accent |
| `--blue` / `--blue-d` | #0B6BC4 / #074F93 | brick, baseplate, operators, links |
| `--yel` / `--yel-d` | #FFC500 / #C99A00 | primary buttons, baseplate, "say" panel |
| `--grn` / `--grn-d` | #16A34A / #0E7A36 | brick, baseplate, success |
| `--ok` / `--no` | #0E7A36 / #C21A10 | correct / wrong feedback |

Baseplates carry whole sections (green, blue, red, yellow), never small accents.

## Type
M PLUS Rounded 1c (500/700/800/900), Cyrillic. Display 900 with -0.015em tracking; step numerals 900 at up to 7.5rem; body 500 at 1–1.13rem / 1.6. Fractions are stacked, tabular, weight 900.

## Components
- **Brick** (`.brick` + `.b/.y/.g/.w`): lit top gradient, darker 7px bottom face, studs along the top, soft offset shadow. Used for parts, game pieces, tower progress, summary icons.
- **Button** (`.btn`, `.btn.w`): a yellow or white brick with two studs; lifts 2px on hover, presses 3px on click.
- **Step header** (`.shead`): big numeral beside the heading (the sequence is real), description under the heading.
- **Parts box** (`.parts`): light-blue panel listing the bricks a step uses ("1×").
- **Measuring plate** (`.mplate`, `.bplate`): grey plate with stud dots; bricks fill it to scale.
- **Rule panel** (`.rule`): ink panel with the property in yellow.
- **Inputs** (`.ni`): rounded, 2.5px ink border, blue focus ring, green/red states.

## Motion
One grammar: a brick snapping into place (`bounce.out`, y −14 → 0, slight squash). Used for every correct answer, new brick and step numeral. Hero bricks drop in once on load. Lenis smooth scroll; everything static under `prefers-reduced-motion`.

## 3D
three.js r128: green studded baseplate (instanced studs), grey 1×7 measuring plate, red 1×2 and blue 1×4 bricks (roughness .32), HTML labels on the brick faces, two hotspots.
