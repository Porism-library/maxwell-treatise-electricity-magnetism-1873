# Notes: part2-ch5, Chapter V, Electrolytic polarization

Printed pages 318-328, PDF 358-368. The chapter starts at the head of PDF 358 and ends at the foot of PDF 368; nothing of Chapter IV or VI is on these pages.

## What was done

- Pass 1: read the eleven page images with the OCR text beside them, and wrote `manifest.md`.
- Pass 2: wrote `source/entries/part2-ch5.ptx`. The prose comes from the OCR and was checked against the page images. The symbols, the display, the footnotes, the numbers and the figure labels were read on zooms. There is a page comment at the start of each printed page (318-328). Arts. 264-272 are each a section with an empty title, except Art. 272, which takes the italic subheading "On Constant Voltaic Elements" printed above it (as part2-ch2 does for Art. 242).
- Fig. 21 was cropped from PDF 367 (box 48, 365, 245, 139 pt) to `assets/part2-ch5-figure-21.pdf` / `.svg`, and checked: the whole drawing and its labels, without the text line above or the label "Fig. 21." below.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Counts: 9 sections, 1 display (`md`, PDF 362: `Q = A\sigma.`, the only display in the chapter), 7 footnotes, 1 figure, 0 numbered equations. No macros added.

## OCR errors corrected (each checked on the image)

- "Wuen" → "When" (small capitals, PDF 358); "clectrodes" → "electrodes" (PDF 358); "1s" → "is" (PDF 359).
- "Nippoldtt" → "Nippoldt" plus the double-dagger mark; "+" → dagger marks (PDF 358, 364).
- "o" → σ and "y" → p throughout Arts. 268-269 (PDF 360-361); "Z", "7’", "7" → T (PDF 361); "Ad" → A, "Ao" → Aσ (PDF 362).
- "SO," → SO₄ (PDF 366, 368); "zine" → "zinc" (PDF 365-368); "Proc. R. &." / "R. §." → "Proc. R. S." (PDF 364, 367).
- Stray quotation marks and specks the OCR read at the start or end of lines ("‘The", "‘It", ".", ":", "7", "_") are not in the print.

## Judgments for the reviewer

- PDF 360-361: σ (round bowl with a flag) and italic p (slanted stem with serif foot, not ρ) read on zooms, following the conventions file. T on PDF 361 is a plain italic capital.
- PDF 360-361: the considerations "(1)", "(2)" (Art. 268) and "(3)" (which opens Art. 269) are run-in numbers in ordinary paragraphs, not a list, since (3) begins a new article; kept as printed text.
- PDF 362: a faint speck after "direction" in "in the same direction as the original discharge" is not a comma (zoomed); no comma written.
- PDF 358: the footnote "Pogg. Ann. ..." prints "Pogg." roman and "Ann." italic; only "Ann." is a `pubtitle`, as part2-ch2 does with the same reference.
- PDF 363: Varley's footnote prints "‘Electric Telegraphs, &c.,’" in single quotes, written `<sq>Electric Telegraphs, &amp;c.,</sq>`.
- PDF 364, 367: "Proc. R. S." is italic, a `pubtitle`, as elsewhere in the book.
- PDF 364: "100°C" is written `100<degree/>C`, as part2-ch2 / other entries write degrees.
- PDF 366, 368: SO₄ is written `\mathrm{SO_4}`, as the book's other entries write chemical formulae.
- PDF 367: Fig. 21 has the printed label "Fig. 21." and no caption: `<caption/>`, with the number in the Original comment. One label in the drawing, after "LEVEL of SIPHON", reads "Zn SO4" and "Cu SO4" joined by a small mark that cannot be read even at 600 dpi (perhaps "+" or "&"); the description says "joined by a small mark". It affects only the description.
- References: "Art. 262" (PDF 360) is in part2-ch4, which has no articles yet, so it is printed text with `<!-- XREF: part2-ch4, Art. 262 -->`. "Arts. 62, 111" (PDF 363) and "Art. 211" (PDF 364) are `xref`s to `part1-ch1-art-62`, `part1-ch5-art-111`, `part1-ch13-art-211`.
- Running heads (PDF 359-368) and the signature marks "VOL. I." / "Y" (PDF 361) and "Y 2" (PDF 363) are not transcribed.

## Unreadable

Nothing in the text. The one small mark in a figure label (PDF 367) is noted above.

## Looks wrong in the original

Nothing found.

## Renumbered divisions

None.

## Conventions to add

None.
