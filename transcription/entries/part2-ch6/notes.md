# Notes: part2-ch6, Linear electric currents (Part II, ch. VI)

Printed pp. 329-337, PDF 369-377, Arts. 273-284. The whole entry, from "CHAPTER VI." at the
head of PDF 369 to the foot of PDF 377 (signature "VOL. I.", "Z" left out). Part2-ch7 begins
on PDF 378.

## What was done

- Pass 1: read every page image with the OCR text; manifest in `manifest.md`.
- Pass 2: `source/entries/part2-ch6.ptx`. Prose from the OCR checked against the page images;
  all mathematics read from 300-dpi zooms (in `zoom/`). Structure as in part2-ch1/part2-ch4:
  each article a `section` (`part2-ch6-art-N`), the italic subheading before an article its
  title, the two subheadings inside articles (Art. 275 "Potential at any Point of the Series",
  Art. 276 "Current in any Branch of a Multiple Conductor") titled `paragraphs`.
- Pass 3: `./scan validate` clean; every reference has its target.

## Counts

- 12 sections (Arts. 273-284), 2 `paragraphs`, 1 `theorem` (Art. 284), 1 `ol` (Kirchhoff's two
  conditions, Art. 282).
- 31 numbered equations: printed (1)-(8) (Arts. 274-276) and, numbering restarting, (1)-(23)
  (Arts. 280-283). All `number="yes"` with the printed label in an `Original` comment, ids
  `part2-ch6-eq-ART-N`; references to them are `xref text="custom"` with the printed label.
- 11 unnumbered displays. Displays per page checked against the scan: 369: 1, 370: 7, 371: 5,
  372: 1, 373: 3, 374: 7, 375: 5, 376: 4, 377: 8 printed lines ((20) and (21) are one `md`
  with two rows).
- No footnotes, no figures, no macros added.

## Cross-references

All are `xref`s, the targets already in the book: Art. 69 → `part1-ch2-art-69` (PDF 369),
Art. 88 → `part1-ch3-art-88` (PDF 375), Art. 242 → `part2-ch2-art-242` (PDF 376), Art. 282 →
own `part2-ch6-art-282` (PDF 369).
"by equations (2)" inside the continuation line of eq. (4) (PDF 370) is inside the display
and is left as text, not a link.

## Looks wrong in the original (kept as printed)

- PDF 374, eq. (6): the second bracket begins `K_{pq}E_{p1}` where the pattern gives `K_{p1}E_{p1}`.
  Confirmed on the zoom.
- PDF 374, eq. (4): `Q_1 + Q_2 \cdots + Q_n = 0`, no plus sign before the dots.
- PDF 374: "for the value of P_p − P_n" and eq. (10) with (P_p − P_n)D on the left while the
  right side ends in terms with D_pq and Q_q; kept as printed.
- PDF 373: electrostatic dimensions of resistance [L^{-1}T] and of specific resistance per
  unit of weight [L^{-3}MT], read on the zoom, as printed.

## Judgments for a reviewer

- PDF 371, Art. 277: a speck before ρ in "be ρ" (OCR "‘p"); left out, comment in source.
- PDF 372: a faint dot after "then" before the display R = l²r/m, paler and lower than a full
  stop; read as a speck, comment in source.
- PDF 376: a speck after "equal to" in Kirchhoff's condition (2); left out.
- PDF 374: "let K_pp" in the prose has an upright K; written `K_{pp}`, comment in source.
- PDF 377: squares like X²_pq are printed with the subscript set to the right of the
  superscript; written `X^2_{pq}` (comment in source).
- PDF 374, determinant (9): written as `\left| array \right|`; the row of dashes is
  `\text{- - - -}` in each column; the low dots "......" as `\ldots\ldots`.
- PDF 370, eq. (4): three rows in one `md`, the middle row the words "the sum of the separate
  electromotive forces," as printed inside the display; number on the first row, where printed.
- Multi-line (6), (8), (10): the number on the last row, where printed.
- PDF 376, eq. (15) `K_{pq} . R_{pq} = 1`: the dot between the factors is printed; kept.
- Art. 284 marked up as a `theorem` (no heading printed; the text is upright and is announced
  by "Hence the following theorem:" at the end of Art. 283). PreTeXt adds a "Theorem" heading.
- Kirchhoff's conditions "(1)", "(2)" (PDF 376) as an `ol` with marker "(1)".
- Summation sign printed as a small Greek capital Σ: written `\Sigma`, as the survey notes.
- Chapter title in sentence case, as the other chapters' files have it (scan prints
  "LINEAR ELECTRIC CURRENTS." in capitals).
- No Latin/Greek letter doubts: ρ (Art. 277) is clearly the Greek letter (tail without
  serif); everything else is Latin.

## Renumbered divisions

None.

## Conventions to add

- A small capital Σ used as a summation sign is written `\Sigma`, not `\sum` (PDF 377).
- A row of dashes in a determinant: `\text{- - - -}` in each column (PDF 374).

## Unreadable

Nothing.
