# Notes: part1-ch13, Chapter XIII. Electrostatic instruments

PDF 294-327, printed pages 254-287, Arts. 207-229.  Transcribed with the pdf-to-pretext skill
(21ef988), one entry only.

## What was done

- Pass 1: read the OCR text (`./scan pagetext`) and every page image; manifest in
  `manifest.md`.
- Pass 2: prose from the OCR checked line by line against the page images.  All mathematics
  was read from 300-dpi zooms, and from 600-dpi zooms where a letter needed settling (zooms
  are in `zoom/`).  Four figures cropped (`assets/part1-ch13-figure-17` ... `-20`) with
  descriptions.  Page comments `<!-- page N (PDF M) -->` at every printed page.
- Pass 3: `./scan validate` is clean ("references: every one has its target").
- Displays counted page by page against the scan: every page matches (PDF 298: 3; 301: 2;
  302: 3; 304: 2; 305: 3; 306: 1; 309: 2 in the text; 310: 2; 313: 2; 314: 1; 315: 3;
  319: 6; 320: 6; 321: 2; 324: 2; 326: 1; 327: 1).  The five displays of the footnote on
  PDF 309-310 are inline (see Judgments).

## Structure and conventions followed

- Articles are `section`s with `<title/>` or the italic subheading printed before them, as
  in part1-ch1.  Subheadings inside an article (Art. 223 "Theory of the Proof Plane.",
  Art. 228 "The Guard-ring Accumulator.") are titled `paragraphs`.  Art. 223 takes the
  small-capital group heading as its title, again as ch. I does (PDF 317).
- References to Arts. in part1-ch1 (32, 38) and to "Chapter I" are `xref`s, since that file
  holds the targets.  Other cross-entry references carry `<!-- XREF: ... -->`: Arts. 93
  (part1-ch3), 124, 127 (part1-ch8), 168, 175 (part1-ch11), 197, 198, 201, 202
  (part1-ch12).  Art. 225 (footnote, PDF 309) is an `xref` within the entry.  "Fig. XX, at
  the end of Vol. II" (PDF 320) and "Part IV" (PDF 321) are marked as outside this book.

## Renumbered divisions

None.

## Judgments a reviewer should check

1. **Introduction subheading (PDF 294).**  PreTeXt allows neither a `title` nor a
   `paragraphs` in an `introduction`, so "On Electrostatic Instruments." is an italic line
   (`<p><em>…</em></p>`) at the head of the introduction.
2. **Footnote with displays (PDF 309-310).**  The footnote on `A = ½π(R²+R′²)*` prints five
   displayed formulas; `fn` cannot hold `md`, so they are inline `m` in their places, with
   a comment.  The footnote mark is printed inside the display, after `(R²+R′²)`; the `fn`
   hangs just after the `md`, with a comment.
3. **α against a.**  Read by shape at 300-600 dpi (conventions: α is a closed bowl, no
   hook at its top left):
   - α: footnote PDF 309-310 (`α/(D+α)`, `α = B log_e 2/π`, `α = 0.220635 (R′−R)`); PDF 313
     (`a = a₀ − αθ`, `b = b₀ + αθ`, `p = p₀ − αθ`, `q = q₀ + αθ`, and every α in the
     derivation of Θ); PDF 319 (radii α and β of the two spheres, and all the displays);
     PDF 324 (`α/(A+α)` and "α a quantity which cannot exceed…"); label α in Fig. 20.
   - a: PDF 301-302 (capacities a, a′); PDF 304-306 (radius a of the torsion-arm, a₁);
     PDF 320-321 (radius a of the disks); PDF 327 (thickness a).
   - **One exception, PDF 320:** "for values of r considerably less than α," prints the Greek
     α (600-dpi zoom `zoom/p320c.png`; compare `zoom/p320e.png`, "much less than a," one
     line above, with the hook), although the radius a is meant.  Kept as α with a comment.
4. **Table of connexions (PDF 326)** is one `md` with six rows, the row labels (1)-(6) as
   `\text{(1)}` at the left (they name the steps of the list above, not equations), the
   "vertical stroke" of insulation as `\mid`, and the rows aligned on the middle sign.
5. **Faint marks kept at their sensible reading, with comments:** the point after "Sir W"
   on PDF 297 (looks like a broken comma); the blotted "ll" of "will" on PDF 316; the final
   mark of the chapter on PDF 327 ("unity," could be a comma; set as a full stop).
6. **Fig. 17 is printed with the number 17 a second time** (the first is in ch. XII,
   PDF 273).  It's recorded in the figure's comment; the build numbers it itself.
7. Figure descriptions are mine; the figures print no captions, only "Fig. N." (the crops
   leave that label out).

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 298: "let the potential of A and O be U" and "change the potential of A and O" —
  printed O where the context (A connected with D) wants D; "the charge on A and C be x"
  likewise.  "a charge −QV from C to D" has no prime on Q, though Q′ follows.
- PDF 298: the expressions for Uₙ and Vₙ lack the factor ½ that the preceding equations
  imply.  As printed.
- PDF 301: "If when P comes within C its coefficient of induction on C is −C′": printed
  without primes on the two Cs (the regenerator C′ is meant).
- PDF 302: `−(A′V′ + BV)/(A′ + a′)` as printed.
- PDF 304: `M = (1/4π²) I T²` as printed (dimensionally 4π²I/T² is expected).
- PDF 305: the charges are named E₁ and E₂, but the formulas use E E₁ and "between E and
  this image".
- PDF 306: footnote "*Phil Trans.* 1834." with no point after "Phil".
- PDF 324: "A the distance between A and C" (the letter A used for both).
- PDF 325: step (3) "and A′ from B′ and C′": C′ printed, where C would be expected.

None of these were corrected.  The errata leaf (PDF 35-36) was not applied (project rule).

## OCR errors corrected from the image (not misprints)

"Electrostatie", "Coulombé's", "Coulomh's", "!atter", "and.that", "nu/Z", "Jaid",
"wil" (blotted print), "must, be", "into, the", "foree", "ease" (for "case"), "faeaiee"
(modify), "agprendied" (suspended), "Aceumulators", "deseribed", the electroscope letter
read as "L"/"Z" (it is E), and all the mathematics.

## Conventions to add

- An unnumbered italic subheading over a chapter's opening paragraphs (before the first
  article) is an italic line `<p><em>…</em></p>` at the head of the `introduction`.
- Displays inside a footnote are written as inline `m`, with a comment, since `fn` takes no
  `md`.
- A footnote mark printed inside a display hangs on the `fn` placed right after the `md`,
  with a comment saying where the mark stands.
- Maxwell's "vertical stroke" for insulation in connexion schemes is `\mid`.
- A bar over a letter (V̄, PDF 315) is `\overline{V}`.
- The degree sign in text is `<degree/>` (PreTeXt's validation asks for it).

## Nothing unreadable
