# Notes: preliminary-measurement

Entry: chapter "On the measurement of quantities" (Arts. 1-26), printed pp. 1-29, PDF 39-67.
File: `source/entries/preliminary-measurement.ptx`. Manifest: `manifest.md` in this folder.

## What was done

- Pass 1: read the OCR text of PDF 39-67 and every page image. I listed the articles, the subheadings, the
  theorems, the equations, the footnotes and the figures in `manifest.md`.
- Pass 2: wrote the whole entry, from the chapter heading on PDF 39 to the end of Art. 26 at the foot of
  PDF 67 (Part I starts on PDF 68). The prose comes from the OCR text, checked against the page images.
  Every display and most inline formulae were read from zooms (300 dpi, and 450-600 dpi where symbols had
  to be told apart). I put a page comment `<!-- page N (PDF N+38) -->` at each page start, inside the
  paragraph where a page breaks mid-sentence.
- Figures: cropped Figs. 1-3 by hand (`assets/preliminary-measurement-figure-1..3`), checked each crop, and
  widened two of them that had cut off an arrow. Each figure has a written description. None is redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, page by page, matches the scan: PDF 42:1, 44:1, 45:2, 46:1, 51:2, 52:3, 53:3 (eqs. (3) and
  (4) are one `md` with two numbered rows), 54:1, 55:1, 56:2, 57:1, 58:5, 59:7, 60:4, 61:3, 63:3, 64:6
  (eqs. (7) and (8) are one `md`), 65:5, 66:4, 67:3. Pages 39-41, 43, 47-50 and 62 have no displays.
- No macros added to `main.ptx`.

## Structure (judgment for the reviewer)

The articles ("1.]" ... "26.]") are untitled. Italic centred subheadings stand between some articles,
and five stand in the middle of an article:

- Art. 8 "Discontinuity of the Derivatives of a Continuous Function", PDF 45
- Art. 16 "On Potentials", PDF 52
- Art. 18 "Cyclosis in Surfaces and Regions", PDF 54
- Art. 22 "On Tubes and Lines of Flow" and "On Periphractic Regions", PDF 60

The publication file numbers divisions to level 3 (part, chapter, section), so a subsection would print no
number. So the articles have to be the sections. With that:

- each article is a `section` (`preliminary-measurement-art-N`) with `<!-- Original: Art. N -->`;
- a subheading printed immediately before an article becomes that article's `title` (Arts. 3, 6, 7, 8, 9,
  10, 16, 21, 23, 25). Strictly, such a subheading heads a group of articles (e.g. "The Three Fundamental
  Units" covers Arts. 3-5), but on the page it sits directly above the first one;
- a subheading inside an article is a titled `paragraphs` that holds the rest of that article;
- the other articles have `<title/>`.

PreTeXt numbers the sections 1, 2, ... within the chapter, so the article numbers match the printed ones,
but they carry PreTeXt's chapter prefix.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Arts. 1-26 | sections 1-26 of this chapter, with PreTeXt's chapter prefix | preliminary-measurement-art-1 ... -art-26 |

Other entries' "Art. N" references for N ≤ 26 should point to `preliminary-measurement-art-N`.

## Conventions to add

1. **Articles and subheadings** (if other chapters agree): article = `section`, with id
   `<entry>-art-N`. A subheading just before an article is that article's title. A subheading inside an
   article is a titled `paragraphs`.
2. **Theorems** "Theorem I." ... "Theorem IV.": `theorem` with the bare numeral as `title`. The argument
   after it is plain paragraphs, since the book prints no "Proof".
3. **Volume element** printed with Greek final sigma (PDF 66): `d\varsigma`, kept distinct from the surface
   element `ds`.
4. **Hamilton's ∇** (printed as an outline inverted triangle): `\nabla`. Quaternion scalar and vector parts
   are italic `S`, `V`, with `S.\sigma` where a point is printed.
5. **φ**, printed in the open form: `\phi`. **ε**, printed lunate: `\epsilon`.
6. **Hand labels (III), (IV)** on PDF 66 name Theorems III and IV, not places in the equation run, so they
   are `\tag{III}`, `\tag{IV}`.
7. **Titles printed in roman in footnotes** (Méc. Céleste, PDF 52; Green's Essay, PDF 52; Der Census... is
   italic, but Gött. Abh. is roman, PDF 54): book titles take `pubtitle` even where the original sets them
   roman (Méc. Céleste, Green's Essay). The abbreviated journal "Gött. Abh." stays plain text.
   Quoted article titles use `<sq>`.

## Equation numbering

The printed numbers restart: Art. 17 (1)-(4); Art. 21 (1)-(10); Art. 22 continues (11)-(16); Art. 24
(1)-(11). By the book rule they are `number="yes"`, so PreTeXt numbers them in one run through the
chapter, and each has `<!-- Original: (n) -->`. The text's references to them ("the expression (3)",
"equation (9)", "equation (10)", "equation (1) of the last theorem") are `xref text="custom"` with the
printed label, so the words read as printed and still link. The reviewer may prefer PreTeXt's own numbers
in those xrefs.

## References

- PDF 50, Art. 13: "Art. 296" → `<!-- XREF: part2-ch7, Art. 296 -->`. The survey puts Arts. 285-296 in
  part2-ch7. The words "the chapter on the Equations of Conduction" are left as plain text, since that may
  name a passage rather than the whole chapter (probably part2-ch7).
- Within the entry: "(See Art. 25.)" (Theorem III, PDF 57), "(III and IV)" (PDF 65), "the figure (1)",
  "the figure (2)", "Fig. 3" (PDF 66-67) are xrefs. "see Theorem III" and "See Theorem IV." are inside
  displays (PDF 66), so they stay as `\text`, without links.

## α and a (conventions: unsettled, flag each occurrence)

- PDF 64-65, Art. 24: the two independent variables paired with β ("two independent variables α and β",
  and dα throughout eqs. (3), (6)-(9), the prose "α varies", "α is a function of X", "with respect to α").
  At 300 dpi the glyph is a round bowl with a short tail, and it is always paired with β, so I read **α**.
  A reviewer should confirm. All occurrences are in Art. 24 (PDF 64 and the top of PDF 65).

## Other glyph readings to check

- PDF 66, (III) and (IV) and the line after them: the volume element is printed as d followed by a
  descending sigma-like letter (clearest in "where dς is an element of a volume, ds of a surface"), so it is
  `\varsigma`. "Uν": the letter after U comes to a pointed foot, so it is `\nu` by the conventions' rule.
- PDF 54: "κ = l − p + 1": Greek kappa, confirmed at 600 dpi.
- PDF 53, 63: Fraktur 𝔉 (`\mathfrak{F}`), 𝔄, 𝔅.

## What looks wrong in the original (kept as printed)

- PDF 54, footnote: "Der Census Raümlicher Complexe" has the umlaut on the u (600 dpi zoom). Kept.
- PDF 44: the fraction is (u₂ − u₀)/(x₂ − x₀), but "the ultimate value of the numerator will be u₁′ − u₁".
  This is printed so. It is not an error in the argument's sense (in the limit u₂ → u₁′, u₀ → u₁). Kept.

## Faint marks and reader's marks (no question for a person)

- PDF 60: the comma after "= 0" in the display under "On Periphractic Regions" is faint and set far to the
  right. Kept as ",", with a comment.
- PDF 43: a speck before "The unit of Work" (the OCR read it as "*"). No footnote; ignored.
- PDF 62: "feet,, left-hand" — a speck after the comma. Read "feet, left-hand".
- PDF 46: a speck before "In distinguishing" (OCR ","). Ignored.
- PDF 55: "closed" underlined in pencil. PDF 64-65: pencil bracket and "Dele" in the margin. PDF 39:
  pencil numerals at the foot. These are a reader's marks, not transcribed.

## Typographic differences

- PDF 53, eq. (2): the closing bracket of the label is broken in the print ("(2\"). Read as (2).
- PDF 62: the footnote to "right-handed screw" is printed in three paragraphs. A PreTeXt `fn` holds only
  one, so they are run together (comment in the source).
- PDF 67: the † mark is printed inside the quotation "On Green's and other allied Theorems †," before the
  comma. `fn` is not allowed inside `sq`, so the footnote follows the closing quote (comment in the source).
- PDF 57: Theorem III's statement ends with "(See Art. 25.)" in upright type. It is kept inside the statement,
  where PreTeXt sets it italic.
- Figures 1-3 are set beside the text in the original. Here each is a figure after the paragraph that
  cites it, with an empty caption (the original prints only the label "Fig. N."), so PreTeXt prints its
  own "Figure" numbers.
- Line-end hyphens were resolved by the entry's own spellings: "coordinate" (PDF 53, as on PDF 44 and 46),
  "periphraxy". Hyphens printed mid-line were kept: "direction-cosines", "surface-integral",
  "line-integral", "right-hand", "self-conjugate".

## Unreadable

Nothing.
