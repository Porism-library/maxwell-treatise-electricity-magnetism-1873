# Notes: part1-ch1

Entry: Chapter I. "Description of phenomena" (Arts. 27-62), printed pp. 30-65, PDF 68-103.
File: `source/entries/part1-ch1.ptx`. Manifest: `manifest.md` in this folder.

## What was done

- Pass 1: read the OCR text of PDF 68-103 and every page image, and wrote `manifest.md`.
- Pass 2: wrote the whole entry, from "CHAPTER I." on PDF 68 (below the part heading "PART I. ELECTROSTATICS.",
  which belongs to `part1` in `main.ptx`) to the end of Art. 62 on PDF 103. Part I chapter II begins on PDF 104.
  The prose comes from the OCR, read against the page images sentence by sentence; the italic words, the
  mathematics, the numbers and the footnotes were checked on zooms. Each printed page start has a comment
  `<!-- page N (PDF N+38) -->`, inside the paragraph where the page turns mid-sentence.
- Fig. 4 (PDF 69) cropped by hand (`assets/part1-ch1-figure-4.pdf/.svg`, box 244, 314, 52 × 131 pt), checked,
  and given a written description. It has no printed caption, so its `caption` is empty; the printed label
  "Fig. 4." is left out of the crop. Width 17% of the text block, as on the page. Not redrawn.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Display count matches the scan: PDF 80: 3, PDF 81: 1 (three lines, with "whence" as `intertext`), PDF 83: 1.
  No other page of the chapter has a display. None is numbered in the original.
- No macros added.

## Structure (judgments for the reviewer)

- Articles are `section`s `part1-ch1-art-N` with `<!-- Original: Art. N -->`, following the preliminary entry.
  An italic subheading printed just above an article is its title; one printed inside an article
  (Arts. 29, 36, 50, 55, 57) is a titled `paragraphs` holding the rest of the article.
- **Group headings** (new case): two small-capital headings stand above an italic subheading:
  "PROPERTIES OF BODIES IN RELATION TO STATICAL ELECTRICITY." over "Resistance to the Passage of Electricity
  through a Body." (Art. 51, PDF 86) and "DIELECTRICS." over "Specific Inductive Capacity." (Art. 52, PDF 88).
  A section cannot hold two titles, and group sections would make the articles subsections, against the book's
  convention. So the group heading is the article's section title (in ordinary case) and the italic subheading a
  titled `paragraphs` holding the whole article. The reading order of the headings is kept. Strictly, each group
  heading covers several articles (Arts. 51 and following; 52-62), as the subheadings do.
- **Footnote on a heading** "Disruptive Discharge*" (PDF 90): hung on the article's first words ("If the
  electromotive force"), with a comment.
- **Experiments I-VII** (run-in small capitals): kept as words of the paragraph, in ordinary case. References to
  them ("In Experiment II", "as in Experiment III", "Experiment V", "Experiment VII") are `xref text="custom"` to
  the article holding the experiment (II: Art. 28, III: Art. 29, V: Art. 30, VII: Art. 32). Experiment IV is in
  Art. 29 too.
- **Unheaded italic statements** marked up as blocks, as the standing rules ask:
  `definition` (the electrostatic unit, PDF 80), `principle` (the law of electrical action, "The repulsion between
  two small bodies ...", PDF 80-81; it is an experimental law, so the axiom class, not `theorem`), and `theorem`
  ("The displacement outwards through any spherical surface ... is equal to the charge on the sphere", PDF 100;
  derived in the text). PreTeXt prints headings and numbers the original does not have. The reviewer may prefer
  other classes.
- Art. 34 "I.", "II.", "III." are roman type, not italic statements: kept as words of the paragraphs.
- Art. 35's list of pairs of factors (PDF 75) is a two-column `tabular` placed directly in the section; each second
  cell opens with the sign × (`<m>\times</m>`), as printed.
- Art. 27's (1), (2), (3) are an `ol` with marker "(1)".

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Arts. 27-62 | sections 1-36 of this chapter, with PreTeXt's chapter prefix (Art. 27 is section 1) | part1-ch1-art-27 ... part1-ch1-art-62 |

Other entries' references to "Art. N" for 27 ≤ N ≤ 62 should point to `part1-ch1-art-N`. Unlike the preliminary
chapter, PreTeXt's section numbers here do **not** match the printed article numbers.

## References out of the entry (XREF comments)

Art. 217, Art. 215 → part1-ch13; Arts. 172-174 → part1-ch11; Art. 74, Art. 78, Arts. 75, 76 → part1-ch2;
Art. 111 → part1-ch5; Art. 329, Art. 334 → part2-ch10; Arts. 362, 366, and 369, Art. 370 → part2-ch12.
"Chapter V" (PDF 101) is an `xref` to `part1-ch5`, and "Part II" (PDF 87) an `xref` to `part2`, both
`text="custom"` with the printed words. Chapter for each article taken from the survey's article ranges.

## Looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 76: "the 'Two Fluids' theory.." — two full stops.
- PDF 90: "after having being absorbed".

## Damaged or faint print (sensible reading kept, with a comment)

- PDF 81: a speck after "the equation becomes", not a full stop; nothing printed.
- PDF 100: "the same quantity" and "this is the case" are broken in the print (OCR "this 1s ue case").
- PDF 101: "dielectric" ("acting on a dielectric produces") partly lost under a blot.

## Other readings a reviewer may check

- PDF 69 and 73 footnotes: the year is 1843 (OCR read 1848); the page is p. 279 (PDF 69) and p. 249 (PDF 73), as
  printed.
- PDF 89 footnote: "series xi. ¶ ii." — the pilcrow is written `<pilcrow/>`.
- PDF 93 footnote: "Proc. R. S." italic → `pubtitle`; "Reprint" roman, kept plain.
- PDF 81: "his *Theory of Electrical Images*" is italic; written `<em>`, not `pubtitle`, because it names
  Thomson's method rather than clearly a published title. Reviewer may prefer `pubtitle`.
- PDF 78: "well-established" is broken at the line end after the hyphen; kept hyphenated (a compound, and the
  entry nowhere prints it otherwise). "non-conductor" (PDF 98, broken as "non-con-/ductor") follows
  "Non-conductors" printed mid-line on PDF 70.
- PDF 93-94: "centimètre", "millimètre" with the grave accent, as printed.
- PDF 87: "3.7 × 10^12", "75° F.", "6 × 10^19" checked at 300-450 dpi.
- Letters that could be Latin or Greek: none in this chapter except δ (PDF 99-100), whose shape is clear.

## Conventions to add

1. **Small-capital group headings over an italic subheading** (Arts. 51, 52 here): group heading = the article's
   section title; italic subheading = titled `paragraphs` holding the article.
2. **References to run-in experiments** ("Experiment II"): `xref text="custom"` to the article that holds it.
3. **Unheaded italic laws** (experimental laws such as the inverse-square law): `principle`; unheaded italic
   definitions: `definition`; derived results: `theorem`.
4. **Pilcrow ¶** in citations: `<pilcrow/>`.
