# Notes: part1-ch11

Entry: Chapter XI "Theory of electric images and electric inversion" (Arts. 155-181), printed pp. 191-225,
PDF 231-265. File: `source/entries/part1-ch11.ptx`. Manifest: `manifest.md` in this folder.

## What was done

- Pass 1: read the OCR text and each page image of PDF 231-265. Listed the articles, subheadings,
  equations, footnotes and figures in `manifest.md`.
- Pass 2: wrote the whole entry, from the chapter heading (PDF 231) to the end of Art. 181 (PDF 265; the
  rest of that page is blank, and Chapter XII starts on PDF 266). The prose comes from the OCR, checked
  against the page images. Every display and every place where a or α, primes or exponents mattered was
  read from zooms (300 dpi; 400-900 dpi for the a/α letters on PDF 241, 247-251, 254, 256, 258). There is a
  page comment `<!-- page N (PDF N+40) -->` at each page start, inside the paragraph or display where a
  page breaks mid-sentence.
- Figures: cropped Figs. 7, 7 (again), 8-16 (`assets/part1-ch11-figure-1` ... `-11`), checked each
  crop and left out the "Fig. N." label. Each has a written description and an empty caption, as in the
  preliminary entry. None is redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, page by page, matches the scan (125 `md` in all): PDF 232:4, 234:4, 235:6, 236:4, 237:3,
  238:5, 239:3, 240:7, 241:1, 242:4, 243:4, 245:1, 246:2, 247:2, 248:2, 249:8, 250:5, 251:2, 252:3, 253:4,
  254:11, 255:4, 256:6, 257:8, 258:4, 259:1, 260:8, 261:1, 262:2, 263:1, 264:3, 265:2. PDF 231, 233, 244
  have none.
- No macros added to `main.ptx`.

## Structure (judgments for the reviewer)

- Articles are `section`s with `<title/>`, or with the italic subheading printed just above them as title,
  following the preliminary entry's notes. Three subheadings printed inside articles are titled
  `paragraphs` (Art. 177, PDF 262; Art. 178, PDF 262 and 263).
- PDF 247: the subheading reads "Case of Two Spheres cutting Orthogonally. See Fig. IV at the end of this
  volume." The first sentence is the section title; "See Fig. IV at the end of this volume." is kept as a
  paragraph at the head of Art. 168 so that it can carry its XREF comment (a title cannot hold one).
- PDF 233, Art. 157: the run-in italic "Definition of an Electrical Image." became a `definition` titled
  "Electrical Image" holding the first paragraph (standing rule: a statement set as a block is marked up
  as one). PreTeXt adds "Definition 11.1"; the original prints no number.
- Displays set in the text column beside a figure (eq. (1) on PDF 232; "OA.OA' = R² = OB.OB'" and
  "AB : A'B' :: ..." on PDF 240) are `md`. Fractions at the end of a text line with words before them
  ("−e, or 4πaC/AD.Ad", PDF 236; "plane of intersection, is −1/√...", PDF 250; "If E = ...", PDF 238) are
  displays too; "Also AP = .../..., so that" (PDF 250), with text on both sides, is inline.
- Eq. (18), PDF 240: four lines under one brace with one label; written as one numbered `mrow` holding
  `\left.\begin{gathered}...\end{gathered}\right\}`.
- Eqs. (11), (12), (13): two-line displays labelled on the second line; the label is on the second `mrow`.
- Lists "(1) ... (3)" (PDF 237) and "(1) ... (4)" (PDF 246) are `ol marker="(1)"`. The cases "(1) ...
  (4)" of Art. 168 (PDF 247-248), each a paragraph with displays or a long sentence, are kept as numbered
  paragraphs.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Arts. 155-181 | sections 1-27 of Chapter 11 (PreTeXt numbers 11.1-11.27) | part1-ch11-art-155 ... part1-ch11-art-181 |

Other entries' "Art. N" references for 155 ≤ N ≤ 181 should point to `part1-ch11-art-N`. Equations
(1)-(26) are `part1-ch11-eq-A-N`, A being the article they are printed in (e.g. (10) is
`part1-ch11-eq-160-10`; the errata's XREF to "Art. 160, equation (10)" can use it).

## References

- To other entries: Art. 80 → part1-ch2 (PDF 234, 235); Art. 92 → part1-ch3 (PDF 237); Art. 85 →
  part1-ch3 (PDF 257); Arts. 92, 93 → part1-ch3 (PDF 258); Art. 150 → part1-ch10 (footnote, PDF 261);
  Figs. I, II, IV → plates (PDF 232, 238, 247). All written as printed with `<!-- XREF: ... -->`.
- "Chapter IV" (PDF 232) is an `xref` to `part1-ch4` with the printed words as custom text.
- Within the entry: "Figure 7" (PDF 232, to the first Fig. 7), "Art. 156" (PDF 238), "Art. 158"
  (PDF 243), "equation (6)" (PDF 235), "the figure (11)" (PDF 245), "Fig. 12", "Fig. 13", "Fig. 14" are
  xrefs with custom text.

## a and α (read by shape, per conventions.md)

Settled on zooms (italic a with top hook and stem; α a round bowl with tail): 
- PDF 241, Art. 163: distances a, a′ (a); radii α, α′; eq. (19).
- PDF 247-249, Art. 168: AD = α, BD = β and every charge/radius α; OA = a, OB = b. PDF 249: in
  c′² = (a′²β′² + b′²α′² − α′²β′²)/(α′²+β′²) the first letter is a, the others α (900 dpi).
- PDF 250-251, Arts. 169-170: radii α, β, γ, δ; "−α/a" (α radius, a distance).
- PDF 254-258, Arts. 172-174: α = log O′A/OA (with β); "sin h.α = k/a", "u = 2α", sinh(sϖ − α);
  "a charge a" and "substitute a or k/sin hα" (a is the radius); "(sc − a cos hβ)" a, "(sc + b cos hα)" α.
- The figures of Art. 156 (PDF 232, 234) label the radius CP with a letter shaped like α, though the text
  calls the radius a; the descriptions say "a (drawn like alpha)".
No a/α remains unsettled.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 237, eq. (10): the last term is printed e²a³/f(f² − a²) (600 dpi); the algebra gives e a³. The
  errata leaf (errata entry) replaces the whole equation.
- PDF 239, Art. 161: "produce AD to B so that DB = AB" (sense: DB = AD).
- PDF 249: in "−α′β′/√(α² + β²) · 1/c′" the radical has no primes.
- PDF 252: "Q′_s = Pe^{sϖ−u}" has no minus sign, though the Q's are said to be negative.
- PDF 254: "u(Q₀) = log O′Q/OQ" without the subscript on Q.
- PDF 249, "AC : CB :: α′² : β′²" without primes on A, B, C.
- PDF 260: "a log_e 2 = 1.0986 a" (log_e 2 = 0.6931; 1.0986 is log_e 3).
- PDF 263, Art. 179: "V = 2πρ′/f" (f in the denominator; the sense requires 2πρ′f).
- The errata leaf also corrects p. 196 l. 27 (the charges "−e a/f₁, −e a/f₂", printed with e) and
  p. 215 l. 4 (√2k for √2·k); both are transcribed as printed. It deletes "either" on p. 204 (kept).

## Typographic differences

- Footnote on PDF 240: its mark * is printed in front of the label (18) of the display. The `fn` is
  attached to "then", just before the display, with a comment.
- Footnote on PDF 255: the mark follows the last line of the display, before its full stop; the `fn` is
  placed right after the `md`, before the full stop. The footnote's two paragraphs and its displayed pair
  of formulae (2 cos hu = ..., 2 sin hu = ...) are run into one paragraph with inline math, since a
  PreTeXt `fn` holds neither paragraphs nor displays.
- "Fig. 7" is printed twice (PDF 232 and 234, the same drawing); both figures are kept
  (`part1-ch11-fig-7a`, `-7b`). PreTeXt numbers them as two figures.
- Figures were beside the text; here each follows the paragraph that introduces it.
- Hyperbolic functions are kept in Maxwell's form `\sin hu`, `\cos h(u + 2s\varpi)`, `\cot hu`,
  `\operatorname{cosec} h^2 u`, not modernised to `\sinh`.
- Sums printed with limits beside the sign (s=∞ above, s=0 below) are `\sum_{s=0}^{s=\infty}`.
- Hyphens at line ends resolved by the entry's own spellings (equipotential, influencing, orthogonally,
  surface-density kept hyphenated as it is mid-line, re-entering, non-intersecting, well-known).

## Faint marks (no question for a person)

- PDF 250: a speck before the comma after the display "+1/√(1/α² + 1/β² + 1/γ²)"; read as ",".
- PDF 255: a speck after the footnote star in the ξ display ("*." printed as "*:"); read as ".".

## Conventions to add

1. **Hyperbolic functions**: keep Maxwell's "sin h u", "cos h u", "cot h u", "cosec h u" as
   `\sin hu`, `\cos hu`, `\cot hu`, `\operatorname{cosec} hu` (not `\sinh`). (PDF 254-258)
2. **ϖ** (pi-shaped omega, used for the dipolar parameter): `\varpi`. (PDF 252-258)
3. **Old proportion** "A : B :: C : D": written `A : B :: C : D`. (PDF 232, 240)
4. **cosec**: `\operatorname{cosec}`. (PDF 255)
5. **A display carrying a footnote mark**: put the `fn` immediately after the `md` (or on the word before
   it), with an Original comment.

## Unreadable

Nothing.
