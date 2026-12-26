# Notes: part1-ch12

Entry: Chapter XII. "Theory of conjugate functions in two dimensions" (Arts. 182-206), printed pp. 226-253, PDF 266-293.
File: `source/entries/part1-ch12.ptx`. Manifest: `manifest.md` in this folder. Zooms: `zoom/`.

## What was done

- Pass 1: read the OCR text of PDF 266-293 and every page image; wrote `manifest.md`.
- Pass 2: wrote the whole entry, from the heading "CHAPTER XII." at the top of PDF 266 to the end of Art. 206 (eq. (25))
  on PDF 293; the rest of PDF 293 is blank and chapter XIII begins on PDF 294. The prose comes from the OCR, read against the
  page images; every display, every inline formula of any density, and every doubtful letter was read on zooms at
  300-600 dpi. Each printed page start has a comment `<!-- page N (PDF N+40) -->`.
- Fig. 17 (PDF 273) cropped with `./scan crop 273 195 221 120 73 17` (`assets/part1-ch12-figure-17.pdf/.svg`), checked
  (whole drawing with its labels O, Q, Q′, A, A′, P, P′; the printed label "Fig. 17." left out), given a written
  description and an empty caption, width 38% as on the page. Not redrawn.
- Pass 3: `./scan validate`: clean, every reference has its target. (A first run warned about two typed degree signs;
  they are now `<degree/>`.)
- Display count checked page by page against the scan (every displayed line is a display row; no displayed formula is
  set inline).
- No macros added.

## Structure (judgments for the reviewer)

- Articles are `section`s `part1-ch12-art-N` with `<!-- Original: Art. N -->`, as in the earlier entries. A subheading
  printed above an article is its title ("Definition of Conjugate Functions", "Additional Theorems on Conjugate
  Functions", "Theory of Thomson's Guard-ring", "Method of Approximation", and the eight "EXAMPLE I.—..." headings);
  one printed inside an article is a titled `paragraphs` ("Graphic Representation of a Function which is the Sum of Two
  Given Functions" in Art. 184; "Inversion in Two Dimensions" in Art. 188; "Correction for the Thickness of the
  Plate" and "Density near the Edge" in Art. 196).
- Example headings are written "Example I<mdash/>Inversion" (small capitals in ordinary case, the printed full stop
  before the dash dropped as PreTeXt supplies title punctuation). The plate references in the headings of Examples V,
  VI, VII, VIII ("Fig. X" etc.) are kept in the titles.
- Footnote on the heading of Example III (PDF 274, "Crelle's *Journal*, 1861"): hung on the article's first words
  ("Now let α and β"), with a comment.
- Theorems I-V: `theorem` with the bare numeral as title, ids `part1-ch12-theorem-I` ... `-V`. Their "For ..." arguments
  are plain paragraphs (no "Proof" printed).
- The roman first sentence of Art. 183, under the subheading "Definition of Conjugate Functions", is marked up as a
  `definition` (PreTeXt adds a heading and number). A reviewer may prefer a plain paragraph, since it is set in roman,
  not italic.
- Equations: three printed runs ((1)-(16), (1)-(40), (1)-(25)). Each printed number is a `number="yes"` row, id
  `part1-ch12-eq-ART-N` (ART = the article where it is printed), `<!-- Original: (N) -->`; references are `xref
  text="custom"` with the printed label, as in the preliminary entry. PreTeXt's own numbers (chapter-prefixed, running
  straight through) differ from the printed ones. Braced groups (5) and (7) of Art. 188 are one row each
  (`\left.\begin{gathered}...\end{gathered}\right\}`).
- "(1)" and "(2)" opening Arts. 195 and 197 are words of the text (the two cases), not equation labels.

## References

- Inside the entry: "Art. 190", "Art. 193", and equations (1), (5), (11) of the first run, (6)-(11) of the third run:
  `xref`s.
- "Art. 55" (PDF 277) → `xref` to `part1-ch1-art-55` (exists). "Chapter X" (PDF 278) → `xref` to `part1-ch10`.
  "Chap. III" (PDF 275) → `xref` to `part1-ch3`, with "Theorem II<!-- XREF: part1-ch3, Theorem II -->".
  "Art. 88" (PDF 290) → `<!-- XREF: part1-ch3, Art. 88 -->` (part1-ch3 not yet transcribed).
- Figs. X, XI, XII, XIII (plates) → `<!-- XREF: plates, Fig. X -->` etc.; the `plates` entry is a placeholder.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Arts. 182-206 | sections 1-25 of this chapter (with PreTeXt's prefixes) | part1-ch12-art-182 ... part1-ch12-art-206 |

## Letters that could be Latin or Greek (settled by shape, zoomed)

Following conventions.md (italic a: hook at top left and a stem; α: round bowl, no stem, short tail):

- α: the conjugate functions α, β throughout (PDF 267-275); the inclination of the faces α (PDF 276-277); the breadth
  of the strip in (14), (18) and "the strip α" (PDF 280-281), "nα" (PDF 284), α′ in (28)-(30), (39)-(40) and Art. 201
  (PDF 283, 286); the quantity of (11) of the third run and wherever it is used after (PDF 290-293: (12), (13), (23), the
  distance on PDF 293, the left sides of (24) and the display on PDF 291).
- Latin a: the radius in Art. 191 (PDF 276); a in (11), (12) of the second run and "x′ = a" (PDF 279-282); (23), (25)
  (PDF 282-283); "at a distance a" in Art. 201 (PDF 285); a in Art. 202 (PDF 287-288); the spacing a of the wires
  (PDF 288-293).
- Borderline, a reviewer may check: (14) on PDF 280 (read α; the letter is round with no visible hook) and "na" on
  PDF 284 (read α, heavy print). These follow the sense too (the breadth of the strip is α in (18)).
- ε (lunate epsilon) as the base of the exponentials in (16) of Art. 206 (PDF 291), where elsewhere e is used: kept as
  printed, `\epsilon`.

## Looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 268: "or x + x″ and y′ + y″ are conjugate": the first x has no prime (a gap where it may have dropped out).
- PDF 271: in the "Adding" display, the second coefficient is printed dV/dy′² (no index 2 on d).
- PDF 273: "ρ′ and ρ′ volume densities" (both primed).
- PDF 274: (11) has e^{−ρ⁰} (the 0 raised), against ρ₀ elsewhere in the same formula.
- PDF 277: after (1), "x and y will be conjugate functions" without the suffixes 1.
- PDF 281: (20) has e^{x/b} in the numerator without the prime of 2x′/b in the denominator.
- PDF 284: "from x′ = −∞ to x = +∞" (second x without prime).
- PDF 285: "at a distance a" for the distance that PDF 286 calls A.
- PDF 293: the distance formula has "β₁β₂" (Greek) where b₁b₂ might be expected.
- PDF 278: "x′ and y′ will be also conjugate functions of φ and ψ" (of x and y might be expected); (7) has nπ where the
  text has n′: as printed.

## Typographic choices

- The old square of a derivative (a bar over the fraction, a vertical stroke and the exponent at its right) is written
  `\left(\frac{d\alpha}{dx}\right)^2` (PDF 267, 271, 272); b² − AA′² with the bar over AA′ (PDF 273) as `(AA')^2`.
- (29) on PDF 283: LB over "4πA." beside α′ over "A+α′", the denominators joined by a point: written as a product of
  two fractions.
- Small fractions set in text (⅖, ½, ⅓π etc.) are `\frac`/`\tfrac`; "the 1/n th part" is `\frac{1}{n}`th.
- "&c." in formulae is `\&c.` (survey's rule).
- Display alignment and line breaks follow the page where it is simple; the column alignment of (5) on PDF 278 and
  (5) on PDF 272 is by spacing only.

## Hyphenation at line ends

Joined following the entry's own spellings: co-/ordinates → coordinates (PDF 275, as "coordinates" PDF 267), co-/efficients
→ coefficients (PDF 292), equi-/potential → equipotential, every-/where, determ-/ined, gene-/rating, dia-/meter,
hypo-/thesis, in-/definitely. Kept hyphenated where the entry prints the compound mid-line: surface-density,
re-entrant, non-conducting, Guard-ring, guard-plate, half-unit, line-integral, right-hand.

## Conventions to add

1. **Squares of derivatives printed with a vinculum and stroke** (\overline{dα/dx}|²): write
   `\left(\frac{d\alpha}{dx}\right)^2`; a squared segment with a vinculum (\overline{AA'}|²) as `(AA')^2`.
2. **Equation runs that restart inside a chapter**: id `ENTRY-eq-ART-N` with ART the article where the equation is
   printed, `number="yes"`, printed label in an Original comment, references `xref text="custom"` (as preliminary did).
3. **"Example N.—Subject." headings above articles**: the article's title, "Example N<mdash/>Subject".
4. **Braced groups with one number**: one row, `\left.\begin{gathered}...\\...\end{gathered}\right\}`.
