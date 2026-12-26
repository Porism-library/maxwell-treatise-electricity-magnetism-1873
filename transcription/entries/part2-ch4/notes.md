# Notes: part2-ch4, Chapter IV, Electrolysis (PDF 347–357)

## What was done

- Pass 1: read all eleven page images against the OCR text (`./scan pagetext 347 357`);
  manifest in `manifest.md`.
- Pass 2: transcribed the whole chapter into `source/entries/part2-ch4.ptx`, from
  "CHAPTER IV." (PDF 347) to "... of a Daniell's cell per foot." (PDF 357, end of page;
  Chapter V begins on PDF 358). Nine articles, 255–263, each a `section` with id
  `part2-ch4-art-NNN`, following part2-ch1/part2-ch2. Page comments for printed pages
  307–317.
- Pass 3: `./scan validate`: clean; every reference has its target.

## Counts

- Displays: none on any page (PDF 347–357); the file has none. The only fraction,
  1/N on PDF 351, is set inside the line, so it is `<m>\frac{1}{N}</m>`.
- Figures: none. Footnotes: 2 (PDF 349, 351). Block statements: 2.

## OCR errors corrected (checked on the image)

"I wave" → "I have" (small capitals "I HAVE", PDF 347, set in ordinary case); "ealled",
"elecfrolyte", "Tf", "Tn", "Todine", "zine", "trolytie", "eases", "Hertce"; "shew _—"
→ "shew why" (PDF 352); "that ae" → "that generated" (PDF 356); "pressure y", "vy" → p,
vp (PDF 357, italic p zoomed: serif foot, so p, not ρ); footnote "s, 888" → "s. 338"
(PDF 349, zoomed).

## Judgments for the reviewer

1. PDF 347: Faraday's fundamental law, an unheaded upright paragraph after "is as
   follows :—", is marked as a `principle` (no title), as part2-ch2 marked Ohm's Law.
   PreTeXt prints a "Principle" heading the original does not have (standing rule).
2. PDF 356: the quoted statement after "the following important theorem, first proved by
   Thomson" is a `theorem` with no title; the single quotation marks are kept as `<sq>`
   inside it.
3. PDF 351: "See note to Art. 5." is an `xref` to `preliminary-measurement-art-5`
   (the footnote there, on Loschmidt, Stoney and Thomson, has no `xml:id`; a reviewer
   may give it one and point the link at it).
4. PDF 350: "See Art. 271" is written `Art. 271<!-- XREF: part2-ch5, Art. 271 -->`.
5. PDF 349: footnote "Pogg. *Ann.* bd. ci. s. 338 (1857).": only "Ann." is italic on the
   page, so only it is `pubtitle`, as in part2-ch2's "Pogg., Ann." footnote.
6. PDF 352: a small speck between "molecules" and "of" (OCR "molecules-of") is not a
   hyphen; ignored, with a comment.
7. PDF 351: the page break falls inside "elec-trolytic"; the page comment follows the
   whole word.
8. Spaced punctuation kept as printed: "as follows :—", "charges ?", "Dec. 1851) :—".
9. Italic subheadings "Electrolytic Conduction." (PDF 347) and "On the Conservation of
   Energy in Electrolysis." (PDF 355) are the titles of Arts. 255 and 262.
10. PDF 357: v in "a volume v", "vp" is italic v (rounded bottom with hook), not ν.

## Looks wrong in the original

Nothing found.

## Unreadable

Nothing.

## Renumbered divisions

None (articles keep their printed numbers in the Original comments; PreTeXt numbers the
sections as the other chapters' are).

## Conventions to add

- Chemical formulas in the prose (PDF 354: SO₃, NaO, SO₄, Na) are written as upright
  math, `<m>\mathrm{SO}_3</m>`, `<m>\mathrm{NaO}</m>`, `<m>\mathrm{Na}</m>`, all of a
  formula's letters in one `\mathrm`, its subscript digits outside.
