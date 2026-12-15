# Tabula: spec and notes for Claude Code (CLAUDE.md)

This file is the project spec, saved as CLAUDE.md so Claude Code always builds from it. The owner doesn't code: they describe changes in plain words and Claude makes them.

## Rules for Claude Code

- Keep it one page: `index.html` holds the layout, styles and code. The full dictionary stays in `dictionary.js`.
- Content lives in the named lists in `index.html`: `WORDS`, `NOUNS`, `VERBS`, `SENTS`, `SEC`, `LESSONS`, `CONCEPTS`, `EBANK`, `RULES`, `SHEETS`.
- Use only the colors and fonts in the Design system section.
- Main focus: translating and understanding grammar in English and Latin. Endings and "Noun or verb?" practice always use words the student has never seen. Grammar and Forms follow their checkboxes, not the chapter picker.
- Every "find it" question that can have no answer gets a "There is no…" button.
- Work on a branch. Check that the partner (Emilio12-stack) hasn't pushed anything new before merging, and ask the owner before pushing to `main`.
- Test every screen at phone (380 px) and laptop (1,100 px) widths: no errors, no sideways scrolling.
- At the end of each work session, update the Current status section below.

**December 14, 2026 · hollyherc918-max, with partner Emilio12-stack**

Tabula is a free Latin practice website. The final version is due
**December 14, 2026**. Everything in this spec marked “built” is on the
site now.

# Project summary

- **Client:** Mr. Mulligan, a Latin teacher at STMA.
- **Users:** any Latin student, on phones and school Chromebooks or
  laptops about equally. Chapters follow Jenney’s *First Year Latin*,
  but students using other books can use it too.
- **Main goal:** help students translate between Latin and English and
  understand grammar concepts in English and in Latin. If you don’t know
  a concept in English, the Latin is much harder, so every lesson starts
  in English.
- **Not the main goal:** chapter vocabulary. It is there (the “Jenney’s
  words” button) but practice is built around grammar and translation.

# Users and goals

- **Student doing homework or studying for a quiz:** pick a chapter,
  read a short lesson, translate sentences both ways, practice endings,
  take a practice test, fix their mistakes in Review.
- **Student who is behind or confused:** read the idea in English first,
  open “Go into detail,” look up any word in the Dictionary, use Rules
  and Charts, and go back to earlier chapters.
- **Mr. Mulligan (client):** send one link to the class; students can
  print worksheets; each student’s Progress page shows how they are
  doing.

# Site map and navigation

- **One page.** The header and footer never change. The Settings menu
  switches the screen in the middle.
- **Header:** title and one-line description, today’s goal and streak,
  chapter picker, Settings menu.
- **Screens in the Settings menu:** Sentences, Grammar, Vocabulary,
  Dictionary, Forms, Cases, Test, Review, Progress, Worksheets, Rules,
  Charts.
- **Footer:** where the words and sentences come from, and the
  dictionary credit.
- **Chapter picker:** sets the chapter for lessons, Sentences, Vocabulary (Jenney's words), Cases and Test. Grammar, Forms and Cases use their own "Choose what to practice" checkboxes. The picker
  clumps the 60 chapters into six groups of ten (Chapters 1–10, 11–20,
  and so on), laid out like the Settings menu. Tap a group to open it,
  then tap chapters, or use "Pick all" to take the whole group at once.
  Each group shows how many of its chapters are picked.

# Page by page requirements

Every practice screen accepts answers with or without macrons (unless
“Require long marks” is on) and sends misses to Review.

- **Lessons (top of Sentences, Forms, Cases):** one lesson box for the
  chosen chapters, starting with “In English first” and a “Go into detail”
  button. Picking several chapters combines them into one box, with a
  Show menu: all together (up to 12 chapters) or one chapter at a time,
  with next and back buttons. *Done when* every chapter 1 to 60 has a
  lesson and an English concept. **Built.**
- **Sentences:** translate Latin to English or English to Latin, with
  a Break it down button (every step: verb, subject, each word's job).
  After a wrong answer, it says what went wrong (a tense, a word, an
  ending); if the answer is far off, it shows the whole breakdown. Length switch: Short (3 to 4 words), Medium (5 to 7),
  Long (9 and up). Generate new sentences. *Done when* all 1,200+
  sentences grade correctly and generated sentences use only the chosen
  chapters. **Built.**
- **Grammar:** find the subject, verb, direct object and other jobs in
  English sentences, then in Latin. "Choose what to practice"
  checkboxes, not chapters, decide what comes up: subject (nominative),
  verb, direct object (accusative), indirect object (dative), genitive,
  object of a preposition (accusative or ablative), predicate noun,
  adjective, adverb, appositive; tense, active or passive, and kind of
  sentence; and any of 48 grammar ideas. Trick questions with no
  subject or no object always have a "There is no…" button. *Done when*
  every box changes which questions appear. **Built.**
- **Vocabulary:** flashcards, Learn, Type it, Gender. “All words” (about
  38,000 dictionary words, most common first) or “Jenney’s words”
  (chapter lists). A search box for any Latin or English word.
  **Built.**
- **Dictionary:** search about 38,000 Latin words by any form or by
  English meaning; Jenney’s words show their chapter; “Practice its
  endings” for one word. **Built.**
- **Forms:** One form, Build the word, Full chart, Synopsis, Name it,
  Noun or verb?
  - Endings and “Noun or verb?” always use words the student has never
    seen.
  - “Choose what to practice” decides the questions, not the chapters. New students start with the basics checked (1st and 2nd declension, 1st and 2nd conjugation, present, imperfect and future, active, indicative), and a button checks the boxes for what their chapters cover. Boxes: declension types (1st; 2nd M and N; 3rd
    M/F, N and i-stem; 4th M and N; 5th), cases including vocative,
    conjugations, tenses, voice, mood, Select all.
  - Session options: deponent verbs (None, Include, Only), timer (Open,
    1, 2, 5 or 10 minutes), case order, Require long marks, Limitless
    mode (auto next), Show declension or conjugation.
  - Accuracy, right in a row, and best streak.
  - *Done when* every box changes which questions appear. **Built.**
- **Cases:** name the case and its use, or "Parse it" (tap any word:
  part of speech, then case and number or tense and person). Checkboxes
  pick any mix of cases (nominative to locative) and active or passive
  verbs; recent sentences are not repeated. **Built.**
- **Test:** a practice quiz with no hints; Mixed or Only my mistakes;
  score at the end; misses go to Review. Charts and Rules are locked
  during a test. **Built.**
- **Review:** every mistake, practiced again with new words, until it is
  answered right. **Built.**
- **Progress:** daily goal (10, 20, 30 or 50) and streak; percent right
  for each chapter; attempts and accuracy for each declension and
  conjugation, with the last 10 answers. **Built.**
- **Worksheets:** six review sheets in the style of the class packets
  (prepositions and time, pronouns, passive and agent, infinitives,
  ablative of cause, imperfect and future), each with a rule box and
  Parts A to E; new words every time a sheet is
  opened, and a “New sheet with new words” button; score; Print this
  sheet. **Built.**
- **Rules:** 59 short rules of Latin grammar with examples and a
  Practice button. **Built.**
- **Charts:** every ending chart (nouns, adjectives, all verb tenses,
  sum, subjunctive, imperatives), plus pronouns, irregular verbs,
  participles and infinitives, prepositions, numbers, vocative and
  locative. Locked during a test. **Built.**

# Content outline

1.  Parts of speech
2.  Basic English, then Latin grammar: steps 1 to 9 (yes/no, find it,
    and find it and explain why; in English, in Latin, and in Latin with
    words you don’t know)
3.  Speech: nouns (1st to 5th declension); verbs (conjugations, tenses,
    voice, mood); adjectives; prepositions; pronouns; conjunctions;
    adverbs; interjections
4.  Grammar: subject; verb agreement; ablative of means; ablative of
    accompaniment; accusative of direct object
5.  Basic English, then Latin grammar, second round: steps 1 to 9 plus
    conjugating a verb you don’t know
6.  2nd conjugation
7.  3rd conjugation present, imperfect, future, perfect, pluperfect and
    future perfect passive
8.  Imperative active and passive
9.  Adjectives

The Grammar screen covers steps 1 to 9: tap-to-find questions in
English, then in Latin, with endings practiced on unknown words.

# Design system

- **Look:** a Roman wax tablet in a wooden frame on pale stone, with one
  purple accent.
- **Colors (light, then dark):** Stone \#ECEEE9 / \#141917; Paper
  \#F9FAF7 / \#1C2320; Ink \#1E2622 / \#E4E7E0; Muted \#56605A /
  \#9BA59E; Line \#C9CFC6 / \#343E38; Purple \#5A2A6B / \#CDA6DE; Purple
  soft \#E9DEED / \#2E2334; Wax \#1F2B27 / \#0D1412; Wax ink \#ECE6D0;
  Wood \#BE9559 / \#9A7541; Good \#2C6B41 / \#7CC694; Bad \#9E2B25 /
  \#EE928A; Gold \#8F6510 / \#EBC76F.
- **Fonts:** Marcellus for the title (44 to 72 px) and headings (23 px);
  Gentium Book Plus for body (18 px) and buttons (17 px).
- **Layout:** max width 736 px; 16 px side margin on phones; the page
  never scrolls sideways; buttons at least 44 px tall; pill-shaped
  switches; 8 px card corners.

# Priorities

## Must have for the prototype (Dec 7)

- [x] All 60 chapters selectable (in groups of ten), with practice for every chapter
- [x] Sentences, Vocabulary, Forms, and Cases working for chapters 1 to
  60
- [x] Settings button that holds every screen
- [x] Review list of mistakes
- [x] Works on a phone with no sideways scrolling
- [x] Site published at a link the class can open (GitHub Pages)

## Must have for the final (Dec 14)

- [x] Progress screen with a percent for each chapter
- [x] Collapsible sections, one per chapter (now the collapsible lesson
  at the top of each practice screen)

## Nice to have (built for the final)

- [x] In English first lessons with Go into detail
- [x] Grammar practice in English and Latin, with trick questions
- [x] Dictionary of about 38,000 words; endings always practiced on
  unknown words
- [x] Practice options like Latin Tutorial (declension types, cases,
  deponents, timer, long marks, limitless mode)
- [x] Build the word, Synopsis, Parse it
- [x] Worksheets that can be printed, with new words each time
- [x] Rules and Charts (locked during tests)
- [x] Daily goal, streak, and accuracy per declension and conjugation
- [x] Sentence length levels
- [ ] Audio of Latin read aloud (tried, then removed: the browser voice
  was not good enough)
- [ ] A light/dark switch button (the site follows the device’s light or
  dark setting instead)

## Stretch feature

- [ ] Class view for Mr. Mulligan showing each student’s progress. This
  needs sign-in and a place to store data, so it is not built. Today
  each student’s progress stays in their own browser.

# Build steps for Claude Code

1.  **Done.** Set up the repo, README, and CLAUDE.md with the rules: one
    page; only the spec’s colors and fonts; work on a branch and check
    before merging.
2.  **Done.** Shared design pieces (tablet, buttons, switches, cards).
3.  **Done.** Publish the site with GitHub Pages.
4.  **Done.** Progress screen. Check: the percent moves after answering.
5.  **Done.** Collapsible lessons. Check: each one opens and closes.
6.  **Done.** Practice-focused redesign, dictionary, Grammar,
    Worksheets, Rules, Charts, practice options.
7.  **Done.** README for classmates.
8.  **Done.** Automatic checks on every screen at phone (380 px) and
    laptop (1,100 px) widths: no errors and no sideways scrolling.
9.  **Done.** Merged the `practice-focus` branch into `main` so the live
    link shows the final version.
10. **To do.** Word list check with Mr. Mulligan and user testing
    (below).

# Test plan

- **Testers:** 3 to 5 Latin students from the class, plus Mr. Mulligan
  if he has time. Half on phones, half on Chromebooks.
- **How:** give each tester the link and the tasks below, watch without
  helping, and write down what happens.
- **What to measure:** did they finish (yes/no), how long it took, where
  they got stuck, and how easy it felt (1 to 5).

**Tasks and what success looks like**

1.  Open the link and pick chapter 12. *Success:* chapter 12 is picked
    in under 30 seconds.
2.  Translate two sentences from Latin to English, using Step by step
    once. *Success:* both are marked right, or the student can say why
    one is wrong.
3.  In Forms, practice only 3rd declension nouns in the ablative and
    answer 5. *Success:* every question asks for the ablative of a 3rd
    declension noun.
4.  Look up the English word “war” in the Dictionary. *Success:* finds
    *bellum* in under 20 seconds.
5.  Open a lesson’s “Go into detail” and answer 3 English questions.
    *Success:* finds it without help.
6.  Do Part A of the Worksheet “The passive voice and the personal
    agent.” *Success:* finishes and sees the score.
7.  Find your accuracy for 1st conjugation on the Progress page.
    *Success:* finds it in under 30 seconds.

**Results log**

| Tester | Device | Task | Finished? | Time | Where they got stuck | Ease (1 to 5) |
|--------|--------|------|-----------|------|----------------------|---------------|
|        |        |      |           |      |                      |               |
|        |        |      |           |      |                      |               |
|        |        |      |           |      |                      |               |

# Data and file structure

- `index.html`: the whole site (layout, styles, and code). The content
  lives in named lists near the top of the code so it can be changed
  without touching the logic: `WORDS`, `NOUNS`, `VERBS`, `SENTS`
  (sentences), `SEC` (lessons), `LESSONS` (chapter topics), `CONCEPTS`
  and `EBANK` (English first), `RULES`, `SHEETS` (worksheets).
- `dictionary.js`: the full Latin dictionary as a separate data file
  (from WORDS by William Whitaker, free for any use).
- `vocabulary.js`: a separate word list from the class (not used yet).
- `README.md`: how to view the site, where it is hosted, how to update
  content, the file list, and the last update date.
- `CLAUDE.md`: the rules for building and the current status.
- `PROJECT-OUTLINE.md`: the original outline.

# CLAUDE.md current status

- All screens in this spec are built and tested at phone (380 px) and
  laptop (1,100 px) widths, with no errors and no sideways scrolling, and
  every kind of answer is checked to grade correctly (last full check:
  December 15, 2026).
- Known issue: most content is in named lists inside `index.html`, not
  in separate data files; only the dictionary is its own file.
- The final version is on `main` (the live GitHub Pages link), merged
  from the `practice-focus` branch on December 14, 2026, and updated on
  December 15, 2026 with the combined lesson box, chapter groups, and
  worksheets with new words each time.
- Progress is saved in each student’s own browser; there is no sign-in.
- Next: user testing and the word list check with
  Mr. Mulligan.

# Open questions for the client

- [ ] Is the class vocabulary list we used the final one for all 60
  chapters?
- [ ] Are original practice sentences fine, or should they match the
  textbook’s exercises?
- [ ] Is GitHub Pages fine for where the site lives, or should it go on
  the school site or Google Classroom?
- [ ] Is a progress page on each student’s device enough, or do you want
  a class view (needs sign-in)?
- [ ] Should students be able to turn off the daily goal and streak?
- [ ] Which other review sheets would you like added to Worksheets?
