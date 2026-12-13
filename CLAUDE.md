# Tabula: notes for Claude Code

Tabula is a one-page Latin practice website for Mr. Mulligan's students at STMA (and any Latin student). The owner doesn't code: they describe changes in plain words and Claude makes them.

## Rules
- Keep it one page: `index.html` holds the layout, styles and code. The full dictionary stays in `dictionary.js`.
- Content lives in the named lists in `index.html`: `WORDS`, `NOUNS`, `VERBS`, `SENTS`, `SEC`, `LESSONS`, `CONCEPTS`, `EBANK`, `RULES`, `SHEETS`.
- Use only the spec's colors and fonts (see README and the spec).
- Main focus: translating and understanding grammar in English and Latin. Endings and "Noun or verb?" practice always use words the student has never seen.
- Work on a branch. Check that the partner (Emilio12-stack) hasn't pushed anything new before merging, and ask the owner before pushing to `main`.
- Test every screen at phone (380 px) and laptop (1,100 px) widths: no errors, no sideways scrolling.

## Current status (December 13, 2026)
- Built: lessons with "In English first", Sentences (with Short/Medium/Long), Grammar, Vocabulary (all words or Jenney's words, with search), Dictionary, Forms (One form, Build the word, Full chart, Synopsis, Name it, Noun or verb?, practice options like Latin Tutorial), Cases (with Parse it), Test, Review, Progress (daily goal, streak, accuracy by chapter and by declension/conjugation), Worksheets, Rules, Charts.
- The final version is on the `practice-focus` branch. `main` (the live GitHub Pages link) still has the prototype until it is merged.
- Progress is saved in each student's browser; there is no sign-in.
- Next: merge to `main`, user testing, word list check with Mr. Mulligan. Stretch: a class view for the teacher (needs sign-in and storage).
