Continue prompt v01 (`docs/review/kiro-prompts/v01-front-teeth-reminder.md`). You did item 1 and
stopped correctly on the conflict with `.kiro/specs/mirror-and-screens/requirements.md` 14.2.

Dr. Yatin approves the amendment (29 Nov 2026). He chose the exact wording
"Front teeth too!" and asked for the change to be built and pushed. Do this:

A. AMEND mirror-and-screens (spec only):
   - requirements.md 14.2: the existing lines still SHALL NOT change, EXCEPT that on 29 Nov 2026
     Dr. Yatin changed `zone-upper-left` to "A ghoul is hiding upper left! Front teeth too!" and
     `zone-lower-right` to "A ghoul is hiding lower right! Front teeth too!" (front-teeth reminder,
     prompt v01). The pinned test pins these new texts.
   - Update the "Approved lines (21 Nov 2026)" section with the two new texts, marked
     "changed 29 Nov 2026, Dr. Yatin".
   - design.md lines 48 and 230: make them true again with the two changed lines. The count of
     approved lines stays the same (texts changed, no lines added).
   - Do not change completed task lines.

B. Then do items 2, 3 and 4 of prompt v01 exactly as written (core-brushing-loop requirement,
   design note and unticked tasks; the `lines.ts` edit; the pinned-test update plus the new test;
   full test suite and build must pass). Tick the new tasks as you finish them.

All rules of prompt v01 still apply. If anything else conflicts, STOP and report it.
