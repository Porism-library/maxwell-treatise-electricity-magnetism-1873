# Notes: part1-ch5, Chapter V, Mechanical action between electrified bodies

Printed pp. 119-134, PDF 157-172, Arts. 103-111. The chapter fills its pages exactly: it
opens at the top of PDF 157 and ends at the foot of PDF 172 (Chapter VI begins on PDF 173).

## What was done

- Pass 1: read every page image with the OCR text; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/part1-ch5.ptx`. Prose from the OCR, checked line by line
  against the page images; all mathematics from the images, zoomed (300 dpi, 600 dpi for
  the pencilled places). Followed the pilot chapter (preliminary-measurement): each article
  is a `section` with an empty title, an `Original: Art. N` comment, a subheading printed
  before an article is its title, a subheading inside an article is a titled `paragraphs`,
  equation ids `part1-ch5-eq-<article>-<n>`, references to equations by
  `xref text="custom"` with the printed label.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Displays counted per page against the scan (159: 1, 160: 1, 162: 3, 163: 8, 165: 2, 166: 3,
  167: 5, 168: 7, 172: 1, plus numbered (1)-(2) on 157 and (3)-(5) on 158): the file has
  the same number.
- No macros added. No figures in this chapter.

## Looks wrong in the original (kept as printed)

The volume's errata leaf (PDF 35) corrects all of these. A reader's pencil marks the same
places on the pages. The print beneath the pencil is transcribed, with a comment at each
place:

- PDF 162 (p. 124), last line: `e_1 + e_1 = 0`. The second subscript is a printed 1
  (zoomed at 600 dpi under a pencil "2"); the errata read e_1 + e_2.
- PDF 163 (p. 125), lines 3-4: "The potential within the surface S_1 … and without the
  surface S_2". The words are circled in pencil, and the errata transpose them.
- PDF 163, line 16: "the derivatives of ν are to be taken". A small italic ν lies under
  the pencil V (600 dpi); the errata read V.
- PDF 163, line 18: "direction-cosines of V, the normal". The V is struck through in
  pencil; the errata read v (i.e. ν).
- PDF 166 (p. 128), lines 11, 10, 8 from the bottom: "l dy dx", "p l dy dx", "p l dy dx".
  The x is printed (400 dpi), with a pencil "z" in the margin; the errata read dz.

## Judgments for the reviewer

- **Footnote with no mark (PDF 159).** The Thomson footnote ("See Sir W. Thomson 'On the
  Attractions …'") has no mark anywhere in the text of p. 121; the whole page was zoomed. I
  attached it to "we may prove the following theorem", where Art. 104 opens (the theorem
  it plainly concerns), and recorded the fact in a comment.
- **Theorems without headings.** The two statements introduced as "the following
  theorem" (Art. 103, PDF 157-158; Art. 104, PDF 159) are set in roman type with no
  heading. They are `theorem` blocks without titles, per the standing rule, so PreTeXt
  adds "Theorem 5.x". The arguments after them are plain paragraphs, not `proof`s,
  because no "Proof" is printed.
- **Faraday's quotation (PDF 169).** It is printed as two ordinary paragraphs. Each
  opens with a single quotation mark, and only the second closes with one. I set it as a
  `blockquote` of two `p`s without `sq`, since a quotation across paragraphs cannot be
  one `sq`. The change is typographic.
- **Run-in heads in Art. 111** ("I. Electric Displacement.", "II. Superficial
  Electrification of the Particles of the Dielectric.", PDF 170-171) are roman type, not
  italic. They are kept as words of their paragraphs.
- **Subheading inside Art. 108** ("To determine the conditions of equilibrium of the
  element dxdydz.", PDF 167, italic) is a titled `paragraphs` that runs to the end of
  the article, as the pilot does with such subheadings.
- **ν for the normal** (PDF 162, 163): the pointed foot is clear at 600 dpi, so it is ν
  throughout ("dS dν", "dx = l dν", …), as the conventions say.
- **Words beside displays.** "Similarly" beside the middle line of (1) (PDF 166) and of
  (10) (PDF 168) is kept inside that row as `\text{Similarly}`. "Hence", "But",
  "therefore" and "then", printed at the left margin of a display line, go in the prose
  just before the display.
- **The squared-derivative notation** on PDF 163 is an overbar over dV/dx, a vertical
  rule and an exponent 2. It is written `\left.\overline{\frac{dV}{dx}}\right|^2`.
- **The component list** on PDF 166 ("p_xx dy dz in the direction of x, / p_xy dy dz . .
  . . . . . y, and / …") is an aligned display, with the leader dots as spaced periods.
- **Equations (3) and (4), PDF 167**, are printed on consecutive lines. They are one
  display of two numbered rows.
- **Equation numbering** restarts at (1) in Art. 108, as printed. PreTeXt numbers the
  chapter straight through (5.1-5.15); the printed labels are in the `Original` comments.

## References to other entries

- Art. 79 (PDF 159): `<!-- XREF: part1-ch2, Art. 79 -->`
- Art. 77 (PDF 168, 171): `<!-- XREF: part1-ch2, Art. 77 -->`
- Art. 75 (PDF 171): `<!-- XREF: part1-ch2, Art. 75 -->`
- Art. 98 (PDF 170): `<!-- XREF: part1-ch4, Art. 98 -->`
- Faraday's *Experimental Researches* (1224), (1297): outside the book, left as text.

## Renumbered divisions

None. The articles are sections with empty titles, as in the pilot chapter.

## Conventions to add

- The square of a derivative, printed as an overbar with a vertical rule and exponent
  (PDF 163): `\left.\overline{\frac{dV}{dx}}\right|^2`.
- A quotation printed across several paragraphs, each opening with a quotation mark:
  a `blockquote` without `q`/`sq` (PDF 169).
- A footnote printed with no mark in the text: attach it at the most likely place, with
  a comment (PDF 159).

## Faint marks (no question for a person)

None beyond the reader's pencil marks listed above. They are not transcribed.
