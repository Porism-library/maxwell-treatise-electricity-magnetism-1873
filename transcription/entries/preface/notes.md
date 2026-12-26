# Notes: Preface (printed pp. v–xiv, PDF 11–20)

## What was done
- Pass 1: read every page image (PDF 11–20) next to `./scan pagetext 11 20` and wrote `manifest.md`.
- Pass 2: transcribed the whole preface into `source/entries/preface.ptx`. The prose comes from the OCR, checked line by line against the page images. The Greek words were read at 600 dpi (PDF 11), and the German and French titles at about 280 dpi (PDF 19). The first entry is "PREFACE." at the top of PDF 11. The last is the date "Feb. 1, 1873." on PDF 20. The next entry (errata, PDF 35) is a separate leaf, and PDF 21–34 hold the contents, which belong to no entry.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Counts
- Paragraphs: 37, the date line included. Footnotes: 2. Displays, figures, tables and mathematics: none. `xml:id`s added: none beyond the root.

## Markup choices
- *Electric* and *Magnetic* (PDF 11) are italic words, marked `em`.
- The Greek words ἤλεκτρον and μάγνης (PDF 11) are in `<foreign xml:lang="el">`. The first has the breathing and the acute together over the eta (ἤ), clear at 600 dpi.
- Book titles are marked `pubtitle`, including "*Researches*" used alone (PDF 20).
- "&c." is kept as printed (`&amp;c.`).
- "aims—to" (PDF 20) is written `<mdash/>`.
- The date is a final paragraph, with "Feb." in `em` as printed. The preface prints no signature.
- Page comments sit inline where a page turns mid-paragraph. The first is `<!-- page [v] (PDF 11) -->`, since p. v prints no number (the page map says the number is implied).

## Line-end hyphenation
- Every line-end split is joined into one word: phenomena, Electromagnetism, Transactions, connected, speculations, mathematicians, synthesis, summation, distance, additional, consecutively, and the rest. There are no mid-line hyphenated forms in the entry to follow. "lecture-room" (PDF 15) is hyphenated mid-line, so it keeps its hyphen.
- "Elek-trostatik" (PDF 19) is joined as "Elektrostatik", the German spelling.

## Not transcribed
- The library accession number "812245", stamped at the foot of PDF 11.
- Stray specks: one after "after" (PDF 11), one before "they" in "as they are" (PDF 20), and a mark at the start of "take up" and "and which" (PDF 15). None of them is a character of the text.

## Looks wrong in the original
- Nothing. The odd OCR readings ("Llectric", "nays", "Reabungselektricitdt", "Eaperimental", "Faradays") are the OCR's own. The page prints Electric, μάγνης, Reibungselektricität, Experimental and Faraday's.

## For the reviewer
- The two Greek words (PDF 11): ἤλεκτρον and μάγνης.
- "d'Electricité" (PDF 19): the E carries no accent on the page, and it is kept that way.

## Renumbered divisions
- None.

## Conventions to add
- Greek words in the prose: `<foreign xml:lang="el">`, with polytonic accents as printed.
- An unnumbered first page of an entry gets a page comment with its number in brackets, e.g. `<!-- page [v] (PDF 11) -->`.
