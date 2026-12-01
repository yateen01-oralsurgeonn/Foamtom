Improve `README.md` for the judges, and add the evidence files it links to. Dr. Yatin chose this
work on 1 Dec 2026 after he compared Foamtom with other Kiroween 2026 repos: the README had no
pictures, the evidence was spread across `docs/review/`, and the measured numbers were hidden.

Change only these files:
- `README.md`
- new folder `docs/screenshots/` (5 image files, copied as they are)
- new file `docs/review/COLDSTART-TEST.md`
- this prompt file (commit it with your change)

Do not change any code, test, spec, steering file or hook. Do not invent any number: use only the
numbers in this prompt and the numbers that the test run prints.

## 1. Copy the images

Copy these 5 files, byte for byte, from `C:\Users\Dr Yatin\Desktop\Foamtom-Video\readme-shots\`
into `docs/screenshots/` with the same names:

    foamtom-demo.gif   (9 s from the real demo run: a monster turns to smoke, the next one arrives)
    01-title.png       (title screen)
    02-monster.png     (camera mode: the Sugar Sprite sits over the upper-left zone)
    03-smoke.png       (the defeated monster turns to smoke)
    04-end-book.png    (end screen: all four monsters, "Well done! Two minutes of brushing!")

The person in the pictures is Dr. Yatin (an adult). There is no child in any picture.

## 2. Copy the cold-start record

Copy `C:\Users\Dr Yatin\Desktop\Foamtom-Video\COLDSTART-TEST.md` to
`docs/review/COLDSTART-TEST.md`. Change only one thing: the script `coldstart-test.mjs` is not in
this repo, so where the file names it, add " (kept outside this repo)" after the name.

## 3. README: top of the page

Directly under the title line `# Foamtom: The Haunted Mirror`, add:

    [![Tests and deploy](https://github.com/yateen01-oralsurgeonn/Foamtom/actions/workflows/pages.yml/badge.svg)](https://github.com/yateen01-oralsurgeonn/Foamtom/actions/workflows/pages.yml)
    [![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

    **[Play now](https://yateen01-oralsurgeonn.github.io/Foamtom/)** ·
    **[Demo video](https://youtu.be/51kjUYiEgPs)** ·
    **[For judges](#for-judges-where-the-evidence-is)**

    <p align="center"><img src="docs/screenshots/foamtom-demo.gif" width="300"
    alt="Foamtom in camera mode: a cavity monster turns to smoke while the player brushes, and the next monster arrives"></p>

Keep the existing intro paragraph and the "Play it" / "Demo video" bullets as they are.

## 4. README: new section "Screenshots"

Insert after the paragraph that starts "The game uses the front camera" and before "## Privacy":

    ## Screenshots

    | Start | A monster over the zone | Brushing turns it to smoke | The end and the Monster Book |
    |---|---|---|---|
    | <img src="docs/screenshots/01-title.png" width="200" alt="Title screen with the Brush! button"> | <img src="docs/screenshots/02-monster.png" width="200" alt="Camera mode with the Sugar Sprite monster over the upper-left zone"> | <img src="docs/screenshots/03-smoke.png" width="200" alt="The defeated monster dissolving into smoke"> | <img src="docs/screenshots/04-end-book.png" width="200" alt="End screen showing all four defeated monsters"> |

    Pictures from a real game on a laptop webcam. The player is Dr. Yatin, an adult; no child
    appears in any picture or video of this project.

## 5. README: new section "For judges: where the evidence is"

Insert directly after the existing "## Testing it (for judges)" section:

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

## 6. README: new section "Measured results and honest limits"

Insert directly after the new "For judges" section. Run `npm run test:run` first and put its
real totals (tests passed, test files) where the table says TESTS and FILES.

    ## Measured results and honest limits

    | What was measured | Result | Record |
    |---|---|---|
    | Automated tests | TESTS tests in FILES files pass. They run on every push, before the site is published. | `.github/workflows/pages.yml` |
    | First visit on the live site (27 Nov 2026) | Camera mode on 10 Mbit/s and faster. At 5 Mbit/s the models take about 18 s, so the game starts in guided-timer mode. On Dr. Yatin's phone, mobile data, empty cache: ready about 4-6 s after the tap. | `docs/review/COLDSTART-TEST.md` |
    | Which side of the mouth is brushed | The palm position gets the side right when the hand is on the same side (11 of 12 and 12 of 12 in two runs) but wrong every time the hand crosses the face (0 of 12). Per-child calibration did not fix it (2 valid calibration runs). So the game does not check sides. | `docs/review/TRACKING-TEST-RESULTS.md`, sections 9 and 10 |
    | Small circles or scrubbing | Not told apart in 3 runs (circles read correctly at most 4 of 12 times). So the game teaches small circles but does not check them. | `docs/review/TRACKING-TEST-RESULTS.md`, section 11 |
    | First family trial (29 Nov 2026) | One child, age 6: brushed the full two minutes, wanted to play again, understood the English voice only partly. | "What's next" below |

## 7. README: "Built with Kiro"

In the list, after the line about `.kiro/hooks/`, add one bullet:

    - `docs/review/kiro-prompts/` holds the prompts sent to the Kiro CLI, one file per task.

## 8. Check, commit, push

Keep the README's existing line wrapping style (about 100 characters) except the table rows and
the image lines. Check that every link and image path in the README points to a file that exists
in the repo. Run the full test suite (some tests may read the README); it must pass. Then commit
with message "docs(readme): screenshots, demo GIF, judges' evidence and measured limits (Kiro CLI,
prompt r08)" and push to `main`.

If anything conflicts with a steering or spec line, STOP, say exactly what and where, and change
nothing.
