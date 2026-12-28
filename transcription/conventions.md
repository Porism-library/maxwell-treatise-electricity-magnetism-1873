# Transcription conventions: A treatise on electricity and magnetism

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/maxwell-treatise-electricity-magnetism-1873-glyphs.png`.

## Glyphs

- **a / α**: Cannot be told apart reliably at this resolution. In this typeface the Greek α is a round italic bowl with a short tail at lower right, almost the same as italic a; at 150 dpi α looks only slightly rounder and heavier. Tesseract reads both as 'a'. Context usually decides (α appears with β, γ, as an angle, or in Greek-letter series), but a reviewer should confirm. Write: `a, \alpha`. (see PDF 248, 222) **Settled (pilot review):** zoomed to 300 dpi the two differ: italic a has a curved hook at its top left and a stem on the right, like a small roman a set slanting (`x+a, x+na`, PDF 46); α is a closed round bowl with no stem and only a short open tail at lower right (`d\alpha`, `d\beta\,d\alpha`, PDF 64). Read each letter by that shape (zoom it if in doubt) and use context (pairing with β, γ; angles) only to confirm. Do not flag letters whose shape is clear.
- **v / ν**: Italic v has a rounded bottom and its right arm curls back into a small hook at the top; ν (used for the normal to a surface) comes to a pointed foot, with a straight left stroke and a curved right stroke. Write: `v, \nu`. (see PDF 120, 121, 138)
- **p / ρ**: Italic p has a slanted stem that runs below the line with a serif foot, and a bowl to the right of the stem; ρ is a round bowl with a tail running straight down from its left side, without a serif. Write: `p, \rho`. (see PDF 120, 201)
- **o / σ**: σ has a horizontal flag running out to the right from the top of the bowl; o (rare as a letter in formulae) is a plain closed oval. Write: `o, \sigma`. (see PDF 120)
- **Fraktur capitals (vectors)**: Vectors are German black-letter capitals; \mathfrak{D} (displacement) and \mathfrak{E} (electromotive force) are the commonest. Read each letter by its Fraktur shape (C and E look alike: \mathfrak{E} has the middle bar) and write \mathfrak{...}. Write: `\mathfrak{D}, \mathfrak{E}`. (see PDF 108, 171)
- **factorial sign**: The factorial of i is printed with the old sign, a vertical bar at the left of the number and a rule under it. Write it with the macro `\lfact` of `source/main.ptx`, which draws the bar and the rule as one corner (`\lfact{i}`, `\lfact{i-2s}`); do not change it to i!. Write: `\lfact{i}`. (see PDF 201, 202)
- **points for multiplication**: a point between numbers means "times" (1.3.5, 2.2.4.4), with space around it. Write: `1\mathbin{.}3\mathbin{.}5`. Points between subscripts (A_{i.0}) only separate them and stay plain. (see PDF 203, 204)

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
