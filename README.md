# Appleby College Accounting Study Hub

A study site for Grade 11 Accounting (BAF3M) and Grade 12 Accounting (BAT4M).
Everything lives in one file, `index.html`, so there are no folders to upload.

## Put it online with GitHub Pages

1. Open the ACAccounting repository on GitHub.
2. Choose **Add file > Upload files** and upload `index.html` (it replaces the old one).
3. Optional: upload the Appleby crest as `crest.png` beside `index.html`. It appears in the top right corner. Until then that spot stays empty.
4. Choose **Commit changes**.
5. In **Settings > Pages**, set the source to **Deploy from a branch**, branch **main**, folder **/ (root)**.
6. The site updates at your Pages address a minute or two later.

## What students see

- **Home:** a landing page with both courses and four steps for studying for a test.
- **Grade 11 tab:** Units 1 to 5 and Unit 7.
- **Grade 12 tab:** Units 1 to 5.
- **Each unit:** key ideas, worked examples (tap to show the solution), practice questions with answers, a self-check quiz that remembers the best score, interactive activities, an "I can" test checklist, and a Print study sheet button.

## Changing content

The source files are in the `src` folder of the zip:

- `content-g11.js` and `content-g12.js` hold each unit's notes, examples, practice and quiz.
- `activities/` holds the interactive activities.
- `python3 tools/build.py` rebuilds `dist/index.html` from them.
