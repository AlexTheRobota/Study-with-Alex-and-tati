# Древните цивилизации: преговор за контролната

Interactive revision lesson for the whole unit "Древните цивилизации" (5th grade history), built from the teacher's list for Friday's test.

**Idea:** Alex builds a pyramid. Each topic revised lays one stone layer of a 3D step pyramid by the Nile. There are 14 layers, and the gold capstone goes on only after a mock test with at least 11/15 correct.

## What's inside

| # | Stone | Activity |
|---|-------|----------|
| 1 | Основата | Pull the rope; the sledge brings the first stone and the base rises out of the sand |
| 2 | Картата | Tap Egypt, Mesopotamia, the Nile, Euphrates, Tigris and the three seas on a map; the Fertile Crescent appears |
| 3 | Нил | Three Egyptian seasons (flood, sowing, harvest) on a valley cross-section, plus 3 questions |
| 4 | Царствата | Put Unification (Menes), the Old, Middle and New Kingdoms in order, then "who unified Egypt?" |
| 5 | Държавите | Match Sumer, Akkad, Babylon, Assyria and the Neo-Babylonian kingdom to what each is known for |
| 6 | Изобретенията | Sort 12 inventions into Mesopotamia or Egypt, with "where we use it today" |
| 7 | Боговете | Both pantheons, beliefs, and 7 "which god am I?" riddles |
| 8 | Хамурапи | "Ти си съдията": 4 cases judged by Hammurabi's laws |
| 9 | Вавилон | Tap 5 places in Babylon, plus 2 questions on its two golden ages |
| 10 | Общество | Build the social pyramids of Egypt and Mesopotamia from the top down |
| 11 | Писменост | Sort facts into hieroglyphs or cuneiform; why writing matters; your name on a clay tablet |
| 12 | Евреи | Put 8 events from Abraham to the Babylonian captivity in order; monotheism; the Bible |
| 13 | Понятия | Зикурат, цивилизация, религия, империя (+ фараон, папирус); memory game |
| 14 | Въпроси | 13 open questions in the teacher's words, with model answers and a "знаех го / ще го повторя" self-check |
| 15 | Контролна | Timed mock test: 15 random questions from 40, 12 minutes, Bulgarian 2–6 grade, review of mistakes |

- Progress is saved in `localStorage` under the key `drevni-piramida`.
- A button at the bottom starts the build over.

## Tech

- One static `index.html`.
- three.js r128 + OrbitControls for the pyramid.
- GSAP 3.15.1 + ScrollTrigger and Lenis 1.3.27 for motion.
- `prefers-reduced-motion` is respected.
- Works without WebGL: the plan and the tally still count.
