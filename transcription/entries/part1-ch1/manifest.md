# Manifest: part1-ch1, Chapter I. Description of phenomena

Printed pp. 30-65, PDF 68-103 (PDF = printed + 38). Arts. 27-62. Text source: Tesseract OCR
(`./scan pagetext`), checked against the 150-dpi page images; mathematics and doubtful words from zooms.

## 1. Front matter

None. The chapter heading "CHAPTER I." / "DESCRIPTION OF PHENOMENA." stands on PDF 68 under the part heading
"PART I. ELECTROSTATICS." (the part heading belongs to `part1` in `main.ptx`, not to this entry). No byline.

## 2. Divisions

Each article is a `section` (book convention from the preliminary entry), id `part1-ch1-art-N`.
An italic subheading just before an article is the article's title; a subheading inside an article is a titled
`paragraphs` holding the rest of the article. Two small-capital group headings stand above an italic subheading
(PDF 86, 88): the group heading becomes the section title and the italic subheading a titled `paragraphs`
holding the whole article.

| Art. | PDF | title (subheading) | inner subheading |
|---|---|---|---|
| 27 | 68 | Electrification by Friction | |
| 28 | 69 | Electrification by Induction | |
| 29 | 70 | Electrification by Conduction | Conductors and Insulators (PDF 70) |
| 30-35 | 71-74 | (none) | |
| 36 | 75 | (none) | Theory of Two Fluids (PDF 75) |
| 37 | 77 | Theory of One Fluid | |
| 38 | 78 | Measurement of the Force between Electrified Bodies | |
| 39 | 79 | (none) | |
| 40 | 80 | Variation of the Force with the Distance | |
| 41 | 80 | Definition of the Electrostatic Unit of Electricity | |
| 42 | 81 | Dimensions of the Electrostatic Unit of Quantity | |
| 43 | 81 | Proof of the Law of Electrical Force | |
| 44 | 82 | The Electric Field | |
| 45 | 83 | Electric Potential | |
| 46 | 83 | Equipotential Surfaces | |
| 47 | 85 | Lines of Force | |
| 48 | 85 | Electric Tension | |
| 49 | 85 | Electromotive Force | |
| 50 | 86 | Capacity of a Conductor | Electric Accumulators (PDF 86) |
| 51 | 86 | Properties of Bodies in Relation to Statical Electricity (group heading) | Resistance to the Passage of Electricity through a Body |
| 52 | 88 | Dielectrics (group heading) | Specific Inductive Capacity |
| 53 | 88 | Absorption of Electricity | |
| 54 | 89 | (none) | |
| 55 | 90 | Disruptive Discharge (footnote on the heading) | The Electric Glow (PDF 90) |
| 56 | 92 | The Electric Brush | |
| 57 | 93 | The Electric Spark | On the Electric Force required to produce a Spark in Air (PDF 93) |
| 58 | 94 | Electric Phenomena of Tourmaline | |
| 59 | 95 | Plan of this Treatise | |
| 60-62 | 97-101 | (none) | |

## 3. Numbered and unnumbered items

- Experiments I-VII (run-in small capitals, Arts. 27-32): words of the paragraph, not blocks.
  References to them ("Experiment II") are `xref text="custom"` to the article that holds the experiment.
- Unnumbered italic statements, marked as blocks:
  - PDF 80, Art. 41: definition of the electrostatic unit: `definition` `part1-ch1-definition-electrostatic-unit`.
  - PDF 80-81, Art. 41: the law of electrical action: `principle` `part1-ch1-principle-law-of-force`.
  - PDF 100, Art. 60: displacement through a sphere equals the charge: `theorem` `part1-ch1-theorem-displacement-charge`.
- Art. 34 "I.", "II.", "III." (roman type): words of paragraphs.
- Displays (none numbered): PDF 80: 3; PDF 81: 1 (three lines with "whence"); PDF 83: 1. No other page has a display.
- Table-like list of pairs of factors, PDF 75 (Art. 35): `tabular`.
- Figure: Fig. 4, PDF 69 (Art. 28), no caption: `part1-ch1-figure-4`.
- Footnotes (*): PDF 68, 69, 73, 89, 90 (on the heading "Disruptive Discharge"), 93, 94, 97.

## 4. Numbering

Book numbering (chapter prefix). Articles become sections 1-36 of the chapter; the printed article numbers are in
`<!-- Original: Art. N -->` comments.

## 5. Macros

None needed.

## 6. Bibliography

None; citations are in footnotes, with `pubtitle` for journal and book titles and `sq` for quoted paper titles.

## 7. Figures

Fig. 4 (PDF 69): hollow vessel with lid, hung by threads, with a ball hung inside. Cropped by hand,
`./scan crop 69 244 314 52 131 4`; the label "Fig. 4." left out (the figure number is PreTeXt's).

## 8. Render risks

Fractional exponents in `[L^{\frac32} T^{-1} M^{\frac12}]` (PDF 81); pilcrow in a footnote (PDF 89).

## 9. Unreadable

Nothing unreadable. Damaged print: PDF 100 ("the", "is the"), PDF 101 ("dielectric"): sensible readings kept.

## 10. Looks wrong in the original (kept as printed)

- PDF 76: "the 'Two Fluids' theory.." (doubled full stop).
- PDF 90: "after having being absorbed".

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None.

## Cross-references out of the entry

Art. 217, 215 (part1-ch13); Arts. 172-174 (part1-ch11); Art. 74, 75, 76, 78 (part1-ch2); Art. 111 and
"Chapter V" (part1-ch5); Arts. 329, 334 (part2-ch10); Arts. 362, 366, 369, 370 (part2-ch12); "Part II" (part2).
