# Project status

## What this is
A single-page class tracker for 26 MalComm students at IIM Kashipur: who takes which course and section, plus course contacts.

## What is built
Term VI data: 19 courses, 112 enrolments. Tabs for Overview (heatmap), Courses, Compare and Directory (Zoom links, course group emails, Classroom codes, class reps, AA/TA). Light and dark themes.

## Live URLs
https://tripl3-t.github.io/Term-IV---MalComm-Class-Tracker/ (GitHub Pages, from `main`: a push goes live)

## How to run it
Open `index.html`, or run `python -m http.server` in this folder.

## Decisions made
- Everything is in `index.html`; course and student data are the `COURSES` and `STUDENTS` lines.
- The same 26 people carry over each term, matched to the rosters by roll number.
- Missing details are shown as missing, never guessed.
- A course without a roster is left out of the heatmap.
- The Term V version is commit `f16239f`.

## Known problems and what was not tested
- No Google Classroom codes for Term VI yet.
- Pricing Management: which faculty takes which section was not in the files, so both Zoom links show.
- IW Digital Transformation / IT Project Management: only a class rep is known; no roster.
- Not tested: real phones, opening the Zoom links, the phone-call and email links, swipe-to-close.
- The page is public and includes class reps' phone numbers, Zoom passcodes and course group emails.

## Next steps
Add Classroom codes and any missing roster when they are shared.

## Last updated
2026-12-28, Claude Code.
