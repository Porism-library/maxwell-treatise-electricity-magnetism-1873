# Notes: part2-ch2, Chapter II, Conduction and resistance

Printed pages 295-298, PDF 335-338.

## What was done

- Pass 1: read the four page images with the OCR text beside them, and wrote `manifest.md`.
- Pass 2: wrote `source/entries/part2-ch2.ptx`. The prose comes from the OCR and was checked against the page images line by line. The one display and the footnote come from zooms of the image. There is a page comment at the start of each printed page (295-298). Arts. 241-245 are each a section with an empty title, or with the italic subheading as its title (Art. 242), as in part2-ch1.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Counts: 5 sections, 1 principle, 1 display (`md`, PDF 337, the only display in the chapter), 1 footnote, 0 figures, 0 numbered equations.

## OCR errors corrected (each checked on the image)

- "Ir" → "If" (drop-cap small capital, PDF 335); "IL." → "II." in the chapter heading, which is not transcribed.
- "certam" → "certain" (PDF 338); "iIncom-pressible" → "incompressible" (PDF 338).
- "JH = C*Rt" → `JH = C^2 Rt`; "& the resistance" → `R`; "¢ the time" → `t` (PDF 337).
- Stray marks the OCR read as "»", "-" and ":" at the right margin (PDF 336, 337, 338) are specks, not text.

## Judgments for the reviewer

- PDF 335: the centred italic heading "Ohm's Law." and the italic statement under it are a `principle` titled "Ohm's Law", as part1-ch1 does for the law of force (`part1-ch1-principle-law-of-force`). PreTeXt adds the word "Principle" and a number.
- PDF 335: "called 'Ohm's Law.'" is printed with single quotes and the full stop inside them. It is written `<sq>Ohm's Law.</sq>`.
- PDF 335: the titles of Ohm's book (*Die Galvanische Kette Mathematisch Bearbeitet*) and of Taylor's *Scientific Memoirs* are italic in the scan, and are `pubtitle`.
- PDF 336: "In the sixth chapter" is an `xref` to the whole entry part2-ch6, with the printed words "sixth chapter" as its text.
- PDF 337: the footnote mark comes after "forces" and before the full stop ("forces *."), so the `fn` is placed there.
- PDF 338: "See Arts. 61, 111, 329, 334." Each number is an `xref` with custom text, to `part1-ch1-art-61`, `part1-ch5-art-111`, `part2-ch10-art-329` and `part2-ch10-art-334`, all of which are already in the book.
- The running head on PDF 337, "COMPARISON WITH PHENOMENA OF HEAT.", is a running head only and is not transcribed.

## Unreadable

Nothing.

## Looks wrong in the original

Nothing found.

## Renumbered divisions

None.

## Conventions to add

None.
