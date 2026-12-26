# Notes: part2-ch9, Chapter IX, Conduction through heterogeneous media

Printed pages 360-373, PDF 400-413, Arts. 310-324. The chapter fills its pages: it begins at
the top of PDF 400 and ends at the foot of PDF 413 (Chapter X begins on PDF 414).

## What was done

- Pass 1: I read every page image beside the OCR and wrote `manifest.md`.
- Pass 2: I wrote `source/entries/part2-ch9.ptx`. The prose comes from the OCR, checked
  sentence by sentence against the page images. Every display was read from 300-dpi zooms
  (in `zoom/`). The structure follows the finished neighbour `part2-ch10`: one `section` per
  article with an empty title; an italic subheading printed before an article becomes its
  title; numbered displays are `mrow number="yes"`, with the printed number in an
  `Original` comment; references to them are `xref text="custom"`.
- Figures: Fig. 23 (PDF 407) and Fig. 24 (PDF 413) are cropped as
  `assets/part2-ch9-figure-1` and `-2` (`./scan crop 407 124 431 177 80 1`,
  `./scan crop 413 221 85 84 60 2`). Each has an empty caption, because only "Fig. N." is
  printed, and a `description`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count per page, scan against file: 400: 2, 401: 10, 402: 7 (311 (1) and (2) in
  one `md`), 403: 3, 404: 5, 405: 6, 406: 6 ((1) and (2) in one `md`), 407: 0, 408: 9,
  409: 4, 410: 4, 411: 3, 412: 5, 413: 7 plus the coordinate table. They agree.

## Equation numbering

There are three runs: (1)-(15) in Art. 310; (1)-(17) across Arts. 311-314; (1)-(17) across
Arts. 315-318 ((1)-(7) in 315, (8)-(17) in 318). Each display's `xml:id` names the article
where its run begins (`part2-ch9-eq-311-6` is the (6) printed in Art. 312). In the book's
numbering they print as 9.1, 9.2, ...

## Cross-references

- Arts. 222 and 246 (PDF 400) are `xref`s to `part1-ch13-art-222` and `part2-ch3-art-246`.
- Art. 190 (PDF 407) is an `xref` to `part1-ch12-art-190`.
- Arts. 297, 298 and 303 (PDF 409, 410, 412, 413) are in part2-ch8, which is not yet
  transcribed, so they carry `<!-- XREF: part2-ch8, Art. N -->`.
- "equation (6)" (PDF 403) is an `xref` to `part2-ch9-eq-311-6`.

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 406, (3) of Art. 315: V₁ = E/r₁ + E₂/r₁. The image term at I would be E₂/r₂, but the
  page prints r₁ in both denominators.
- PDF 406, last paragraph of Art. 315: "a charge E₁ at I". The image charge is E₂, but the
  page prints E₁.
- PDF 407: "equal and opposite to the course at S". "source" is meant, but the page prints
  "course".
- PDF 408, (12): E″ = 2k₃/(k₂+k₁) E′. The denominator should be k₃+k₂ by analogy with (11),
  but the page prints k₂+k₁.
- PDF 403: "Let A₃ be the coefficient of one these". The word "of" is missing on the page.
- PDF 410: "give the values of u′, v′ and z′". The lower-case italic z′ (Z′ is meant) is
  printed so.
- PDF 410, first display: "u r₃ D = R₂X̄ − Q₃Ȳ + w̄q₂D" and its companion lines: transcribed
  exactly, with no bar over u and v.

## Judgments for the reviewer

- ν versus v: the normal in (14) of Art. 310 (PDF 402) and in (2) and (5) of Art. 315
  (PDF 406) has a pointed foot, so it is ν, per the conventions. In the prose
  "if ν is the normal" (PDF 402) it is the same glyph.
- κ (PDF 409, "ρ = 2πκ/(1+2πκ)" and "coefficient of magnetization is κ") is the small Greek
  kappa.
- Braced groups with one number ((3) of 310; (4), (5), (6), (7), (9), (10) of 311-313) are one
  `mrow` with `aligned` or `gathered` inside `\left. ... \right\}`, as in part1-ch12.
  Two-line equations whose number stands on the last line ((10), (11) of 310; (9), (15) of
  318) are two `mrow`s with the last one numbered, as in part2-ch10.
- The word "or" printed before (10) of Art. 310 and before "u = ..." in Art. 323: the first is
  prose before the display; the second is `\text{or}` inside the display's second line,
  where the page sets it at the left margin of the line.
- Art. 324 opens with an italic problem statement and no heading. Following the standing
  rule, it is a `problem` block (PreTeXt adds "Problem 9.x").
- The coordinate table of Art. 324 is a `tabular`. Its italic head "Potential." is `em`.
- Footnote on PDF 407: in "Pogg. Ann." only "Ann." is italic, and Quincke's "Pogg." is roman.
  Both are marked `pubtitle`, as journal titles. "1869-70" is set with an en dash.
- Fig. 23 is set to the right of the text of Art. 317, and Fig. 24 to the right of the text of
  Art. 324. Each is placed after the paragraph beside it.
- PDF 403: a speck over the k₂ in the B₃ line of (6) is ignored (a comment marks it).
- Hyphenated line ends: "elec-/trometer", "sub-/stances", "coeffi-/cients", "con-/tinuity",
  "resist-/ance", "in-/dependently", "con-/ductor", "mag-/nitude" are all joined. None of
  these words is hyphenated mid-line in the entry.

## Unreadable

Nothing.

## Renumbered divisions

None. Articles are sections with empty titles, as in the other chapters.

## Conventions to add

- Barred letters for the stratified conductor (Arts. 319-321) are written `\overline{X}`,
  `\overline{p}_1` (bar over the letter only, subscript outside), because the page draws a
  bar about the width of the letter.
