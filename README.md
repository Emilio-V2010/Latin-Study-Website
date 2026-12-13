# Tabula

Tabula is a free Latin practice website for students using Jenney's *First Year Latin*. It was made for Mr. Mulligan, a Latin teacher at STMA, and his students, and works for any Latin student. It covers all 60 chapters, and every practice question uses only the words and grammar from the chapters a student picks.

## What students can do

Every practice page starts with a short lesson on the chapter's grammar, then goes straight into practice.

- **Sentences:** translate Latin to English or English to Latin, with a step-by-step explanation of each sentence and new sentences generated on demand.
- **Vocabulary:** flashcards, Learn, Type it, and Gender practice. A **Words** switch picks between **Jenney's words** (the chapter lists) and **All dictionary words** (new words from the full dictionary).
- **Dictionary:** search about 36,000 Latin words by any form (*puellae*, *portābant*) or by English meaning. Words from Jenney's lists show their chapter, and **Practice its endings** drills that one word.
- **Forms:** make noun, adjective, and verb forms. Checkboxes let a student practice only what they've learned so far: nouns, adjectives, or verbs; each declension and conjugation; each tense; active or passive voice; and indicative, imperative, or subjunctive mood. While practicing, it shows accuracy, how many are right, and how many in a row. Ending practice uses words from the dictionary that aren't in Jenney's lists, so students practice the pattern instead of a word they've memorized. **Noun or verb?** works the same way.
- **Cases:** name the case of a word and how it is used.
- **Test:** a practice quiz with no hints.
- **Review:** every wrong answer comes back until it is answered right.
- **Progress:** how many questions a student has answered in each chapter and what percent they got right.

Answers are accepted with or without macrons. A student's progress and mistakes are saved only in their own browser on their own device.

## How to view it

- **Online:** https://emilio-v2010.github.io/Latin-Study-Website/ (GitHub Pages, from the `main` branch of this repository).
- **On your own computer:** download this repository and double-click `index.html`. It opens in any web browser.

Pick chapters with the **Chapters** button, then open a study mode from the **Settings** button.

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

3. Make the change, keeping the same quote marks and commas around it.
4. Click **Commit changes** and write a short note saying what you changed.
5. Open the site and check that the change shows up and nothing else broke.

`vocabulary.js` is a separate word list that the site does not use yet.

## Folders and files

```
Latin-Study-Website/
├── index.html           the whole website: layout, styles, word lists, sentences, and code
├── dictionary.js        the full Latin dictionary used by the Dictionary page and new-word practice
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

December 13, 2026
