# Notes: part2-ch3, Electromotive force between bodies in contact

Printed pp. 299-306, PDF 339-346; Arts. 246-254. The chapter starts at the heading on PDF 339 and ends at the foot of the text on PDF 346; the rest of that page is blank.

## What was done

- Pass 1: read each page image beside the OCR (`./scan pagetext 339 346`), and wrote `manifest.md`.
- Pass 2: transcribed the prose from the OCR, checked against the images; read every display from 300-dpi zooms (`zoom/`). Each article is a `section` with an empty title, as in part2-ch1 and part2-ch2. The italic subheading before Art. 246 is that article's title. Running heads are left out.
- Pass 3: `./scan validate` gives clean, and every reference has its target.

## Counts

- 9 sections (Arts. 246-254), 5 footnotes.
- Displays: PDF 341 has 3, PDF 342 has 3, PDF 343 has 6, PDF 345 has 1, and PDF 346 has 1 (three lines). The file has the same number.
- There are no numbered equations, figures or theorem-like blocks.

## References

- "Part I, Art. 222" (PDF 339) is an `xref` to `part1-ch13-art-222`, which resolves.
- "Art. 246" (PDF 342) is an `xref` to `part2-ch3-art-246`.
- "the memoir we have referred to" (PDF 344) points to the Thomson footnote on PDF 341, and is left as plain words.

## Looks wrong in the original

- PDF 340: the footnote at the foot of the page ("North British Review, 1864, p. 353; ...") has no * printed before it. The mark in the text after "Sir W. Thomson" is printed, so the note is attached there and a comment records this.

## Judgments for the reviewer

- PDF 345: specks above the "o" in "contradicted" and in "for" (the OCR read "fór") are marks on the paper. They are transcribed as plain letters, with a comment.
- PDF 345, footnote *: the quoted title is printed in single quotes with the full stop inside them. It is written as `<sq>On the Electrodynamic Qualities of Metals.</sq>`, and "Phil. Trans." as `pubtitle`.
- PDF 344: "284°C" uses `<degree/>`, because validation asks for it instead of the Unicode sign.
- Words broken at a line end are joined to match this entry's spelling elsewhere: thermoelectric (PDF 345, "thermo-" / "electric"), equalization, electricity, temperature, thermodynamic, and so on.
- PDF 343: "Q_x = S_{xz} and Q_y = S_{yz}" is a single display, with `\text{and}` between the two equations.
- PDF 345 and 346: the ½ in the square brackets is written `\tfrac{1}{2}`, and the brackets as `\left[ ... \right]`.

## Renumbered divisions

None.

## Conventions to add

- The degree sign in the text is `<degree/>` (PDF 344).

## Unreadable

Nothing.
