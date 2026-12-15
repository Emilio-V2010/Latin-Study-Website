# Tabula

Tabula is a free Latin practice website. Its main focus is translating and understanding how grammar works in Latin and in English. It was made for Mr. Mulligan, a Latin teacher at STMA, and his students. Any Latin student can use it, whatever textbook their school uses. Chapters follow Jenney's *First Year Latin*, and the dictionary has about 38,000 Latin words.

## What students can do

Every practice page starts with a short lesson. If you pick more than one chapter, their lessons are combined into one lesson box, with a **Show** menu to read all of them together or one chapter at a time. Each lesson opens with **In English first**: the idea explained in English, because if you don't know a concept in English, the Latin is much harder. **Go into detail** opens a full English explanation, shows how Latin does it, and gives practice in English first, then in Latin.

- **Grammar:** find the subject, verb, direct object and other jobs in English sentences, then in Latin sentences. Some questions are trick questions with no subject or no object, like commands in English or Latin verbs whose ending already shows the subject. A "Choose what to practice" panel picks what comes up (subject, verb, direct object, indirect object, genitive, object of a preposition, and more), not the chapters.
- **Sentences:** translate Latin to English or English to Latin, with a step-by-step explanation of each sentence and new sentences generated on demand. A **Length** switch picks Short (3 or 4 words), Medium (5 to 7), or Long (9 or more) sentences. **Break it down** explains the sentence step by step; after a wrong answer it explains what went wrong, or breaks down the whole sentence if the answer is far off.
- **Vocabulary:** flashcards, Learn, Type it, and Gender practice. By default it uses **all words** in the dictionary, most common first. The **Jenney's words** button switches to the chapter word lists. Below the practice there's a search box for any Latin or English word.
- **Dictionary:** search about 38,000 Latin words by any form (*puellae*, *portābant*) or by English meaning. Words from Jenney's lists show their chapter, and **Practice its endings** drills that one word.
- **Forms:** make noun, adjective, and verb forms. Checkboxes let a student practice only what they've learned so far: nouns, adjectives, or verbs; each declension and conjugation; each tense; active or passive voice; and indicative, imperative, or subjunctive mood. **Synopsis** asks for one verb in every tense for one person. **Build the word** has you tap the ending that finishes a stem. The practice options also cover declension types (2nd M/N, 3rd M/F, N, i-stem, 4th M/N), cases including the vocative, deponent verbs, a timer, required long marks, and Limitless mode. While practicing, it shows accuracy, how many are right, and how many in a row. Ending practice (One form, Full chart, and Name it), Noun or verb?, and ending mistakes in Review and Test always use words that aren't in Jenney's lists. That way students have to read the ending instead of recognizing a word they already know.
- **Cases:** name the case of a word and how it is used, or **Parse it**: tap any word in a sentence and say what part of speech, case and number, or tense and person it is. Checkboxes pick which cases to practice (any mix).
- **Test:** a practice quiz with no hints.
- **Review:** every wrong answer comes back until it is answered right.
- **Progress:** a daily goal (10, 20, 30 or 50 answers) with a streak of days in a row, plus how many questions a student has answered in each chapter and what percent they got right, and attempts and accuracy for each declension and conjugation.
- **Worksheets:** six review sheets in the style of the class packets (prepositions and time, pronouns, passive and agent, infinitives, ablative of cause, imperfect and future), each with a rule box and parts. Every time you open a sheet it uses new words (or tap **New sheet with new words**), so students practice the idea instead of memorizing answers. They can be printed.
- **Rules:** short rules of Latin grammar, each with an example and a Practice button.
- **Charts:** every ending chart (nouns, adjectives, verbs, sum) for reference. Charts and Rules are closed while a student is taking a test.

Answers are accepted with or without macrons. A student's progress and mistakes are saved only in their own browser on their own device.

## How to view it

- **Online:** https://emilio-v2010.github.io/Latin-Study-Website/ (GitHub Pages, from the `main` branch of this repository).
- **On your own computer:** download this repository and double-click `index.html`. It opens in any web browser.

Pick chapters with the **Chapters** button. The 60 chapters are clumped into groups of ten (Chapters 1–10, 11–20, and so on), like the Settings menu: tap a group to open it, then tap chapters, or tap **Pick all** to take the whole group. Then open a study mode from the **Settings** button.

## How to update content

All of the site's content lives inside `index.html`. To change something:

1. On GitHub, open `index.html` and click the pencil icon (Edit).
2. Press Ctrl+F (Cmd+F on a Mac) and search for the part you want:

   | To change | Search for |
   | --- | --- |
   | A chapter's vocabulary list | `const WORDS` |
   | Nouns used in practice sentences | `const NOUNS` |
   | Verbs used in practice sentences | `const VERBS` |
   | The written practice sentences | `const SENTS` |
   | A chapter's lesson | `SEC[` followed by the chapter number, for example `SEC[12]` |
   | Chapter topics on the Progress page | `const LESSONS` |
   | In English first explanations and practice | `const CONCEPTS` and `const EBANK` |
   | Which concepts go with each chapter | `const CH_CONCEPTS` |
   | The Rules page | `const RULES` |
   | Worksheets | `const SHEETS` |

3. Make the change, keeping the same quote marks and commas around it.
4. Click **Commit changes** and write a short note saying what you changed.
5. Open the site and check that the change shows up and nothing else broke.

`vocabulary.js` is a separate word list that the site does not use yet.

## Folders and files

```
Latin-Study-Website/
├── index.html           the whole website: layout, styles, word lists, sentences, and code
├── CLAUDE.md            rules and current status for building with Claude Code
├── dictionary.js        the word data for the Dictionary page, Vocabulary, and new-word practice
├── vocabulary.js        a separate word list (not used by the site yet)
├── PROJECT-OUTLINE.md   our original project plan
└── README.md            this file
```

## Credits

The dictionary comes from WORDS by William Whitaker, which is free for any use. It has no macrons, so dictionary words show without them.

## Working on it together

- Before you start, get the latest version from GitHub.
- Don't both change the same part of the site at the same time.
- Give every saved change a short note saying what changed.

## Last updated

December 15, 2026
