# Notes: part2-ch12, Chapter XII. On the electric resistance of substances

Printed pages 415-425 (PDF 455-465), Arts. 359-370. PDF 466 is blank; "Plates" begins on PDF 467.

## What was done

- Pass 1: read the OCR text (`./scan pagetext 455 466`) and every page image. Manifest in `manifest.md`.
- Pass 2: wrote `source/entries/part2-ch12.ptx`, from "CHAPTER XII." to the end of Art. 370 and its
  footnote on PDF 465. The prose comes from the OCR, checked against the page images sentence by sentence.
  The mathematics, the tables, the italics and the footnotes were read on zooms (300-600 dpi). Each printed
  page start has a `<!-- page N (PDF M) -->` comment, inside the paragraph where the page turns mid-sentence.
- Structure as in the sibling entries: each article is a `section` `part2-ch12-art-N` with an
  `<!-- Original: Art. N -->` comment. The three italic subheadings are printed just above Arts. 360, 363 and
  366, so they are those articles' titles (without the final full stop): "On the Electric Resistance of
  Metals", "On the Electric Resistance of Electrolytes", "On the Electrical Resistance of Dielectrics"
  ("Electrical" in the last one, as printed).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays: PDF 456: 2 (the formula r = αT^½ + βT + γ, and the three lines Platinum, Copper, Iron as one `md`
  of three `mrow`s); PDF 458: 4; PDF 459: 1; PDF 463: 1; PDF 464: 1. No other page has one. The file has 9 `md`s.
  None is numbered in the original. `s = C/λ` (PDF 457) is set in the line, so it is inline.
- Five unnumbered tables, as bare `tabular`s in their articles (PDF 458, 460, 461, 463, 464). There are
  no figures, and no macros were added.

## OCR errors corrected (read on the image)

"Vinally" → "Finally" (PDF 459); "where x is the number of points" → "where n" (PDF 458); "Trom" → "Iron"
(PDF 456); "a, B, y" → "α, β, γ"; "Riihlmann" → "Rühlmann"; "Konigl. Sachs." → "Königl. Sächs."; "cxxxyiii" →
"cxxxviii"; "Tame:" → "Temp."; "teal”," → "1.317" (PDF 461); the fractions "4 to -;" → "½ to 1/74", "zagoua" →
"1/429000" (PDF 460, zoomed at 600 dpi); "6x10"" → "6 × 10^13"; "i... 490" → "15°C"; the chemical formulae and
every formula on PDF 456, 458, 459, 463, 464 were read from zooms. Stray marks the OCR read as "." or ":"
(after "without", "the", "Art. 271", "centimetre in", and a mark in the running head) are specks.

## Cross-references

- "See Art. 361" (PDF 459): `xref` to `part2-ch12-art-361`.
- Art. 271 (PDF 462 and 464): in part2-ch5 (Arts. 264-272), written `Art. 271<!-- XREF: part2-ch5, Art. 271 -->`.
- Art. 57 (PDF 464, 465) and Art. 48 (PDF 465): in part1-ch1 (Arts. 27-62), written with
  `<!-- XREF: part1-ch1, Art. N -->`.

## Judgments for the reviewer

- **α on PDF 456**: the coefficient in r = αT^½ + βT + γ and the first of "α, β, γ are constants" are α by the
  conventions' shape rule (closed round bowl, no hook at the top left; zoomed at 600 dpi). The pairing with
  β, γ confirms it.
- **Dot leaders** (Platinum ....., the metals table on PDF 458, the Paalzow table on PDF 460, the cable table on
  PDF 463) are left out as typography. In the three-line display on PDF 456 the name is `\text{Platinum}\quad`
  before the formula.
- **Paalzow table (PDF 460)**: one `tabular`. The five italic group heads are spanning rows, the first one above
  the column heads, as printed. Chemical formulae are upright (`\mathrm{H_2SO_4}`). The thin space the page
  prints between "H₂" and "SO₄" (and "Zn SO₄", "H Cl") is not kept (typography).
- **H²O with a superscript 2** throughout the Paalzow table (PDF 460, confirmed on a 300-dpi zoom), while H₂SO₄
  has subscripts. Kept as printed (`\mathrm{H^2O}`), with a comment.
- **Kohlrausch table heading (PDF 461)**: a centred heading of mixed italic and roman type. It is set as a
  paragraph before the `tabular` (not a `table` with a `title`, which would add a number the original does not
  print): italic runs are `em`, and "22°C", "0°C" and "MM. Kohlrausch and Nippoldt." are roman.
- **"Specific gravity at 18°5"** (PDF 461): printed with the degree sign between 18 and 5 (18.5°), kept as
  `18<degree/>5`.
- **Selenium row (PDF 458)**: "Crystalline form" is centred under the state and R columns. It is a cell spanning
  those two columns, and the specific-gravity cell is empty.
- **Space before punctuation** ("annealed ;", PDF 457; "as follow :—", PDF 460): dropped as typography, with a
  comment at each, as part2-ch1 did with "Battery :—".
- **"one-third"** (PDF 460) is broken at the line end after "one-". The hyphen is kept, since the word is a
  hyphenated compound and the entry prints it nowhere else. "gutta-percha" is broken at a line end on PDF 462
  but printed mid-line with its hyphen many times, so it keeps it. "electro-/motive", "con-/necting",
  "con-/siderable", "con-/tinues", "mea-/surements" and the like are joined.
- **"Dr. C.W. Siemens"** (PDF 456): printed without a space between the initials. Kept.
- **"or 304+76 for which"** (PDF 464): there is no comma after 76. Kept.
- **Footnote titles**: *Proc. R. S.*, *Phil. Mag.*, *Berlin Monatsbericht*, *Ann.* (after a roman "Pogg.,"),
  *Cantor Lectures* (after a roman "Jenkin's"), *Berichte der Königl. Sächs. Gesellschaft* and *Exp. Res.* are
  italic, so they are `pubtitle`s.
- **'residual discharge'** (PDF 462) is in single quotes: `<sq>`.
- **−273°C** (PDF 456) is written `<m>-273</m><degree/>C`, so that the minus sign is a true minus.

## Looks wrong in the original

Nothing beyond the H²O noted above, and that may be the author's usage rather than a misprint.

## Damaged or faint print

A speck after the l of "length l containing" (PDF 457) is not a mark of the text. A speck in "If r is"
(PDF 463) is not one either.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Arts. 359-370 | sections 1-12 of this chapter, with PreTeXt's prefix (Art. 359 is section 12.1 of Part II) | part2-ch12-art-359 ... part2-ch12-art-370 |

Other entries' references to "Art. N" for 359 ≤ N ≤ 370 should point to `part2-ch12-art-N` (part1-ch1
cites Arts. 362, 366, 369 and 370).

## Conventions to add

1. **Chemical formulae**: upright, `\mathrm{H_2SO_4} + 14\,\mathrm{H^2O}`. Keep the printed sub- and superscripts,
   and drop the thin spaces between the groups of a formula.
2. **Dot leaders** in tables and in lists of formulae: left out.
3. **Tables with a printed heading but no number**: the heading is a paragraph before a bare `tabular`, not a
   `table` with a `title`.
