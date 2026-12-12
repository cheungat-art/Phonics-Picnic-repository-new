# Phonics Picnic — REVIEW v23 | Independent Release Gate (Author QA)

**Status: REVIEW ONLY — NOT APPROVED or FINAL.** The new illustrated cover, large meaningful activity graphics, and graduated SEN scaffolding are present in each of Books 00–12.

## Changes from v22
1. Separate no-scroll illustrated **PLAY** cover for each book; the menu has bold, large activity images rather than emojis alone.
2. Each activity's instructions attempt to play on entry after a user tap; sound/chant drills use embedded official phoneme clips when present. The speaker repeats the instruction or target.
3. Automatic support when a child pauses (gentle cue at 18 seconds, additional support at 48 seconds), plus three levels of help after mistakes or Help taps.
4. Help 1 replays/gives a short clue; Help 2 shows only two choices or highlights the QWERTY next key; Help 3 models the answer and invites another try. **Support is not recorded as independent mastery.**
5. Reading still starts **without the answer picture**; model speech is deferred until Help 3.
6. QWERTY keyboard and no-scroll landscape design retained. No copyrighted game characters copied.

## Author-side checks completed
- JavaScript syntax check: 13/13 books pass.
- Landscape menu, game content and clipping checks: 222 checks across all 13 books at Android small (740×360) and iPhone landscape (844×390); no clipped elements found.
- Further functional/accessibility checks: 31 passed, 0 failed. Includes three-step help, auto-help after inactivity, modelled-responding, keyboard highlighting, Book 7 compounds, Book 3 automatic sound clips, and reading-before-picture.
- Additional representative 568×320, 667×375 and 1024×768 screens reviewed for Books 0, 7, 8, 12 without detected menu or game overflows.
- Two author critique/fix cycles: (1) artwork was too small; enlarged illustrations, shortened menu heading; (2) modelled examples and iOS/Android sound sequence refined, repeated responsive & interaction QA.

## Open QA issues
- Some original workbook vocabulary images are small / appear as page screenshots; meaningful illustration-by-illustration editing and human review are still required. Do **not** claim all vocabulary art is publication ready.
- **Real iPhone Safari, Android Chrome and iPad Safari audio, touch, offline and voice quality remain UNVERIFIED.** Simulated browser checks are not a substitute.
- Many instructions rely on the device speech voice; the first audio may be blocked until the pupil taps PLAY due to iOS/Android browser policies. A big speaker button remains available.
- Independent expert proofreading of the Kennedy UFLI lesson gates, word lists, instructions, and all illustration correspondences is pending.
- GitHub Pages parent URLs and workbook QR codes are **not verified or updated** in this edition. Publishing a GitHub file is not equivalent to enabling the website.
- Human teacher approval remains required before any FINAL/APPROVED label.

Review files are versioned to preserve v20–v22.
