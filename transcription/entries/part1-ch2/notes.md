# Notes: part1-ch2, Chapter II, Elementary mathematical theory of statical electricity

PDF 104-125 (printed pp. 66-87), Arts. 63-83. File: `source/entries/part1-ch2.ptx`.

## What was done

- Pass 1: read every page image beside `./scan pagetext`; wrote `manifest.md`.
- Pass 2: transcribed the chapter article by article. Prose comes from the OCR, checked line by line against the page image. All mathematics is read from the image, with zooms at 300 dpi (600 dpi for the e/ε question on PDF 115, the pencil marks on PDF 121, and the Greek footnote on PDF 123). Structure follows part1-ch1: each article is a `section`; a subheading above an article is its title; a subheading inside one is a titled `paragraphs`; the small-capital group heading "On Electric Density" titles Art. 64.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan, and they agree (PDF 105: 1, 106: 2, 107: 2, 108: 2, 109: 4, 110: 5, 111: 6, 112: 4, 114: 11 lines, 115: 3, 116: 6, 117: 5, 118: 5, 119: (5)-(15), 120: (16)-(27), 121: (28)-(33), 122: 1, 123: 1, 124: 3, 125: 4 lines).
- No figures, no new macros, and `main.ptx` is unchanged.

## Looks wrong in the original (kept as printed)

- **PDF 115, Art. 75**, the display "∬ R cos e dS = ∭(...)": the page has an italic *e* after "cos", where the display above and the same formula in Art. 77 (PDF 117) have ε. Zoomed at 600 dpi, it is clearly a roman-alphabet italic e. Transcribed `\cos e`, with a comment.
- **PDF 110, Art. 71** opens with the roman sentence "Expressions for the Resultant Force and its components in terms of the Potential.", which is set like body text but reads as a heading. It is kept as the first paragraph of an untitled article. A reviewer may prefer to make it the article's title.

## Judgments for the reviewer

- **The old vinculum squares** (PDF 111, Art. 71, the display for R; PDF 118, eq. (3)) are printed as a bar over the fraction dV/dx with a vertical rule at its right before the index 2. I wrote them as `\left(\frac{dV}{dx}\right)^2`, which means the same, under "clarity over exact typography", with a comment at each. See "Conventions to add".
- **Pencil marks** (PDF 118-121): a reader has struck through R in (3), (6), (8) and (17)-(22), added primes to V₁ and written "dν" after dx² in (28)-(31), inserted a minus before the integral in (29), and written "/N" in the margin. None of them is transcribed. Only the printed text is: (28)-(30) read d²V₁/dx², and (29) reads "X = ∭".
- **ν rather than v** for the thickness of the stratum and for the normals (Arts. 78, 79, 83; PDF 118-125): the glyph has the pointed foot that conventions.md gives for ν, compared on zooms of (5), (22), (25) and PDF 124.
- **ε** (lunate epsilon) is the angle in Arts. 69, 71, 75, 76, 78 and is written `\epsilon`.
- **Definitions**: the run-in italic "Definition." (PDF 105 twice, 108) and "Definition of Potential." (PDF 110) are `definition` blocks. The last has the title "Potential", so the build shows "Definition 2.n (Potential)"; the printed words are in the Original comment.
- **Art. 80** opens with an italic statement that has no heading. It is a `theorem` block, as the standing rules require.
- **"Corollary."** (PDF 117) is a `corollary` inside Art. 76; the running head over it reads 77, but Art. 77 begins further down the page.
- **Eq. (12)** is three lines joined by a right brace under one number: one numbered `mrow` holding `\left.\begin{aligned}...\end{aligned}\right\}`.
- **(10)-(11)** and **(31)-(32)** are each set as one `md` with two numbered `mrow`s, since the page sets them consecutively with no words between.
- **The sextuple integral** (PDF 107) is written `\iiint\!\!\iiint`.
- **The Greek word** in the footnote on PDF 123 is "σωλήν", read at 487 dpi (acute on the η), and typed as Unicode text.
- **Faint marks, kept at their sensible reading:** a speck after "The" at the start of the second paragraph (PDF 104); a speck after V′ in (16) (PDF 120); "potential has" with a dot between the words (PDF 118).
- **"Multiplying both sides by p and differentiating ... V = 2πσa{...}"** (PDF 114) is transcribed as printed.

## References

- Art. 6, 16, 17, 21, 26 → `xref` to `preliminary-measurement-art-N`. Art. 39 → `part1-ch1-art-39`.
- "Experiment VII (p. 34)" (PDF 113) → both `xref` to `part1-ch1-art-32`, the article that holds Experiment VII on p. 34.
- Arts. 64, 68, 71, 74, 75 and eq. (12) → `xref`s within the entry.
- "Faraday uses (3271)" (PDF 123) refers to a paragraph of Faraday's *Experimental Researches*. It is outside the book and is left as text.

## Renumbered divisions

None.

## Conventions to add

- **Old vinculum square** (a bar over an expression with a vertical rule at its right, then the index): write it with parentheses, `\left(\frac{dV}{dx}\right)^2`. (PDF 111, 118)
- **Lunate epsilon as an angle**: `\epsilon`. (PDF 109, 115, 116)
- **"&c." inside a formula**: `\text{\&amp;c.}`. (preliminary-measurement writes `\&amp;c.` without `\text`. Either renders; the book could pick one.)
