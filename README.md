# Foamtom: The Haunted Mirror

[![Tests and deploy](https://github.com/yateen01-oralsurgeonn/Foamtom/actions/workflows/pages.yml/badge.svg)](https://github.com/yateen01-oralsurgeonn/Foamtom/actions/workflows/pages.yml)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

**[Play now](https://yateen01-oralsurgeonn.github.io/Foamtom/)** ·
**[Demo video](https://youtu.be/51kjUYiEgPs)** ·
**[For judges](#for-judges-where-the-evidence-is)**

<p align="center"><img src="docs/screenshots/foamtom-demo.gif" width="300"
alt="Foamtom in camera mode: a cavity monster turns to smoke while the player brushes, and the next monster arrives"></p>

A free browser game for children aged 5 to 9. Cute-spooky cavity monsters hide over four
parts of the mouth. The child brushes for two minutes, one part at a time, and each
monster dissolves into smoke as the child keeps brushing during its turn. The game speaks
every instruction aloud and shows it as a caption.

- **Play it:** https://yateen01-oralsurgeonn.github.io/Foamtom/ (free, in a phone or
  computer browser; no install, no sign-up).
- **Demo video:** https://youtu.be/51kjUYiEgPs

Brush for two minutes. Don't forget the back teeth. Brush morning and night.

The game uses the front camera, when the player allows it, to see whether a hand is brushing at the mouth. When the camera is not allowed or not available, the game works in guided-timer mode: a
two-minute timer walks through four parts of the mouth, 30 seconds each.

## Screenshots

| Start | A monster over the zone | Brushing turns it to smoke | The end and the Monster Book |
|---|---|---|---|
| <img src="docs/screenshots/01-title.png" width="200" alt="Title screen with the Brush! button"> | <img src="docs/screenshots/02-monster.png" width="200" alt="Camera mode with the Sugar Sprite monster over the upper-left zone"> | <img src="docs/screenshots/03-smoke.png" width="200" alt="The defeated monster dissolving into smoke"> | <img src="docs/screenshots/04-end-book.png" width="200" alt="End screen showing all four defeated monsters"> |

Pictures from a real game on a laptop webcam. The player is Dr. Yatin, an adult; no child
appears in any picture or video of this project.

## Privacy

The camera picture stays on this phone. It is never saved or sent. Only brushing times are kept, on this device.

The game has no accounts, no ads, no analytics and no cookies, and it loads nothing from
other websites.

## Testing it (for judges)

- No login is needed.
- Allow the camera to play with camera checking. Refuse it to play in guided-timer mode.
- It works in a phone browser and on a computer with a webcam.
- A full game is two minutes.
- The Monster Book and the Grown-ups screen fill up after a few games.

## For judges: where the evidence is

- **Try it:** the play link above. No login. Refuse the camera to see guided-timer mode.
- **What it does for children:** two minutes, every part of the mouth, morning and night,
  taught by a game a 5-year-old can play alone. The dentist's rules are in
  `.kiro/steering/dental-rules.md`.
- **How Kiro was used:** `.kiro/steering/` (5 files), `.kiro/specs/` (5 specs),
  `.kiro/hooks/` (3 hooks), the prompts sent to the Kiro CLI, one file per task, in
  `docs/review/kiro-prompts/`, and the full story in `docs/hackathon/07-how-we-used-kiro.md`.
- **Quality:** the automated tests (see the table below) run on every push before the site is
  published (`.github/workflows/pages.yml`).
- **Design:** the screenshots above, and the demo video.
- **Honest limits:** what the camera can and cannot do was measured, not guessed. See the
  table below and `docs/review/TRACKING-TEST-RESULTS.md`.
- **Privacy:** the "Privacy" section above, and `.kiro/steering/kid-safety-privacy.md`.

## Measured results and honest limits

| What was measured | Result | Record |
|---|---|---|
| Automated tests | 757 tests in 89 files pass. They run on every push, before the site is published. | `.github/workflows/pages.yml` |
| First visit on the live site (27 Nov 2026) | Camera mode on 10 Mbit/s and faster. At 5 Mbit/s the models take about 18 s, so the game starts in guided-timer mode. On Dr. Yatin's phone, mobile data, empty cache: ready about 4-6 s after the tap. | `docs/review/COLDSTART-TEST.md` |
| Which side of the mouth is brushed | The palm position gets the side right when the hand is on the same side (11 of 12 and 12 of 12 in two runs) but wrong every time the hand crosses the face (0 of 12). Per-child calibration did not fix it (2 valid calibration runs). So the game does not check sides. | `docs/review/TRACKING-TEST-RESULTS.md`, sections 9 and 10 |
| Small circles or scrubbing | Not told apart in 3 runs (circles read correctly at most 4 of 12 times). So the game teaches small circles but does not check them. | `docs/review/TRACKING-TEST-RESULTS.md`, section 11 |
| First family trial (29 Nov 2026) | One child, age 6: brushed the full two minutes, wanted to play again, understood the English voice only partly. | "What's next" below |

## Run it

You need Node.js 22 or newer.

```
npm install
npm run dev        # play locally
npm run test:run   # run the tests
npm run build      # build the static site into dist/
```

With `npm run dev` there is also a tracking debug page at `/debug/tracking-debug.html`. It is
for development only. It is not linked from the game and is not part of the built site.

The `dist/` folder is a static site and works from any sub-path, including GitHub Pages.
Pushing to `main` runs the tests, builds the site and publishes it with the workflow in
`.github/workflows/pages.yml`. In the repository settings, set Pages > Source to
"GitHub Actions".

## Built with Kiro

Foamtom was made for the Kiroween 2026 hackathon (Costume Contest). Kiro wrote every spec and
every line of code.

- `.kiro/steering/` holds the dentist's rules and the kid-safety rules.
- `.kiro/specs/` holds five specs: core-brushing-loop, hand-tracking, mirror-and-screens,
  parent-screen and video-title-card.
- `.kiro/hooks/` holds three hooks. They only report; they never change code.
- `docs/review/kiro-prompts/` holds the prompts sent to the Kiro CLI, one file per task.
- `docs/hackathon/07-how-we-used-kiro.md` tells the full story.

An AI assistant (Claude) helped put the rules into steering files, reviewed the specs and ran the Kiro CLI; every spec and every line of code was written by Kiro.

## What's next

Dr. Yatin's own camera tests showed two things the camera can't do yet: tell which side of the
mouth is being brushed, and tell small circles from scrubbing. Both need a point that follows the
brush rather than the palm, such as fingertip tracking or a brightly coloured brush handle. The
test page (`debug/tracking-debug.html`, development only) and the measured results
(`docs/review/TRACKING-TEST-RESULTS.md`, sections 10 and 11) are in this repo for that work.

The first family trial added two more. A 6-year-old brushed for the full two minutes and
wanted to play again, but understood the English voice only partly until her parent explained
it, so the next voice will be slower and simpler, with Marathi and Hindi versions. Her parent
asked about the front teeth: the game now says "Front teeth too!" on the upper-left and
lower-right turns, and Dr. Yatin is testing whether the front teeth need a turn of their own.

Then: spoken "small circles" reminders with pictures, short trials with families of young
patients (with the parents' consent), and a printable brushing chart that pairs with the Monster
Book.

## Third-party and pre-existing work

The only pre-existing work used is:

- The MediaPipe Tasks Vision library (`@mediapipe/tasks-vision`, Apache-2.0).
- Three MediaPipe model files in `public/models/`: `hand_landmarker.task`,
  `blaze_face_short_range.tflite` and `face_landmarker.task` (Apache-2.0, see
  `public/models/NOTICE.txt`).
- The standard dev tools in `package.json`: Vite, TypeScript, Vitest and fast-check.

Spoken lines use the voices already on the player's device. Everything else was built during
the hackathon, from 14 Nov 2026.

## Licence

MIT. See `LICENSE`.
