# Notes: part1-ch10, Chapter X, Confocal quadric surfaces

Printed pages 181-190, PDF 221-230. Skill pdf-to-pretext 21ef988. Model claude-opus-5-5.

## What was done

- Pass 1: read the OCR text (`./scan pagetext 221 230`) and every page image; manifest in
  `manifest.md`. The entry runs from the chapter heading at the head of PDF 221 to the foot
  of PDF 230; Chapter XI starts on PDF 231.
- Pass 2: `source/entries/part1-ch10.ptx`. Prose from the OCR checked against the images.
  All mathematics read from the page image and from zooms at 300 dpi (480-600 dpi for the
  a/α and v/ν questions) in `zoom/`. Arts. 147-154 are sections `part1-ch10-art-N` with an
  empty title unless an italic subheading is printed just before the article (150
  Particular Solutions, 151 Particular Cases, 153 Cylindric Surfaces, 154 Confocal
  Paraboloids). The subheadings inside Art. 150 (The Hyperboloids of Two Sheets, The
  Hyperboloids of One Sheet, Limiting Forms, The Ellipsoids) are titled `paragraphs`. This
  follows the finished Preliminary entry.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Counts

- Equations (1)-(54): all present with `number="yes"`, ids `part1-ch10-eq-1` ... `-54`.
  PreTeXt numbers them in the chapter's run, so their numbers follow the printed ones,
  with the chapter prefix.
  For the displays of three lines with one bracketed number ((7), (50), (51), (52), (53),
  (54)), the number sits on the middle `mrow`, where the page prints it. The brace is not
  reproduced. (10) has two lines, numbered on the second. (12), (13), (14) are three
  numbered lines in one display.
- Unnumbered displays: 1 on PDF 221, 4 on PDF 223, 1 (four lines) on PDF 227.
- Displays per page, from the scan and from the file: 221: 5, 222: 6, 223: 9 (in 7 `md`), 224: 3,
  225: 6, 226: 7, 227: 6, 228: 9, 229: 4, 230: 5.
- No figures, tables, theorem-like blocks or bibliography. One footnote.

## Judgments for the reviewer

1. **Title footnote** (PDF 221): the * on "CONFOCAL QUADRIC SURFACES" is attached after
   "Let the general equation of a confocal system", the first words of Art. 147, because
   PreTeXt allows no footnote in a title. A comment records the move.
2. **α against a** (settled by glyph shape, as the conventions require): α (round bowl, no
   stem) for the coordinates α, β, γ and their suffixed forms throughout (zoomed PDF 222,
   225, 230). Italic a (hooked top, stem) for the semi-axis a in (1)-(6) and "a = 0", for
   "x = a" and a/λ₁ in (23) (PDF 225, 487 dpi), and for the prefactor a in (53) (PDF 230,
   600 dpi). In (53) the a is never defined in the chapter. It is clearly a Latin a beside
   the α of the exponents, so it is kept as printed.
3. **ν** (PDF 229-230): the third paraboloid parameter is ν: it has a pointed foot and pairs
   with λ, μ.
4. **Hyperbolic functions** are printed as upright cos/sin/tan/sec/cot/cosec followed by a
   separate italic h, "cos h β". Written `\cos h\,\beta` and so on, which matches the
   printed form. They are not changed to `\cosh`: the author introduces these names
   himself on PDF 227.
5. **Squared derivatives in (4)** (PDF 221) are printed with a vinculum over the fraction
   and a vertical bar at its right, with the 2 as a superscript. Written
   `\left.\overline{\frac{ds_1}{d\lambda_1}}\right|^2`.
6. **F₍ₖ₎** (PDF 225, limiting forms (1) and (3)): printed with the (k) as a subscript.
   Kept as `F_{(k)}`. Everywhere else it is printed F(k).
7. Words printed on a display's line ("then" (8), "or" (20), "Hence we find" (21), "and its
   charge is" (31), "becomes" (41), "the axis of x, and" (53)) are kept in the sentence,
   before the display.
8. Equation references "(24)", "(25)" (PDF 226) are `xref`s to the equations, so PreTeXt
   prints its own chapter-prefixed number.
9. Line-end hyphens follow the entry's own spelling: "co-/ordinates" (PDF 229) becomes
   "coordinates", which the entry prints whole on PDF 223 and 229. "surface-integral",
   "surface-density", "volume-density" and "semi-axes" are hyphenated mid-line and keep
   their hyphens.
10. φ is printed in its looped form. Written `\phi`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 223: "Similarly the surface-integrals for the other two pairs of forces will be".
  Faces is meant; the page prints "forces" (zoom `p223-top`).
- PDF 228, eq. (45): γ = log((A+√(A²−B²))/(2B)). With A = c cot h γ and B = c cosec h γ,
  log((A+√(A²−B²))/B) = γ, so the 2 looks wrong. The page prints 2B (zoom `p228-eq45`).
- The errata leaf (PDF 36) corrects this chapter at p. 185 eq. (24), p. 186 l. 5 from bottom
  ("on either side of the elliptic plate"), p. 186 eq. (30) (2π to 4π) and p. 188 eq. (38).
  Following the survey, none of these is applied.

## Faint marks (not questions)

- PDF 225 (23): a speck above α₁ in the denominator, ignored.
- PDF 230 (52): a speck between "2" and "(c−b)" in the third line, ignored.

## Cross-references to other entries

- `Art. 77<!-- XREF: part1-ch2, Art. 77 -->` (PDF 223). Art. 77 is in Chapter II (Arts. 63-83).
- `Fig. X<!-- XREF: plates, Fig. X -->` (PDF 229), the plate at the end of the volume.

## Renumbered divisions

Arts. 147-154 are sections, which PreTeXt numbers within the chapter. The printed article
number is in each section's `Original` comment.

| printed | xml:id |
|---|---|
| Art. 147 | part1-ch10-art-147 |
| Art. 148 | part1-ch10-art-148 |
| Art. 149 | part1-ch10-art-149 |
| Art. 150 | part1-ch10-art-150 |
| Art. 151 | part1-ch10-art-151 |
| Art. 152 | part1-ch10-art-152 |
| Art. 153 | part1-ch10-art-153 |
| Art. 154 | part1-ch10-art-154 |

## Conventions to add

- Hyperbolic functions printed "cos h β" (separate italic h): `\cos h\,\beta`, `\sec h\,\beta`,
  `\operatorname{cosec} h\,\gamma`, and so on.
- cosec: `\operatorname{cosec}` (no macro was added to `main.ptx`).
- The square of a fraction printed with an overbar and a right-hand bar (Maxwell's
  vinculum notation): `\left.\overline{\frac{a}{b}}\right|^2`.
- A display of several lines with one number set against a brace: one `mrow` for each
  line, the number on the middle `mrow` (`number="yes"`) carrying the equation's id. The
  brace is dropped. (An `md` that holds `mrow`s may not have an `xml:id`.)

## Nothing unreadable.
