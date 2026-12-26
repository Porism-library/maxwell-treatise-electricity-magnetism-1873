# Notes: part1-ch8, Chapter VIII. Simple cases of electrification

PDF 190–196, printed pp. 150–156, Arts. 124–127.

## What was done

- Pass 1: read every page image beside the OCR text (`./scan pagetext 190 196`), and wrote
  manifest.md. The OCR's "set sideways" blocks on PDF 191 and 192 are ordinary text in the
  wrong order. Nothing is actually set sideways.
- Pass 2: took the prose from the OCR and checked it against the page images. Read every
  display from 300-dpi zooms (in `zoom/`). Cropped Fig. 5.
- Pass 3: `./scan validate` is clean, and every reference has its target. Counted the
  displays on each page against the file: 6, 3, 6, 9, 7, 4, 6, which agree.

## Structure

- Each article is a `section`, as in the other chapters. The italic subheading printed
  before Arts. 124, 125 and 126 is the title of that article. Art. 127 has no subheading
  and so has an empty `<title/>`.
- Fig. 5 (PDF 195) is printed at the foot of Art. 126, just before the heading "127.]". It is
  placed at the start of Art. 127, which cites it. It has no printed caption, only the label.

## Judgments for the reviewer

- **α / a, Art. 127 (PDF 195–196).** The capacities are read as α and β ("α for the capacity
  … β for the same quantity"), and so are α in Q, X, "α = β", αξ, E₃ and the final
  "α = 1/(2 log b/a)". Zoomed, each of these is a closed round bowl with no hook at the top.
  The a of "log b/a" and of "a and b being the radii" has the hooked top of italic a.
- **Displays set at the end of a text line (PDF 196).** "the force is approximately X = α(B−A)C;"
  and "on A will be E₃ = (q₁₃ + α(l+x))V;" each print the formula on the same line as the
  words, set well apart from them, as the capacities on PDF 195 are. Both are transcribed
  as displays and are counted in the totals above.
- **Q on PDF 196.** The words "independent of x;" are printed right-aligned on a second line.
  They are a second `mrow`, which PreTeXt centres.
- **Hyphens at line ends.** "co-/ordinates" (PDF 195) is the word's only appearance in this
  entry. It is joined as "coordinates", which is how part1-ch6 spells it. "surface-/density"
  (PDF 190) keeps its hyphen, because the entry prints "surface-densities" mid-line (PDF 193).
  The others ("elec-trical", "differ-ence", "nu-merically", "hemi-sphere", "in-finite")
  are joined.
- "Capacity" (PDF 192) is capitalised as printed.

## What looks wrong in the original (kept as printed)

Each of these was checked on a zoom. They are signs as the page prints them, not OCR errors.

- PDF 192: "E₁ = (1/4π)(S/c)(B−A) = q(B−A)" and "E₁ = KS/(4πc)(B−A)". On PDF 190,
  σ = (A−B)/(4πc), which would give (A−B). Kept as printed.
- PDF 191 prints (B−A)² in F and (A−B)² in the second line of Q. Because the term is squared,
  the two agree.
- PDF 193: "F = b²/8 · (A−B)²/(b−a)²" has no π in its denominator. πa²p would give
  b²(A−B)²/(8(b−a)²) with no π, so the formula is consistent. Kept.

## Unreadable

None.

## Renumbered divisions

None.

## Conventions to add

- The book's other chapters give the italic subheading before an article to that article
  as its title, and this entry does the same. That is already the practice, but
  conventions.md does not state it.
- ½ and ¼ as coefficients are `\tfrac{1}{2}` and `\tfrac{1}{4}`, as the other entries write them.
