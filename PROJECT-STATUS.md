# Project status

## What this is
A single-page class tracker for 26 MalComm students at IIM Kashipur: who takes which course and section, course contacts, and each person's own class schedule.

## What is built
- **Live since 28 December 2026:** the redesigned app, 19 courses, 112 enrolments. Pick a person and Home (courses, classmates, next class, changes), Schedule and Contacts all follow. The matrix, Courses tab and Compare tab are gone: tapping a person shows what they share with you. True black dark mode that follows the device unless switched.
- **Running:** `schedule-sync/Code.gs`, in the "Malcomm Term VI Tracker" Apps Script project in the user's college account. It reads the MBA Office's sheet between 6 and 7 am and saves an encrypted `schedule.json` to `Tripl3-t/malcomm-schedule-data`. It has run by itself every morning since 29 December 2026, at 6:12 am. Run by hand on 1 January 2027 after the office changed the sheet at 10:05 am: all 497 classes matched the sheet exactly.
- **Running for the user's account:** `calendar-sync/`, the "Malcomm Calendar Sync" Apps Script project, open to college accounts only. It adds a separate "Classes" calendar to each person's own account and updates it every morning after 7. On 28 December 2026 all 80 of the user's classes matched the sheet by date, time and room. The app's button is connected (`CALENDAR_URL` in `index.html`).

## Live URLs
https://tripl3-t.github.io/Term-IV---MalComm-Class-Tracker/ (GitHub Pages, from `main`: a push goes live)

## How to run it
Open `index.html`, or run `python -m http.server` in this folder. Tests: `node --test` in `schedule-sync/tests` and `calendar-sync/tests` (the real-sheet tests need `SCHEDULE_DATA`, a folder outside this project holding `term5.xlsx` and `term6.xlsx`).

## Decisions made
- Everything in the app is in `index.html`; course and student data are the `COURSES` and `STUDENTS` lines. The course list is repeated in `Code.gs`: change both each term, then run `node calendar-sync/make-shared.mjs` and paste `Shared.gs` into the calendar project.
- Cancelled is red, new slot is blue, always with words too. Each is reported on its own, even days apart. Deleted cells show as "Removed from the sheet". `SCHEDULE-PLAN.md` lists every odd edit and its result.
- Schedule shows the real date and time of the last successful update ("Last updated Fri 1 Jan, 11:20 am"), never "today", so a stuck update is easy to spot (user's request, 1 January 2027).
- If a large part of the sheet vanishes, the last good copy stays for up to three days. If the loss is real, run `acceptBigChange` in Apps Script.
- The schedule opens with one shared passcode, which `setup` creates (16 random characters), because the saved file is public. The app's link alone is not a lock. The sheet link, GitHub key and passcode live only in Apps Script's Script properties.
- Anything tappable has a button shape with words, or a row arrow; everything else is plain text. Courses are teal underlined links, people are gold. The chosen person is violet, same shape as the others (tapping it lists their own courses), and comes first in their own section, which is bold; every section shows its headcount. No icon-only buttons except back, close, week arrows and the light/dark switch. Contacts is grouped like the old Directory: Zoom, emails, Classroom codes, CRs, TAs and AAs.
- Only Schedule needs the passcode; Contacts and Home stay open (user's decision, 28 December 2026).
- If the passcode changes, change it in both Apps Script projects and run `setup` in the first.
- Security: only `doGet`, `state`, `turnOn`, `turnOff` and `morning` may lack a trailing `_` in the calendar project; anything else could be called by a visitor (a test checks this). `index.html` has a content policy that allows only the font and schedule addresses, so a new outside service must be added there. Search engines are asked not to list the page.
- Calendar sync recognises people by the roll number in their college address and refuses everyone else. A calendar file download is the backup.
- The same 26 people carry over each term, matched by roll number. Missing details are shown as missing.

## Known problems and what was not tested
- The sheet is checked once a day, so a change made after about 6 am shows the next morning unless `dailyCheck` is run by hand in Apps Script.
- The calendar sync's own automatic morning run has not been confirmed.
- Not tested: real phones, Safari, screen readers, joining the Zoom meetings, call and email links.
- Calendar sync is proven for one real account only. Its morning update ran by hand without errors; changes and removal are tested only against a stand-in for Google.
- Classmates see Google's "unverified app" warning once when they connect.
- After editing the calendar code, use Deploy, Manage deployments, Edit, New version, so its address stays the same.
- The sheet has gaps: DMR session 16 is missing, FSAFA Sec-A stops at session 10, IW Digital Transformation is absent.
- Google Classroom codes: 24 added on 31 December 2026 from the MBA Office's file. None yet for Decision making using R, FSAFA and IW Digital Transformation; Contacts says so. Add them as `gcCodes` in the `COURSES` line.
- Pricing Management's section-to-faculty split is unknown; no roster for IW Digital Transformation.
- The page is public and includes class reps' phone numbers, Zoom passcodes and course group emails.

## Next steps
1. Nothing to build. The sheet stays on one check a day (user's choice, 1 January 2027); every three hours was offered.
2. When the GitHub key expires, create a new one and update `GITHUB_TOKEN`.

## Last updated
2027-01-01, Claude Code.
