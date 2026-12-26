# Notes: part2-ch7, Chapter VII, Conduction in three dimensions

Printed pp. 338-344, PDF 378-384. Arts. 285-296, equations (1)-(19), Fig. 22.

## What was done

- Pass 1: read the seven page images with the OCR beside them; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/part2-ch7.ptx`. Prose from the OCR checked line by line against the page images; every formula read from 300-dpi zooms (one at 600 dpi). Each article is a `section` (`part2-ch7-art-NNN`), titled by the italic subheading printed before it, else `<title/>`, as in the other chapters. Page comments at each printed page start.
- Fig. 22 cropped as `assets/part2-ch7-figure-1.pdf/.svg` (PDF 378, box 40, 381, 80, 74 pt), with an empty caption (the original prints only "Fig. 22.") and a description.
- Pass 3: `./scan validate` is clean, every reference has its target.

Displays per page, checked against the file: PDF 378: 2; 379: 11; 380: 6; 381: 5; 382: 2; 383: 1; 384: 2.

## References

- Art. 21 (PDF 384) → `xref` to `preliminary-measurement-art-21`.
- Art. 647 (PDF 382) → in Volume II, not in this book; printed text with `<!-- XREF: Volume II, Art. 647, not in this book -->`.
- Equations (8), (9), (15), (17), (18) cited inside the chapter: `xref text="custom"` with the printed label.

## Looks wrong in the original (kept as printed)

- PDF 379, Art. 286: the quantity leaving through ABC is printed "½ r γ/lmn" — r, not r² (checked at 600 dpi); the next display has r²γ.

## Faint or broken marks (kept at the sensible reading)

- PDF 380: the label of equation (8) is broken and looks like "(ɛ)"; read as (8) (sequence 7, 8, 9 and the reference "(8) and (9)" on PDF 381).
- PDF 380: a speck after the label "(12)" and a dot in the right margin near the end of Art. 288 — not printed text.
- PDF 379: punctuation after displays printed as raised dots (·) is written as full stops.

## Judgments for the reviewer

- PDF 379, (5): the old notation for the square of a derivative (bar over the fraction, vertical rule at its right, index 2) written `\left.\overline{\frac{d\lambda}{dx}}\right|^2`. Conventions do not cover it yet.
- PDF 378-379: displays set with words to their left ("If we put", "then", "Let", "or", "is λ″, then") — the words are prose and the formula a display. In (15), "Hence" and "Similarly" are part of the display (`\text{}`) because the three lines share one label and one brace.
- PDF 378: the formula "r/l, r/m, and r/n" set on its own line beside the figure is a display.
- PDF 384: the angle ε is the lunate epsilon, written `\epsilon` (survey: "The Greek \epsilon is used for angles").
- Section title of Art. 295: the printed heading is "Equation of ‘Continuity.’" — written `Equation of <sq>Continuity</sq>`, dropping the heading's full stop (inside the quote) as all titles drop it. In the prose of Art. 295 the sentence "...called the Equation of ‘Continuity.’" keeps the stop inside `<sq>` as printed.
- The fractions ½ are written `\tfrac{1}{2}` (the print sets a small ½).
- Fig. 22 labels "r n", "r m", "r l" beside C, B, A are tiny; they stand for r/n, r/m, r/l (no bar is visible at 150 dpi). Only the description mentions them; the figure is a crop.
- Line-end hyphens joined: con-secutive, deter-mined, inde-pendent, con-tinuous, sub-stance, suc-cessive, par-ticular, Hydro-dynamics. "Current-Function" (PDF 382, divided at "Current-/Function") keeps its hyphen, since the subheading prints "Current-Functions" mid-line; "direction-cosines", "current-sheet", "non-conducting" are hyphenated mid-line.

## Renumbered divisions

None.

## Conventions to add

- Vinculum square of a derivative: `\left.\overline{\frac{d\lambda}{dx}}\right|^2` (PDF 379).
- `\tfrac{1}{2}` for the small printed ½ in formulae.

## Not settled

Nothing unreadable.
