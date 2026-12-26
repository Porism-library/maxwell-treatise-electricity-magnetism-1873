# Notes: part1-ch7 (Chapter VII, Arts. 117-123, pp. 142-149, PDF 180-189)

## What was done

- Pass 1: read PDF 180-189 (page images and OCR); manifest in `manifest.md`.
- Pass 2: `source/entries/part1-ch7.ptx`. Prose from the OCR checked line by line against the
  page images; every formula read from the page image, with zooms of the inline fractions on
  PDF 185, the displays on PDF 186, and the inline formula, the damaged word and the footnote
  on PDF 189. Seven articles, each a `section` with an empty title (no subheadings in this
  chapter). Page comments for pp. 142-149 and for the plate.
- Fig. 6 (plate, PDF 187) cropped whole as `assets/part1-ch7-figure-6` (`./scan crop 187 32 108 268 334 6`),
  with its caption and a description. Not redrawn.
- Pass 3: `./scan validate` clean, every reference has its target.

Counts: 7 sections; 3 displays (PDF 180: 1; PDF 183: 1; PDF 186: 1 of two lines), matching
the page; 1 figure; 1 footnote; no numbered equations.

## References

- "See Art. 168" (PDF 184): `xref` to `part1-ch11-art-168` (already in ch. XI's file).
- Figs. I-IV, plates at the end of the volume (entry `plates`, not transcribed yet): written as
  printed with `<!-- XREF: plates, Fig. I -->` etc. Art. 118 says "the first figure at the end of
  this volume" and Art. 119 "the second figure"; the comments follow those words (Fig. I, Fig. II).
- Fig. 6 (four times, PDF 186 and 189): `xref text="custom"` "Fig. 6" to `part1-ch7-figure-6`.
- "the theory of Electrical Images" (PDF 182) and "the theory of conjugate functions" (PDF 189)
  name the subjects of chs. XI and XII but are not printed as references; left as prose.

## Judgments for the reviewer

- PDF 187-189: the plate (Fig. 6, "To face P. 148") is bound between pp. 148 and 149. The figure is
  placed after the paragraph that runs from p. 148 onto p. 149 (it cannot go mid-sentence). The
  plate's head line "Clerk Maxwell's Electricity, Vol. I." / "To face P. 148." and its foot line
  "For the Delegates of the Clarendon Press." are not transcribed (in a comment).
- PDF 187: the caption is "Method of drawing / Lines of Force and Equipotential Surfaces." (italic
  script, two lines); the panel labels "Lines of Force." and "Equipotential Surfaces." are part of
  the crop and are named in the description. "Fig. 6." printed above the drawing is the figure's
  label (Original comment).
- PDF 185: after r = E/V the mark is a comma with a faint speck above it; read as a comma (a
  semicolon is possible; the sense is the same).
- PDF 186: the second display line ends with a raised point "·", written as a full stop.
- PDF 181: "eye-knowledge" is hyphenated at a line end; kept with its hyphen as a compound (the
  word does not occur elsewhere in the entry).
- Line-end hyphens joined: pro-blem, cal-culation, quan-tities, some-what (twice; "somewhat" is
  printed unbroken elsewhere in the entry), corre-sponding, intro-duction, un-disturbed,
  pro-minent, con-ductor, elec-tricity, dis-tinctions, im-portance, con-tinuous, po-tentials,
  inter-section, de-termining, con-structed, every-where ("everywhere": the entry does not print
  the word elsewhere). Hyphens printed mid-line kept: surface-density, surface-integral,
  cannon-ball.
- PDF 184: the speck before "illustrations" at the start of a line (OCR "‘") is not a quotation
  mark: the quoted phrases that follow ('lines of force,' 'forces of an electrified body,') have
  their own marks. Not printed; comment in the source.
- PDF 184: "Theory of Electrical Images" is italic: `<em>` (it names a theory, not a book).
  PDF 185: "number" italic: `<em>`.
- PDF 189 footnote: "Proc. R. S. Edin." italic: `<pubtitle>`; the paper's title in single quotes:
  `<sq>`, as in part1-ch1; "1869-70" set with `<ndash/>`.

## Looks wrong in the original

Nothing of substance. PDF 189: "equipotential" is printed with its i lost (only the dot remains,
above the u; the OCR reads "equpotential"); transcribed "equipotential" with a comment, as a broken
letter that does not change the sense.

## Unreadable

Nothing.

## Renumbered divisions

None. (Fig. 6 is numbered by PreTeXt in the book's scheme; its printed label is kept in the
Original comment and in the text of each xref to it.)

## Conventions to add

- A plate bound between two pages: put the `figure` after the paragraph that runs across the
  plate, with a comment naming the plate's PDF page and its blank verso; the plate's binder's and
  printer's lines ("To face P. ...", "For the Delegates of the Clarendon Press.") are not transcribed.
