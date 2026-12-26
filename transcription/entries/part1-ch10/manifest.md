# Manifest: part1-ch10, Chapter X, Confocal quadric surfaces

Printed pages 181-190, PDF pages 221-230. The chapter begins at the head of PDF 221 (the
heading "CHAPTER X." and the title "CONFOCAL QUADRIC SURFACES*") and ends at the foot of
PDF 230. Chapter XI begins on PDF 231.

## 1. Front matter

- Heading: "CHAPTER X." and the title "CONFOCAL QUADRIC SURFACES." No byline (a chapter).
- The title carries a footnote (*): "This investigation is chiefly borrowed from a very
  interesting work,—*Leçons sur les Fonctions Inverses des Transcendantes et les Surfaces
  Isothermes*. Par G. Lamé. Paris, 1857." (PDF 221). PreTeXt allows no footnote in a title,
  so it is attached to the first words of Art. 147.

## 2. Divisions

Arts. 147-154, each a `section` with the id `part1-ch10-art-N`. An italic subheading printed just
before an article becomes that article's title; one printed inside an article becomes a
titled `paragraphs` (as in the finished Preliminary entry).

| Art. | PDF | title | subheadings inside |
|---|---|---|---|
| 147 | 221 | (none) | |
| 148 | 222 | (none) | |
| 149 | 223 | (none) | |
| 150 | 224 | Particular Solutions | The Hyperboloids of Two Sheets (224); The Hyperboloids of One Sheet (225); Limiting Forms (226); The Ellipsoids (226) |
| 151 | 227 | Particular Cases | |
| 152 | 228 | (none; run-in italic "Second Case.") | |
| 153 | 229 | Cylindric Surfaces | |
| 154 | 229 | Confocal Paraboloids | |

## 3. Numbered items

Equations (1)-(54), numbered straight through the chapter. All get `number="yes"` (PreTeXt
numbers them X.1-X.54 in the chapter's run, chapter-prefixed). Ids `part1-ch10-eq-N`.
Multi-line displays with one bracketed number ((7), (50)-(54)) have the number on the middle
`mrow`, where the page prints it; (10) is two lines numbered on the second; (12)-(14) are
three numbered lines in one display.

| eq | PDF | eq | PDF | eq | PDF |
|---|---|---|---|---|---|
| 1-4 | 221 | 5-10 | 222 | 11-15 | 223 |
| 16-18 | 224 | 19-24 | 225 | 25-31 | 226 |
| 32-36 | 227 | 37-45 | 228 | 46-49 | 229 |
| 50-54 | 230 | | | | |

Unnumbered displays: PDF 221 (the list a, λ1, b, λ2, c, λ3); PDF 223 (four: the
surface-integral of face α+dα, their difference, the other two pairs, the volume element);
PDF 227 (the four lines of hyperbolic names).

No figures, tables or theorem-like blocks in the chapter.

## 4. Numbering

The book's own publication file (equations level 2). Nothing to set here.

## 5. Macros and notation

- No macros added. `\operatorname{cosec}` is written inline.
- Hyperbolic functions are printed with a separate italic h: "cos h β", "sec h β",
  "tan h α", "cot h γ", "cosec h γ" (upright cos, italic h). Written `\cos h\,\beta` etc.
- The square of a derivative is printed with a vinculum over the fraction and a bar at its
  right, superscript 2 (eq. 4): written `\left.\overline{\frac{ds_1}{d\lambda_1}}\right|^2`.
- λ₁² is printed with the 2 after the suffix: written `\lambda_1^2`.
- F(k) is printed F₍ₖ₎ (subscript in brackets) in the limiting forms on PDF 225:
  `F_{(k)}`, as printed. Elsewhere F(k), F(k′), Fk′, F(kθ).
- d is italic (no ∂), as the survey says.
- α vs a: the coordinates α, β, γ are α (round bowl, no stem, at 300-600 dpi on PDF 222,
  225, 230); a is italic a in eqs. (1)-(6) (the semi-axis put = 0), in "x = a" and a/λ₁
  (PDF 225) and the prefactor a in (53) (PDF 230).
- ν (not v) for the third paraboloid parameter on PDF 229-230 (pointed foot; with λ, μ).

## 6. Bibliography

None (the footnote cites Lamé in running text; `pubtitle`).

## 7. Figures

None in the entry. "Fig. X, at the end of this volume" (PDF 229) is a plate in the entry
`plates`; written as printed with an XREF comment.

## 8. Render risks

`\operatorname`, `\overline` with `\left.\right|`: standard in MathJax and LaTeX.

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original (kept as printed)

- PDF 223: "the other two pairs of forces" (faces is meant); the page prints "forces".
- PDF 228, eq. (45): the denominator is printed 2B; from A = c coth γ, B = c cosech γ the
  logarithm of (A+√(A²−B²))/B gives γ. Kept as printed.
- The errata leaf (PDF 36) corrects p. 185 eq. (24), p. 186 l. 5 from bottom and eq. (30)
  (2π for 4π), p. 188 eq. (38). Not applied.

## 11. Judgments

- Title footnote moved to the first words of Art. 147.
- Subheadings as titles / paragraphs (above).
- Words on a display line ("then", "or", "Hence we find", "and its charge is") are kept in the
  sentence before the display.
- References "(24)", "(25)" are `xref`s to the equations (PreTeXt prints its own number).
