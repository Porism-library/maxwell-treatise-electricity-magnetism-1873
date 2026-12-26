# Notes: errata (Errata. Vol. I.), PDF 35-36

## What was done

- Pass 1: read both page images and the OCR (`./scan pagetext 35 36`); manifest written.
- Pass 2: prose from the OCR checked against the page images line by line; all mathematics
  read from zooms (300 dpi for the list, 600 dpi for the a/α letters, the radicals of p. 215,
  the factorials of p. 164, the bracket of p. 356 and the ν of p. 83). To write the XREF
  comments, the running heads and article markers of every page the errata cite were read
  from the OCR of those pages (PDF 118-444), and one running head zoomed (PDF 437, "346.]").
- Pass 3: `./scan validate` clean; every reference has its target.
- Displays: PDF 35 has 3, PDF 36 has 1; the file has the same.

## Structure

- Each erratum is a `<p>`, since each begins its own line in the original; continuation lines
  that begin with a ditto mark are `<p>`s of their own.
- The passage substituted on pp. 26-27 and the passage inserted on p. 404 are indented in the
  original and are `blockquote`s.
- Page comments use the leaf's own printed numbers: `page 1 (PDF 35)`, `page 2 (PDF 36)`. The
  survey's page map calls the leaf unnumbered, but it does print 1 and 2 at its head.

## Cross-references

- Pages 26 and 27 and the equation (8) cited in the substituted passage are in
  `preliminary-measurement`, which is already transcribed: "26" and "27" are `xref`s
  (`text="custom"`) to `preliminary-measurement-art-24` (the paragraph cited has no id of its
  own); "(8)" is an `xref` to `preliminary-measurement-eq-24-8`.
- Every other page reference and equation number points into an entry not yet transcribed and
  has an `<!-- XREF: entry, Art. N, ... -->` comment. Equation numbers restart in each
  article in this book, so each equation comment names its article. The article was found
  from the OCR of the cited page (running head and article markers); a reviewer may check these:
  p. 80, 82 → Art. 78; p. 83 → Art. 79 (part1-ch2); p. 105 → Art. 98; p. 108, 113 → Art. 100;
  p. 114 → Art. 101 (part1-ch4); p. 124, 125 → Art. 106; p. 128 → Art. 108 (part1-ch5);
  p. 149 → Art. 123 (part1-ch7); p. 159 → Art. 129 (the page's text was not checked
  closely); p. 163, 164 → Art. 132; p. 179 → Art. 146 (part1-ch9); p. 185, 186 → Art. 150;
  p. 188 eq. (38) → Art. 151 (it stands before "152.]" on the page) (part1-ch10);
  p. 196 → Art. 159; p. 197 → Art. 160; p. 204 → Art. 165 (the "either" stands before "166.]");
  p. 215 → Art. 172 (part1-ch11); p. 234 → Art. 190 (part1-ch12); p. 335, 336 → Art. 281
  (part2-ch6); p. 351 → Art. 304 (before "305.]"); p. 355 → Art. 306; p. 356 → Art. 307
  (part2-ch8); p. 365 → Art. 314; p. 366, 367 → Art. 315; p. 368 → Art. 318 (part2-ch9);
  p. 397 → Art. 346; p. 404 → Art. 350 (part2-ch11).

## Judgments for the reviewer

1. **a / α in the substituted passage (PDF 35).** Art. 24 itself (PDF 64-65) prints α for the
   parameter paired with β (settled in the pilot review). In the errata's substituted passage
   every such letter (in the text, the subscripts, the limits of integration and in "da") has,
   at 600 dpi, the top hook and right stem of italic *a* (zoom `p35alpha`, `p35int2`), so it is
   transcribed `a` by the conventions' shape rule. The meaning is plainly α; a reviewer may
   prefer to read the leaf as using a different fount. Not changed.
2. **a / α in the p. 404 insertion (PDF 36).** The text prints "*a*, the resistance of the
   battery, and *a*, the resistance of the galvanometer", both with the same italic *a*
   (zooms `p36text1`, `p36text2`); the formula prints *a* and a distinct closed-bowl α
   (`p36formula`). Transcribed as printed: `a` twice in the text, `a` and `\alpha` in the
   formula. Possibly a misprint in the text (the second should be α); kept.
3. **ν in p. 83 (PDF 35).** The last letter of "dx dν" has a pointed foot and straight left
   stroke: `\nu` (zoom `p35d83b`).
4. **p. 215 radicals (PDF 36).** "for √(2k) read √2 k": the first radical has a bar over 2k;
   the second is printed short, and by the standing rule covers the 2 only: `\sqrt{2}k`
   (zoom `p36g`).
5. **p. 356 (PDF 36).** The bar runs over the whole fraction and joins a vertical rule at its
   right, with the index 2 outside: `\overline{\left.\frac{db}{dx}\right|}^{2}` (zoom `p36k`).
6. **"insert − before" (p. 83, PDF 35).** The short dash is the sign to be inserted, set as a
   minus `<m>-</m>`.
7. **(9) on PDF 35** has a hand label `\tag{9}`: it is the number of the equation of Art. 24 that
   the passage replaces, not a number of this entry.
8. **The substituted passage ends without punctuation** ("may write this expression"), since it
   joins the retained words of p. 27; kept.
9. **ε in p. 113** is printed lunate; written `\epsilon`. **δ′ in p. 397** written `\delta'`.
   **½ in p. 197** is a small fraction: `\tfrac{1}{2}`.

## What looks wrong in the original (kept as printed)

- p. 404 insertion: both resistances printed *a* in the text (see judgment 2).
- Nothing else: "equpotential" on PDF 35 is the misprint the erratum itself quotes.

## Conventions to add

- **Ditto mark** (a mark like a closing double quotation mark at the start of a line, standing
  for the words above): written `<rq/>`, PreTeXt's right double quotation mark, since a typed
  U+201D fails validation-plus and the mark is not a quotation.
- **Single quotation marks around quoted text in errata** are `<sq>`, with the closing mark
  placed where the page has it (after a comma when the page puts the comma inside).

## Renumbered divisions

None.

## Not done

No HTML or PDF build (left to the worker and reviewer, as the job says).
