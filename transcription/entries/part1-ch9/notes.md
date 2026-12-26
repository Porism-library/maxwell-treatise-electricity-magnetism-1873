# Notes: part1-ch9, Chapter IX, Spherical harmonics (PDF 197–220)

## What was done

- **Pass 1.** Read every page image with the OCR text beside it, and wrote `manifest.md`: 19 articles (Arts. 128–146), 6 subheadings, 81 numbered equations, 2 unnumbered theorems and 1 footnote.
- **Pass 2.** Wrote `source/entries/part1-ch9.ptx`.
  - The prose comes from the OCR, checked against the page images.
  - Every display was read from zooms at 230–600 dpi.
  - Structure follows `preliminary-measurement.ptx`. Each article is a `section` with an `Original: Art. N` comment. A subheading printed before an article is its `title`; the one printed inside Art. 146 is a titled `paragraphs`.
  - There is a page comment at the head of every printed page, 157–180.
- **Pass 3.** `./scan validate` is clean, and every reference has its target.
- **Display count.** I counted the displays page by page against the scan (for example PDF 198: 8; PDF 201: 9; PDF 204: 8), and every page matches.
- **Macros.** No macros were added to `main.ptx`.

## References outside the entry

- Figs. V, VI, VII, VIII, IX and "Figures VI to IX" (PDF 215) are plates in the entry `plates`, which is not yet transcribed. They are written as printed, each followed by `<!-- XREF: plates, Fig. N -->`.
- "Art. 132" (PDF 211, 214) is an `xref` with `text="custom"` to `part1-ch9-art-132`.
- Every equation reference ("equation (57)" and the like) is an `xref` to its `mrow`.

## Renumbered divisions

None. The articles are sections, and PreTeXt numbers them 9.1–9.19 in place of the printed 128–146. Every entry in the book does this, following the model entry, and the printed number is kept in each `Original` comment.

## What looks wrong in the original (kept as printed; each one checked on a zoom)

1. **PDF 199, second line of the display before (9).** The print has `F(x, y, z)`, a capital F, where the argument has f. A reader has written "f" under it in pencil.
2. **PDF 203.** `\lambda_{i-s+1}`: the suffix is an italic s, not σ (zoomed at 487 dpi, beside σ in `\lambda_{i-\sigma}` on the line above). The sense wants σ.
3. **PDF 204, eq. (30).** "the coefficient of μ_i is unity": μ is printed with a subscript i, where the sense wants μ^i.
4. **PDF 204, eq. (34).** The print has `(-1)^{i-s}`, `\underline{|2s}`, `2^{2s}` and `\underline{|s}`: italic s where σ is meant (compare (37)).
5. **PDF 210.** The display before (56) begins `r_jY_j`, with a subscript j, where (56) has `r^jY_j`.
6. **PDF 213.** The second display has the factor `(r_iY_i^{(\sigma)})`, with a subscript i on r. In the text line above it, "r^i Y_i^σ" is printed without brackets round σ, while the display has `Y_i^{(\sigma)}`. Both kept.
7. **PDF 219, eq. (75), third line.** The last term is `B_j a^{-j+1} Y_j` (no brackets), against `a^{-(j+1)}` everywhere else.
8. **PDF 218, eq. (70).** "&c" is printed without its full stop.
9. **The suffix of A (PDF 201–202).** It is printed with a raised point in (17), (18), (24), (25), in the text "A_{i.s}" (PDF 202) and in A_{i+1.s}. It is printed with a comma in (19)–(22) and (26). Kept as each place prints it (`A_{i.s}` / `A_{i,s}`). A reviewer may prefer one form, as typography.

## Faint or broken marks (sensible reading kept, with a comment in the source)

- **PDF 204, last denominator of the first line of (30).** Printed "2 . 2 , 4 . 4", with a comma-like mark in the middle. Written `2.2.4.4`.
- **PDF 205.** In `2(2i+1)` in the expansion of d²H_i/dx², a speck partly covers the +.
- **PDF 216.** In "a body of finite size", the f of "of" at the line end is broken (its top is missing). Read as "of".

## Judgments for the reviewer

- **The function symbol in (36)–(42), (68) and Art. 145.** It is a script theta-like glyph (Thomson and Tait's function), written `\vartheta` (PDF 204, zoomed at 600 dpi). It is listed under "Conventions to add" below.
- **Eq. (41), (42) (PDF 205).** `\vartheta_i^1` is printed with a bare superscript 1, not (1). Kept.
- **The two statements marked as `theorem`.**
  - PDF 216, introduced by "This theorem may be thus expressed."
  - PDF 217, introduced by "Hence the following theorem :".
  - Both are printed as plain roman paragraphs with no heading. Following the standing rule, they are `theorem` blocks, so PreTeXt will add a heading the original does not print.
- **Eq. (72) (PDF 218).** The display has a row of dashes "- - - - -" between B_1 and B_i. It is written as `\text{- - - - -}` on a line of its own. The number (72) is on the middle line, B_1, as printed.
- **"&c." in formulae.** Written `\&c.`, as in the survey's notation and the model entry.
- **The fraction 1/r in the prose of PDF 202 and 204, and π/σ, π/2σ, 2π/n on PDF 203, 204, 215, 217.** These are set in the text line and are written inline as `\dfrac`.
- **Eq. (29) on PDF 203.** Its two lines are separated from (28) and written as a second `md`, as printed (the first line runs into the left margin).
- **Pencil marks on PDF 199.** A reader's marks next to F and to M_2 in (12) are ignored.

## Conventions to add

- The script theta of Thomson and Tait (𝔍-like, PDF 204–205, 214, 217) is written `\vartheta`, with its index as `\vartheta_i^{(\sigma)}`.
- "&c." inside formulae is `\&c.`, as the survey already notes. It should be added to the conventions file.
