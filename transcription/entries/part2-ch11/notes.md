# Notes: part2-ch11, Chapter XI, "The measurement of electric resistance"

PDF 428-454 (printed 388-414), Arts. 335-358.  The file is `source/entries/part2-ch11.ptx`; the manifest is beside these notes.

## What was done

- Pass 1: read every page image with the OCR beside it; manifest written.
- Pass 2: prose from the OCR checked against the page image, line by line; every display, and every italic letter that could be Latin or Greek, read on zooms (300 dpi, 600 dpi for a/α).  Page comments at each printed page.  Each article is a `section` (`part2-ch11-art-N`); an italic subheading becomes the title of the article it precedes, following ch. XIII.  Twelve figures cropped (Figs. 27-38), each with its "Fig. N." label inside the crop, an empty `caption` and a `description`, as in ch. XII/XIII.
- Display count checked page by page against the scan: 2 (434), 6 (435), 2 (436), 8 (437), 2 (438), 8 (439), 1 (440), 4 (441), 3 (442), 4 (443), 1 (445), 2 (446), 9 (447), 1 (448), 7 (449), 1 (450), 1 (451), 2 (452), 4 (453), 3 (454); the file has the same.
- Pass 3: `./scan validate` clean; every reference has its target.

## Cross-references

- In the book, linked: Art. 347 (own), Art. 356, Art. 357 (own), Figs. 27, 33 (own); Art. 193 → `part1-ch12-art-193`; Art. 219 → `part1-ch13-art-219`.
- To entries not yet transcribed: Art. 274 and Art. 276 → `<!-- XREF: part2-ch6, Art. N -->`.
- Outside the book (Volume II): Art. 628 (PDF 429), Art. 716 (PDF 441).

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 430: "the relation of the Ohm to Siemens unit", without the apostrophe of "Siemens' unit" (PDF 429).
- PDF 432: "may beeasily introduced", with no space between the words.
- PDF 437: first display, `m(A+β) − n(B+α) = D′/E δ′`: the denominator has no accent, though the corresponding equation on PDF 436 and the next line both have E′.
- PDF 445: "between certain marks S, S′ and TT′"; the rest of the article writes T′T (and TT′ again on PDF 447, 448).  Each kept as printed.
- PDF 453: "how the strength of current effects the resistance".

## Faint marks (kept at their sensible reading, with a comment)

- PDF 428: "Étalon": the accent over the E is worn to a dot.
- PDF 441: a speck after "properly" (not a stop).
- PDF 444: a faint mark like a broken comma between "Thomson" and the footnote mark; not printed.  The footnote there ends in a mark like a comma ("1861,"); read as a full stop.
- PDF 449: a speck after "electrometer," (ignored).

## Judgments for the reviewer

- **a / α** (PDF 435-453): read by shape (stem and hook = a; closed round bowl = α), confirmed on 600-dpi zooms against the text's own statements ("be α and β", "battery in the conductor a and the galvanometer in α") and Figs. 31, 37.  The ones most worth a second look: PDF 452, `(c + a)` in the denominator of `(y_0 − y_1)/y` (shape a; the other letters there are α), and PDF 453, `x_1 = y(1 + b/γ + αc/(γ(α + c)))` (read as α by shape).
- **Fig. 30** (PDF 434): the dial at the top is labelled C in the print (zoomed at 600 dpi), as is the bottom point; described as printed.
- **Figs. 38** (PDF 453): the galvanometers are labelled C₁, C₂ in the figure, G₁, G₂ in the text; described as printed.
- **Footnotes on headings** (PDF 450, 451): PreTeXt allows no footnote in a title, so each hangs on the article's first mention of the person (Thomson, Mance), with a comment.
- **Footnote at the head of a paragraph** (PDF 436): the * is printed before "If the comparison…"; the `fn` is placed there.
- **Ditto marks** (PDF 445, list under "Calling …"; PDF 454, table): set as `<rq/>`, as the errata entry does.  The list is a `ul marker=""` inside the paragraph.
- **The table** (PDF 454) is a bare `tabular` with no caption (none printed); the chemical formulas `HSO₄`, `CuNO₆`, `HNO₆` are kept as printed.  The note under it ("A Volt is …") is small italic type with the number upright; set as a paragraph with `em`.
- **Figures placed in mid-sentence** (Figs. 36, 37, 38): the figure follows the paragraph or sentence it interrupts.  Fig. 35 is printed just before "352.]" and is put at the head of Art. 352.
- **Displays on PDF 441**: "Let c = mR and b = (1 − m)R." and "Let β = nS and γ = (1 − n)S." are printed as indented text lines, not centred displays, so they are paragraphs with inline mathematics.
- **T²/L** (PDF 450) is printed as a small fraction at the start of a text line, inside the sentence; set inline with `\dfrac`.
- **Radical** (PDF 437): the bar covers `1 − (3/4) r²/(A+r)²` and stops before "− 1".

## Renumbered divisions

None.  (Articles are sections as in the other chapters; their printed numbers are in the `Original` comments.)

## Conventions to add

- Ditto marks (,,) in lists and tables: `<rq/>` (already used by the errata entry).
- "&c." in prose: `&amp;c.` (as in part1-ch2 and the errata).
