# Manifest: preliminary-measurement

Entry: chapter "On the measurement of quantities", printed pp. 1-29, PDF 39-67 (page map: PDF = printed + 38).
Begins under the part heading "Preliminary" on PDF 39 (the heading "ELECTRICITY AND MAGNETISM." and
"PRELIMINARY." belong to the book and the part, not to this entry). Ends at the foot of PDF 67; Part I
begins on PDF 68.

## 1. Front matter

None. No byline (the chapter is Maxwell's; `job.yml` lists no authors, and a chapter of a book takes none).

## 2. Divisions

Articles 1-26 are numbered "1.]" ... "26.]" in bold at the start of a paragraph, straight through the
treatise. Italic centred subheadings stand between some articles, and some stand inside an article.

Structure chosen (see Judgments):

- Each article is a `section`, `xml:id="preliminary-measurement-art-N"`, preceded by `<!-- Original: Art. N -->`.
- A subheading printed immediately before an article is that article's `title`.
- A subheading printed inside an article is a `paragraphs` with that title, holding the rest of the article.
- An article with no subheading before it has `<title/>`.

| Art. | PDF | title (subheading before it) | subheadings inside |
|---|---|---|---|
| 1 | 39 | — | |
| 2 | 39 | — | |
| 3 | 40 | The Three Fundamental Units | |
| 4 | 41 | — | |
| 5 | 41 | — | |
| 6 | 43 | Derived Units | |
| 7 | 44 | On Physical Continuity and Discontinuity | |
| 8 | 45 | Discontinuity of a Function of more than One Variable | Discontinuity of the Derivatives of a Continuous Function (PDF 45) |
| 9 | 46 | Periodic and Multiple Functions | |
| 10 | 46 | On the Relation of Physical Quantities to Directions in Space | |
| 11 | 47 | — | |
| 12 | 48 | — | |
| 13 | 49 | — | |
| 14 | 50 | — | |
| 15 | 50 | — | |
| 16 | 51 | On Line-integrals | On Potentials (PDF 52) |
| 17 | 53 | — | |
| 18 | 54 | — | Cyclosis in Surfaces and Regions (PDF 54) |
| 19 | 55 | — | |
| 20 | 56 | — | |
| 21 | 57 | On Surface-Integrals | |
| 22 | 59 | — | On Tubes and Lines of Flow (PDF 60); On Periphractic Regions (PDF 60) |
| 23 | 62 | On Right-handed and Left-handed Relations in Space | |
| 24 | 63 | — | |
| 25 | 65 | On the effect of the operator ∇ on a vector function | |
| 26 | 67 | — | |

## 3. Numbered items

Theorems (italic statements, small-capital run-in "Theorem I." etc.), class `theorem`, title the bare numeral:

| printed | PDF | id |
|---|---|---|
| Theorem I | 55 (Art. 19) | preliminary-measurement-theorem-I |
| Theorem II | 56 (Art. 20) | preliminary-measurement-theorem-II |
| Theorem III | 57 (Art. 21) | preliminary-measurement-theorem-III |
| Theorem IV | 63 (Art. 24) | preliminary-measurement-theorem-IV |

No "Proof" is printed: the arguments are plain paragraphs after each theorem.

Equations (printed labels; `number="yes"`, PreTeXt numbers them in one run through the chapter):

| printed | PDF | Art. | id |
|---|---|---|---|
| (1)-(4) | 53 | 17 | preliminary-measurement-eq-17-1 ... -17-4 |
| (1) | 57 | 21 | preliminary-measurement-eq-21-1 |
| (2)-(6) | 58 | 21 | -eq-21-2 ... -eq-21-6 |
| (7)-(10) | 59 | 21 | -eq-21-7 ... -eq-21-10 |
| (11)-(13) | 59 | 22 | -eq-22-11 ... -eq-22-13 |
| (14)-(16) | 60 | 22 | -eq-22-14 ... -eq-22-16 |
| (1) | 63 | 24 | -eq-24-1 |
| (2)-(8) | 64 | 24 | -eq-24-2 ... -eq-24-8 |
| (9)-(11) | 65 | 24 | -eq-24-9 ... -eq-24-11 |
| (III), (IV) | 66 | 25 | hand labels `\tag{III}`, `\tag{IV}` (they name Theorems III and IV, not a place in the run) |

Figures (no printed caption beyond the label):

| printed | PDF | id | asset |
|---|---|---|---|
| Fig. 1 | 66 | preliminary-measurement-figure-1 | preliminary-measurement-figure-1 |
| Fig. 2 | 66 | preliminary-measurement-figure-2 | preliminary-measurement-figure-2 |
| Fig. 3 | 67 | preliminary-measurement-figure-3 | preliminary-measurement-figure-3 |

Footnotes: marked *, †, ‡ per page; 17 in all (PDF 40, 42 ×2, 52 ×3, 54, 57 ×2, 62, 65 ×2, 67 ×2).
Ids `preliminary-measurement-fn-N` are not needed (no page reference points at one).

## 4. Numbering

The book's publication file (parts count as a level; divisions level 3). Articles become sections
numbered by PreTeXt within the chapter; the printed article number is in each `Original` comment.

## 5. Macros and notation

No macros added. Forms used:

- Vectors in Fraktur: `\mathfrak{A}`, `\mathfrak{B}`, `\mathfrak{F}`.
- Derivatives with upright-sense italic d as printed: `\frac{dX}{dx}`.
- Double and triple integrals as `\iint`, `\iiint` (survey note).
- Hamilton's operator `\nabla`; scalar and vector parts `S`, `V` (italic capitals, as printed); `S.\sigma`.
- φ printed in the open form: `\phi`. ε printed lunate: `\epsilon` (survey: the book has no ∈).
- Volume element printed with Greek final sigma: `d\varsigma` (PDF 66).
- Dimensions: `[L]`, `[LT^{-1}]`, `[ML^2T^{-2}]`.
- `\&c.` in formulae.
- `\tfrac{1}{2}`, `\tfrac{1}{10}` for the small fractions.

## 6. Bibliography

None; references are in footnotes, kept as printed with `pubtitle` for italic titles and `sq` for quoted
article titles.

## 7. Figures

Three small arrow diagrams set beside the text (PDF 66, 67). Cropped by hand with `./scan crop`
(boxes in points): Fig. 1 `66 38 353 80 78`, Fig. 2 `66 38 477 52 46`, Fig. 3 `67 242 71 59 50`.

## 8. Render risks

`\mathfrak`, `\varsigma`, `\iiint`, `\tag{III}` inside a multi-line display.

## 9. Unreadable

Nothing.

## 10. What looks wrong in the original

- PDF 54, footnote: "Raümlicher" (umlaut on the u), as printed.
- PDF 44: the ultimate numerator is given as u₁′ − u₁ for the fraction (u₂ − u₀)/(x₂ − x₀), as printed.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1873).
