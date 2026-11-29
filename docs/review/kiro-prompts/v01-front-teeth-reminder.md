Add a spoken front-teeth reminder to two zone turns. Steering and spec first, then code and tests.

Why (Dr. Yatin, 29 Nov 2026): a parent in the family trial asked "front teeth la pn asayla pahije
ka?" (should the front teeth be in it too?). The dental rule already says front teeth are brushed as
part of the zones on either side, but nothing in the game says so to the child. A separate fifth
turn is too big a change this close to submission, so the game says it out loud instead.

The zone order is upper right, upper left, lower left, lower right. The brush crosses the front
teeth when it moves from upper right to upper left, and again from lower left to lower right. So
the reminder goes on those two turns only:

    zone-upper-left:  A ghoul is hiding upper left! Front teeth too!
    zone-lower-right: A ghoul is hiding lower right! Front teeth too!

Use these texts exactly, for both `text` (spoken) and `caption` (shown). Do not change
`zone-upper-right` or `zone-lower-left`.

Read first: `.kiro/steering/dental-rules.md`, `.kiro/steering/product.md`,
`.kiro/steering/kid-safety-privacy.md`, `.kiro/specs/core-brushing-loop/` (all three files, the
voice-line requirements), `src/audio/lines.ts`, `src/logic/view.ts`,
`tests/existing-lines-pinned.test.ts`, `tests/lines.test.ts`, and any test that checks caption
length or how long a line takes to say.

1. STEERING. In `.kiro/steering/dental-rules.md`, section "Session", directly under the line
   "Front teeth are brushed as part of the zones on either side.", add:
   "The game says 'Front teeth too!' at the start of the upper-left and lower-right
   turns, where the brush crosses the front teeth (added 29 Nov 2026, Dr. Yatin, from family-trial
   feedback). This is a reminder only: the camera does not check the front teeth."

2. SPEC. In `.kiro/specs/core-brushing-loop/`, add a new requirement (and a design note, and new
   unticked tasks) for the two new texts above. Do not change completed task lines.

3. CODE. Change only the `text` and `caption` of `zone-upper-left` and `zone-lower-right` in
   `src/audio/lines.ts`. Same line ids. No new line ids, no new timers, no new art.

4. TESTS. Update the two pinned texts in `tests/existing-lines-pinned.test.ts` and add a comment
   there: "changed 29 Nov 2026 by Dr. Yatin: front-teeth reminder (prompt v01)". Add a test that
   exactly these two zone lines contain "Front teeth too!" and the other two do not.
   If a caption-length or speech-length test fails because the lines are longer, STOP and report
   the limit and the new length. Do not raise any limit yourself.
   Then run the full test suite and the build; both must pass.

Rules: kid safety and privacy override everything. The reminder never says or suggests the camera
saw the front teeth, that front teeth were missed, or anything medical. Do not change the 4 x 30 s
zones, the zone order, monsters, smoke, the timer, tracking, storage, the Monster Book, the
Grown-ups screen, the title screen, the privacy line, anything under `docs/`, or `README.md`. No new
npm packages, no network calls. If any item conflicts with a steering or spec line, STOP, say
exactly what and where, and change nothing for that item.
