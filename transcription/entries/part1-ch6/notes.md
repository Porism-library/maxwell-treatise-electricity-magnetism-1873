# Notes: part1-ch6, Chapter VI, On points and lines of equilibrium

Printed pages 135-141, PDF 173-179. The chapter fills its pages exactly: it starts at
the top of PDF 173 under its own heading, and Chapter VII starts on a new page (PDF 180).

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 172 180`) and wrote
  `manifest.md`.
- Pass 2: wrote `source/entries/part1-ch6.ptx`. The prose comes from the OCR, checked
  sentence by sentence against the page images. The mathematics comes from the images,
  zoomed to 300 dpi (and to 600 dpi for the α's on PDF 176 and the accent on PDF 179).
  There is a page comment at the start of each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Structure: Arts. 112–116 are `section`s with an empty title (`part1-ch6-art-112` …
`-116`), as in part1-ch2. Art. 116 takes as its title the italic subheading printed
above it, "Earnshaw's Theorem". The chapter has no numbered equations, no figures and
no tables. It has 15 displays: PDF 173: 2, 174: 0, 175: 1, 176: 4, 177: 2, 178: 4,
179: 2. I counted the file against these. It has one footnote (PDF 177).

Cross-references: "Art. 76" (PDF 174) → `part1-ch2-art-76`; "Art. 18" (PDF 174) →
`preliminary-measurement-art-18`. Both are `xref text="custom"`. Both targets exist.

No macros were added. No divisions were renumbered.

## Looks wrong in the original (kept as printed)

- PDF 176, the last display (the series for V): the first phase constant is printed α
  with **no subscript**, in cos(θ + α), while the later ones are α₂ and αᵢ. At 600 dpi
  there is no subscript. I kept it as printed and put a comment in the file.

## Judgments for the reviewer

- PDF 176–177, the phase constants α, α₂, αᵢ: at 600 dpi each is a closed round bowl
  with a short tail and no hook at the top, so I wrote α under the conventions'
  shape rule.
- PDF 177: I marked the first sentence of Art. 116 as a `theorem`
  (`part1-ch6-theorem-earnshaw`), because the heading calls it Earnshaw's Theorem.
  No "Proof" is printed, so the argument after it is plain paragraphs. PreTeXt will
  print a "Theorem 6.1" heading, which the original does not have.
- PDF 176: the opening statement of Art. 115 ("If two sheets … at right angles.") is
  printed as an ordinary paragraph with no heading. I left it as a paragraph, not a
  theorem. A reviewer may prefer a `theorem` for consistency with Art. 116.
- PDF 176: "Now H_i = 0": the word "Now" stands at the left of the display's line. I put
  it in the prose before the display.
- PDF 176: the two-line display, Laplace's equation in x, y, z, then "or", then the
  polar form, is two displays with "or" as prose between them.
- PDF 176, 178, 179: small fractions printed in the run of the text (d²V/dz² = 0,
  dM/dr, π/i) are inline `\dfrac`, not displays.
- PDF 175, line 2: a small stray mark after "potential," is not a character. I left it
  out and put a comment in the file.
- PDF 175: "When C becomes equal to V₁ the positive region": the page prints no comma
  after V₁, and none was added.
- PDF 179: "à fortiori" (twice) has a grave accent on the a, confirmed at 600 dpi. It is
  `<em>`, as the page sets it in italic. "diminished" is italic on the page and is `<em>`.
- PDF 177, footnote: the article title in single quotes is `<sq>`, with the comma inside
  the quotes as printed. *Phil. Mag.*, *Natural Philosophy*, *Proc. R. S.* and *Proc.
  R. S. Edin.* are `<pubtitle>`. "§ 780" refers to Thomson and Tait, outside this book,
  so it is plain text.
- Hyphenation at line ends was resolved to the chapter's own forms: "moveable" (PDF 177,
  178), "equilibrium", "electrification". "surface-integral" and "meeting-place" keep
  their hyphens, because the page prints them hyphenated mid-line.

## Unreadable

Nothing.

## Conventions to add

- The nabla of ∇²M (PDF 178) is written `\nabla`.
- "&c." inside a formula is written `\&\text{c.}` (in the XML, `\&amp;\text{c.}`).
