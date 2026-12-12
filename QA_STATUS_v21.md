# Phonics Picnic — REVIEW v21 mobile and literacy QA
Date: 2026-12-12

## Scope
13 HTML games (Books 0–12), hosted files in `books/book-00.html` to `book-12.html`. Source Review v20 was preserved in the separate private repository. Book number is NOT a Kennedy UFLI phase.

## Author tests completed
- 156/156 functional answer, lesson-guard, spelling, and core mode checks passed after the responsive changes.
- 104 book-menu viewport checks (13 books × 8 sizes) passed.
- 102 phone-mode checks in representative books at 667×375, 740×360 and 844×390 passed.
- 102 phone-mode checks in the remaining books at 667×375 and 844×390 passed.
- 170 mode checks at 740×360 and 1024×768; two minor chant-feedback clipping errors found in Books 3–4, repaired, then 24/24 focused tablet reruns passed.
- 36 post-answer/reveal/spelling/tracing screen checks passed at short phone landscape sizes.
- Launch menu has two tabs, 0–6 and 7–12; neither needs vertical scrolling at tested landscape phone/tablet sizes.
- Tested in a Chromium browser with mobile/touch emulation. **This is not real Apple Safari or Android Chrome testing.**

## Release limitations
- iPhone Safari, Android Chrome and iPad Safari on physical devices: UNVERIFIED.
- Illustrations vs exact word meaning: not independently checked for every picture.
- Embedded word audio is not complete: some words depend on device speech synthesis; every utterance must be verified before FINAL.
- Teacher editorial review and explicit approval pending; retain status REVIEW v21.
- GitHub Pages public URL and all 13 parent-facing QR destinations must be verified without login before reissuing the print workbooks.
- Never put a ChatGPT domain or a private GitHub link in a pupil workbook QR code.

## Parent workflow
Teacher assesses Kennedy UFLI entry point → teacher chooses taught words → child opens the matching book game. The workbook number alone cannot establish mastery or lesson placement.
