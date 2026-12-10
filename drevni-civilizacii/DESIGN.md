# Design: Древните цивилизации

**World:** a building site by the Nile. Sandstone blocks, lapis lazuli and gold leaf. The lesson *is* the pyramid: the 3D pyramid, the "plan" grid of 15 stones, the tally chip and the footer drawing all show the same build.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--sand` | #EFE3C6 | light sections |
| `--paper` | #F8F0DC | papyrus panels, cards |
| `--ink` | #2A2016 | text, borders |
| `--ink2` | #5B4A35 | secondary text on sand (6.5:1) |
| `--night` | #12245A | dark sections (lapis) |
| `--ontext` / `--onsoft` | #F4EAD3 / #C3CCE8 | text on lapis |
| `--gold` | #D9A82B | the one accent: capstone, done stones, focus ring, selection |
| `--goldt` | #7A5A0E | gold-toned text on sand |
| stone | #D6B676 | laid stones in every view |

## Type

- **Yeseva One** (display): carved and high-contrast, with Cyrillic.
- **Commissioner** (body).
- No monospace.

## Components

- `.bk`: a numbered stone block in front of each section heading. It turns gold when that stone is laid.
- `.panel`: a papyrus sheet with a 2px ink border, used for the "Запомни" lists.
- `.pst`: plan stones arranged as a 5-4-3-2-1 pyramid.
- `.tier`: the social-pyramid steps, as centred rectangles that widen downwards (a step pyramid, the same shape as the hero).
- Choice buttons cross out wrong answers and keep them visible. The right answer gets a drawn check.

## Motion

- **One grammar, "the stone settles":** a right answer drops 10px and lands with a short squash (`settle()`).
- **Section stones** drop onto their headings on scroll.
- **3D layers** fall into place with a dust ring. Layers earned off-screen wait in a queue and drop when the pyramid comes back into view. The capstone flashes once.
- **Hero entrance:** the title lines rise in sequence.
- `prefers-reduced-motion` turns all of this off; everything still works.
