# Federigo Enriques, *Le superficie algebriche* (1949) — Italian text, English translation and commentary

[Italiano](README.it.md)

Enriques's last book, his treatise on algebraic surfaces, published after his death with a preface by Guido Castelnuovo (Bologna: Nicola Zanichelli, 1949). This edition has the whole book in Italian and in English and a commentary on every
chapter, in one linked document. AI models transcribed the Italian, translated it and wrote the commentary.

**Maxim Leyenson scanned the book** and gave us the scan when we were looking for it ([issue #264](https://github.com/KokunoYumeto/modern-latex-manuscripts/issues/264)). Without it this edition would not exist.

**Reader, 24 December 2026, corrected on 30 December:** [PDF](pdf/Enriques_Le_superficie_algebriche_Italian_English_Commentary.pdf) (1,011 pages) · [LaTeX source](tex/). The edition is also [2612.03254 on Hexagon](https://hexagonmath.org/2612.03254), with the authorization
of Zanichelli, the publisher of the book.

**For the phone:** [read](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Enriques_Algebraic_Surfaces_original_and_English.epub) (EPUB, 2.3 MB) · [to be read aloud](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Enriques_Algebraic_Surfaces_English_to_listen_to.epub) · [all books for the phone](https://kokunoyumeto.github.io/mathematical-classics-epub/)

The Italian stands first (PDF page 8), then come the English (page 344) and the commentary (page 673). The page numbers of the print stand in the margin and open the same page in the other language, and every section has a link to the commentary
on it. The appendix has an Italian–English glossary with references to works in English (page 983), a guide to the notation (page 987), the misprints (page 992), and the sources and credits (page 1009). The glossary is also here as a table: [glossary.tsv](glossary.tsv).

**Earlier work.** No English translation of the book was found on 29 and 30 December 2026. [David Mumford](https://www.dam.brown.edu/people/mumford/beyond/papers/2011a--Enriques-AMS.pdf) and, in the same issue of the *Notices of the American Mathematical Society* (February 2011), [Donald Babbitt and Judith Goodstein](https://authors.library.caltech.edu/records/qb2r0-x6a58) discuss Chapter IX and translate the note on p. 333. Ours was compared with both, and the commentary on Chapter IX, § 5 uses Mumford's paper.

**The words, side by side.** The glossary of this book is not a list for it alone: [the Italian words of all our books side by side](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/glossaries/side-by-side/italian.md) shows where the same word occurs in several of our books, what each has for it, and why, where they differ. Since 29 December 2026 that table is also the common list from which our translations start: one English word for one meaning, and the authors' own words kept with a note. All our glossaries stand together in [one collection](https://github.com/KokunoYumeto/mathematical-glossaries), where you can [look up a word](https://kokunoyumeto.github.io/mathematical-glossaries/) in all of them.

## New on 24 December 2026

- **The English.** The first version was accurate, but often stiff. The running text and the notes were translated again from the Italian, so that Enriques and Castelnuovo are heard in their own voices.
  [Eight passages before and after](pdf/Enriques_Le_superficie_algebriche_Before_and_After.pdf) stand side by side with the Italian.
- **The missing pages.** Pages 284 and 285 and a part of page 186, which the first scan does not have, are added. They were read in the scan that the [Edizione Nazionale delle Opere di Federigo Enriques](https://www.federigoenriques.org/) has put
  online for study and research. It was also our second copy for the whole book, and we thank the national edition for it.
- **The Italian** was compared with both scans, page by page. In about 200 places a letter, a sign or a punctuation mark of ours was not that of the print, and is corrected.
- **One Italian text in place of two.** It gives the book as printed. A small circle marks each of the 344 misprints and slips that were noticed: the English has the reading that is meant, and a list gives the reasons, in the appendix and in
  [`misprints.csv`](misprints.csv). The Italian with these readings put in is [`tex/enriques_original_corrected.tex`](tex/enriques_original_corrected.tex).
- **The commentary** is now a part of the edition. §§ 7 and 18 of Chapter VIII are new, other passages are corrected, and some remarks that found fault with the print where it is right are gone.
  [What changed](https://github.com/KokunoYumeto/enriques-superficie-algebriche-commentary/blob/main/CHANGES_2026-12-24.md)

## Completeness and checks

- The whole book is there in both languages: the two prefaces, the introduction and the eleven chapters, with all notes. Only the printed table of contents is replaced, by a list of all 144 sections in both languages.
- A program compared all words of the Italian, about 143,000, with three machine readings of the two scans. What did not agree was looked up on the page.
- Then every page was compared with the print, above all the formulas, sign by sign, by 22 readers (Claude Opus 5.6). 458 small mistakes had been hidden in these pages, and they found all of them.
- Nine readers (Claude Opus 5.6) read all of the new English beside the Italian. Of 68 changes of meaning hidden in it they found 66.
- The new parts of the commentary were calculated a second time. Nobody has certified the proofs, neither those of the book nor those of the commentary.
- Some mistakes will remain. Corrections are welcome through the [issues page](https://github.com/KokunoYumeto/enriques-superficie-algebriche/issues).

## How it was made

- Scan: Maxim Leyenson.
- Transcription: gpt-6-astra (OpenAI) at maximum effort, November 2026.
- Typesetting of the first editions, reading of the whole book against the scan in six parts, text of the commentary: ChatGPT in Pro mode (OpenAI).
- Corrections, first English version, wording of the commentary: Claude Opus 5.5 (Anthropic) at maximum effort. gpt-6-astra at maximum effort read this English against the Italian. Claude Fable 5.2 (Anthropic) at maximum effort first put both
  texts into one document.
- The English of the running text and the notes: GPT-6.2 Sol (OpenAI) at maximum effort (Batch API, $4.91). The formulas on lines of their own, the headings and the shortest pieces still have the first English, edited.
- Every page beside the print, the new English beside the Italian, the mathematics of the new parts of the commentary: Claude Opus 5.6 (Anthropic) at high effort.
- Comparison with two scans, misprints, new parts and wording of the commentary, glossary, guide to the notation, typesetting: Claude Opus 5.6 at maximum effort.
- The instructions, what this book taught us, the costs, and a guide for doing the same with another book are in [how_it_was_made.yaml](how_it_was_made.yaml). [METHODOLOGY.md](METHODOLOGY.md) tells the whole history since November. The method
  is described [here](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/editions/METHOD.md).
- Coordination: Floris Alderliefste.

## Building

Run `pdflatex main.tex` in `tex/` until the references settle (three runs). To set the corrected Italian in place of the text as printed, write `enriques_original_corrected` for `enriques_original` in `main.tex`.

## To translate it into another language

Start from `tex/enriques_original_corrected.tex`. Build a glossary from standard works in the target language first; the one in the appendix can serve as a guide. Translate the prose in parts of some fifty pages with that glossary, for example
through a batch API, including headings, notes, tables and the words inside formulas. A program can set the formulas aside and put them back, so that the model returns only the words. Leave the mathematics, the page marks (`\Pg`) and the marks of
misprints (`\Sic`) as they are. Give the new links a prefix of their own with `\DepositPart` in `main.tex`, compile until the references settle, then compare the two texts and test the links.

## Earlier editions

Until 24 December 2026 this repository had four texts: the Italian and the English, each as printed and corrected, with notes in the margin. Their PDFs are in the [releases](https://github.com/KokunoYumeto/enriques-superficie-algebriche/releases),
their LaTeX in the [state of the repository before this edition](https://github.com/KokunoYumeto/enriques-superficie-algebriche/tree/b7e3b129f3). The lists of what was corrected in them, and of the readings that changed since, are in
[`records/`](records/).

## Rights

Federigo Enriques died in 1946 and Guido Castelnuovo, author of the preface, in 1952. In the countries that protect a work for 70 years after its author's death, Italy among them, the original work is in the public domain. Spain keeps a term of 80 years for authors who died before 7 December 1987: there the text of Enriques is free from 1 January 2027, and the preface may be protected until the end of 2032. In the United States it stays protected until the end of 2044 (it was published in 1949).
Zanichelli has authorized the free publication of this edition and of its English translation on Hexagon. Our transcription, translation, commentary, corrections and typesetting were produced by AI. They have no human author and, in our
understanding, are not protected by copyright; where any right of ours exists nonetheless, it is dedicated to the public domain under CC0 1.0. Where the original work is still protected, nothing here licenses or authorizes its reproduction,
translation or other use. This edition is published for educational, non-profit purposes, and we claim no rights we do not hold. If you hold rights in this work and object to its publication here, please open a GitHub issue and we will take it down.

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
