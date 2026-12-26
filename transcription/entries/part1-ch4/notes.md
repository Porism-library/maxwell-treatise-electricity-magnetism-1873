# Notes: part1-ch4, Chapter IV. General theorems

Printed pages 98-118, PDF 136-156, Arts. 95-102. From the heading "CHAPTER IV. GENERAL
THEOREMS." (top of PDF 136) to "See Art. 308." (PDF 156, whose lower half is blank).

## What was done

- Pass 1: OCR text of PDF 136-156 read against every page image; manifest in `manifest.md`.
- Pass 2: the entry written in `source/entries/part1-ch4.ptx`. Prose from the OCR, checked
  line by line against the page images. Every display read from 300-dpi zooms (boxes worked out
  from `./scan lines`; the page images shown on screen are scaled, so boxes read off them
  miss). Page comments at each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No figures, no new macros, `main.ptx` not touched.

Display count per PDF page (scan = file): 136: 2, 137: 2, 138: 5, 139: 3, 140: 8, 141: 3,
142: 9, 143: 3, 144: 4, 145: 2, 146: 4, 147: 6, 148: 2, 149: 2, 150: 4, 151: 3, 152: 6,
153: 5, 154: 5, 155: 7, 156: 2. The page prints some displays on the same line as a few
words of text ("where", "we have also", "or", "and", "Hence", "and we had before",
"by Art. 85,"). They are set as displays, with the words in the prose before them.

## Structure

- Each article is a `section`. Arts. 95, 97, 98 and 99 have no subheading and get `<title/>`.
  Arts. 96, 100, 101 and 102 take their italic subheadings as titles. The subheadings inside
  Arts. 100 and 102 are titled `paragraphs`.
- The characteristics (1)-(6) of the potential (Art. 96, PDF 137-138) are an `ol marker="(1)"`.
- **Lemma** (Art. 97, run-in italic "Lemma.", PDF 138) is a `lemma`. Its statement ends with
  "l, m, n, being the direction-cosines of the surface." The argument after it is plain
  paragraphs, since no "Proof" is printed. "Case 1." and "Case 2." are titled `paragraphs`.
- **Thomson's theorem** (Art. 98, PDF 141-142) is in roman type with no heading, but a centred
  italic "Proof." follows it, so it is a `theorem` (no title) with a `proof` inside it. The
  statement runs from "Let a, b, c be any functions" to (11). The proof ends at "...to determine
  them." (PDF 143).
- **Corollary I, Corollary II** are `corollary` blocks with no title (book numbering). The
  printed Roman numerals are in the Original comments. The statement of Corollary II ends at
  "...in the following cases." Its Cases 1-3 (each a condition, then a "For ..." argument)
  follow as titled `paragraphs`. **Note.—** (PDF 145) is a `note`.
- **Judgment, Art. 102 (PDF 153):** its opening ("Let a region be ... Then the integral (2) ...
  has a unique minimum when V satisfies the equation (3) ...") reads like a proposition, but it is
  printed in plain roman with no heading and no "Proof". I left it as plain paragraphs. A
  reviewer may prefer a `theorem`.

## Equations

Chapter-prefixed numbering (book). Every printed number is `number="yes"` with its printed
label in an `Original` comment. The numbering restarts at (1) in Arts. 100, 101 and 102, so the ids are
`part1-ch4-eq-ART-N`. References are `xref text="custom"` with the printed label.

- Restatements printed with the label at the **left** of the formula: (1), (2) on PDF 142;
  (4), (11) on PDF 143; (12) on PDF 144. Each is an unnumbered display with `\text{(1)}\quad`
  at its left, as printed, and an Original comment. Reviewers may prefer another form (an
  `xref` before the display).
- A multi-line display with one number at the end is an `md` whose last `mrow` carries the
  number: Art. 98 (8), (13); Art. 100 (6), (9); Art. 102 (5), (6), (7). (3) and (4) of Art. 101
  are one `md` with two numbered rows, as printed.
- Line breaks changed for width: Art. 98 (13) (printed in two lines, set in three), Art. 102
  (7) (printed in one line, set in two). Both are noted in comments.

## Unreadable

- **PDF 143, eq. (13):** the "8" of "8πQ" is cut off at the page edge, and only a trace is left. I
  supplied it from (9) (8πQ = ∭ ...), which the mathematics requires. It has an `UNREADABLE`
  comment.

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 139: "the values of u and v at the points": a lower-case italic *v*, where the sense
  wants *V*.
- PDF 146, Art. 100 eq. (2): the first operator is d/dy (d/dy K dV/dx). In (1) it is d/dx.
- PDF 145, Case 3: the second condition reads l dU′/dx + m dU′/dy + n dU′/dz = 0, without
  the K of the first condition.
- PDF 148: the volume-integral ∭K(...) is printed without dx dy dz.
- PDF 154: "at the surfaces S, &c. U = 0": a plain S, no suffix. PDF 156: "E = 0" also has no suffix.

## Judgments for the reviewer

1. **PDF 147, X = y/(x²+y²):** a short stroke stands just left of the fraction bar of X, at the
   bar's level and nearly touching it (zoom at 600 dpi). I read it as the end of the bar, not a
   minus sign. The minus of Y stands clear of its fraction with a space, and the mathematics
   (V = tan⁻¹ y/x, X = −dV/dx) gives X = +y/(x²+y²). It changes the sign, so please check.
2. **PDF 149, footnote †** ("On Vortex Motion," Trans. R. S. Edin.): no dagger is printed in the
   text, and the zoom finds none after "Thomson". I attached the note to "Thomson" (it cites his
   paper) and said so in a comment.
3. **ν for normals** (PDF 138 dν, dν′; PDF 153 (1) and "where ν is a normal"; PDF 154 dV₀/dν):
   written ν by conventions.md and by the glyph's pointed foot on the zooms.
4. **ε** (lunate epsilon, the angle between R and R′, PDF 150-151) is `\epsilon`, as in part1-ch2.
   **κ** for the cyclic constants (PDF 149) is clear on the zoom.
5. **a, b, c** in Thomson's theorem are Latin. They come in a series with b and c, and the
   shapes have the stem of italic a.
6. **Old vinculum squares** (bar over the fraction, rule at its right, then the index): Art. 98
   (13), Art. 100 (11), Art. 102 (2), (5), (7). Each is written `\left(\frac{dV}{dx}\right)^2`,
   with a comment, following part1-ch2's proposed convention.
7. **Spaces before ";" and ":"** ("characteristics :—", "infinite region ;") are old typography
   and are dropped.
8. **Pencil marks** on PDF 151 (carets before "KR" and "KRR′ cos ε", "1/4π" in the margin) are a
   reader's, not printed. They are not transcribed, and a comment marks the place.

## Faint marks kept at their sensible reading

- PDF 153, Art. 102 eq. (1): a speck after "0" ("0`,") is read as "0,".
- PDF 146: a speck before "In the same way" and a dot in "are · to be" are ignored.
- PDF 148: specks in "If we · begin · at" are ignored.

## References

- Art. 21 → `preliminary-measurement-art-21`. Art. 71 → `part1-ch2-art-71`.
- Arts. 85, 86, 87, 88 are in part1-ch3, which is not yet transcribed. Each is printed text plus
  `<!-- XREF: part1-ch3, Art. N -->`.
- Art. 308 → `<!-- XREF: part2-ch8, Art. 308 -->` (part2-ch8 holds Arts. 297-309 by the survey).
- Art. 98, Art. 100, eq. (11) of Art. 100, "Case 1" (Corollary II), and all equation numbers →
  `xref`s within the entry.
- Footnotes: PDF 141 (Cambridge and Dublin Math. Journal), PDF 149 (Helmholtz/Crelle; Thomson),
  PDF 153 (Thomson and Tait, § 526, outside the book, left as text). Journal and book titles
  are `pubtitle`, and quoted paper titles are `sq` (single quotes, as printed).

## Renumbered divisions

None.

## Conventions to add

- **Restated equation with its label at the left** (e.g. "(1) du/dx + ... = 0" repeated in a
  proof): an unnumbered display with `\text{(1)}\quad` before the formula. (PDF 142-144)
- **Old vinculum square** as `\left(...\right)^2` (already proposed by part1-ch2).
- **Lunate ε as an angle**: `\epsilon` (already proposed by part1-ch2).
- **"&c." in formulae**: `\text{\&amp;c.}` (as part1-ch2).
- **Run-in "Note.—"**: a `note` block.
- **An unheaded statement in roman type followed by a printed "Proof."**: a `theorem` with no
  title, with the `proof` inside it.
