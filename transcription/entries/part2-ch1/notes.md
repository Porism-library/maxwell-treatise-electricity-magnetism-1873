# Notes: part2-ch1, Chapter I. The electric current

Printed pages 288-294 (PDF 328-334), Arts. 230-240.

## What was done

- Pass 1: read all seven page images beside the OCR (`./scan pagetext 328 334`); manifest in
  `manifest.md`. The entry is all prose. It has no displays, equations, figures, tables or
  footnotes, and needs no macros. The only mathematics is inline capitals
  (`A`, `B`, `C`, `P`, `N`, `P=N`, `P+N`).
- Pass 2: wrote `source/entries/part2-ch1.ptx`, checking the OCR text sentence by sentence
  against the page images. Each article is a `section` with an empty title, as in part1-ch1 and
  part1-ch2. The italic subheadings "On Steady Currents." (Art. 232), "Properties of the
  Current." (Art. 235), "Electrolytic Action of the Current." (Art. 236) and "Magnetic Action of
  the Current." (Art. 239) are printed just before their articles, so they are those articles'
  titles. "The Voltaic Battery." is printed inside Art. 232, so it is a titled `paragraphs`
  (PDF 329).
- The Part II heading on PDF 328 belongs to entry `part2` (already in `main.ptx`) and is not
  repeated here.
- Pass 3: `./scan validate` is clean, and every reference has a target.
- Display count: 0 on every page; the file has 0.

## OCR errors corrected (read on the image)

"Wz" → "We"; "4" → "A" (many times); "V units" → "N units"; "P=WN" → "P=N" (zoomed, PDF 329:
an equals sign); "P+" → "P+N"; "zine"/"cireuit" → "zinc"/"circuit"; "Huperimental" →
"Experimental"; "and.by" → "and by"; "electrolytie" → "electrolytic". Stray marks the OCR read
as ";", ":", "." and "—" at line ends on PDF 330, 332 and 333 are specks, not text. "conflict"
(PDF 328) is the printed word.

## Cross-references

- Art. 45 (PDF 328) and Art. 36 (PDF 329): `xref` to `part1-ch1-art-45` and `part1-ch1-art-36`.
- Art. 272 (PDF 330): in part2-ch5, which is not yet transcribed. Written as
  `Art. 272<!-- XREF: part2-ch5, Art. 272 -->`.
- Art. 475 (PDF 333): in Part IV, Volume II, so it is not in this book (XREF comment).

## Judgments for the reviewer

- "Battery :—" (PDF 329) and "Ions :" (PDF 332) are printed with a space before the colon.
  They are written "Battery:<mdash/>" and "Ions:", as typography, with a comment at each.
  Sibling entries differ on this point (part1-ch10 keeps " :<mdash/>", part1-ch1 drops the space).
- "silk-covered" (PDF 334) is split at a line end after "silk-". The hyphen is kept, since this
  is a hyphenated compound. The word does not appear anywhere else in the entry.
- "non-conducting" (PDF 330): the hyphen after "non" is printed in mid-line. Only the line-end
  break "non-con-/ducting" was joined.
- "the same time." (PDF 332, end of Art. 237): the faint mark is a full stop (zoomed), although
  the OCR read a comma.
- A speck after "current" on PDF 329 (Art. 232, "current will continue") is not a footnote
  mark: there is no footnote on the page.

## Looks wrong in the original

Nothing.

## Renumbered divisions

None. The articles are untitled sections, and their printed numbers are in `Original` comments.

## Conventions to add

- Space before a colon in prose ("Battery :—"): suggest dropping it everywhere, as
  typography. The entries already done are not consistent about this.
