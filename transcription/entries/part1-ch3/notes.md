# Notes: part1-ch3, Chapter III, Systems of conductors

Printed pp. 88-97, PDF 126-135. Arts. 84-94. The chapter starts at the head of PDF 126 and ends at the foot of PDF 135 (signature "VOL. I. H" left out). Chapter IV begins on PDF 136.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 126 135`); manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against the page images; all mathematics read from 300-dpi zooms (in `zoom/`). Structure follows part1-ch1 and part1-ch2: each article is a `section` (`part1-ch3-art-84` ... `-art-94`), titled by the italic subheading printed before it, or `<title/>` when there is none. The subheading "Dimensions of these Coefficients", printed inside Art. 87, is a titled `paragraphs`.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Counts

- 11 sections (Arts. 84-94), 1 `paragraphs`.
- 5 theorems: Theorems I-IV (titles "I" to "IV"), and the statement "due to Green" (Art. 89).
- Numbered displays (1)-(16) as `number="yes"` (`part1-ch3-eq-1` ... `-eq-16`). The printed run 1-16 is unbroken, so PreTeXt's 3.1-3.16 follow the same order. (1) and (2) are systems of five lines with one number each, set as one `mrow` holding an `aligned`.
- Unnumbered displays on each page: PDF 126: 2; 127: 5; 128: 0 (+2 numbered); 129: 5; 130: 5; 131: 0; 132: 0 (+6 numbered); 133: 0 (+8 numbered); 134: 5; 135: 3 (the two lines `F : F' :: ...` joined by "or" are one `md` with two `mrow`s). These match the file.
- No figures, no footnotes, no macros added.

## Cross-references

- "Art. 70" (PDF 129) → `xref` to `part1-ch2-art-70` (exists).
- "equations (1), Art. 86" (PDF 129), "equations (2)" (PDF 130), "Art. 92", "Art. 93" (PDF 133) → `xref`s inside this chapter, `text="custom"` with the printed label.
- "Green's Functions" (PDF 130) is a forward mention with no number. Left as plain text.

## Looks wrong in the original (kept as printed; each checked on a zoom)

- PDF 127: "the potentials due to E_2 on A_2 will be". You might expect "on A_1, A_2, …", but this is what the page prints.
- PDF 130, Art. 89: the first case gives `E_s = q_{rs} V_r` and `n_{rs} = -q_{rs}/q_{rr}`, but the second case gives `V_r = -(q_{rs}/q_{rr}) V_s = n_{rs} V_s`. Taken together the signs disagree. Kept as printed.
- PDF 131, Art. 91: "The number of lines of force which issue from A_r is p_rr". The charge just named is q_rr; the page clearly prints p. Kept, with a comment.
- PDF 132, Art. 92: "let Φ be the the component" (the word is doubled). Kept.
- PDF 133, (10): `Σ_r (p_{ar} q_{ar}) = 1`, with subscripts as printed.

## Faint or broken marks (sensible reading kept, with a comment)

- PDF 127, Art. 86: the last potential in "V_1, V_2, … V_n" is printed with a broken V (it looks like I_n). Read as V_n.
- PDF 128, (2), last line: "q_{ns} V_s", again with a broken V (it looks like I_s). Read as V_s.
- PDF 135: "displaced · in", a speck between the two words. Ignored.

## Judgments for the reviewer

- Title: kept the placeholder's sentence case "Systems of conductors", as part1-ch2 does. The page prints "SYSTEMS OF CONDUCTORS." in capitals.
- PDF 130: Green's statement ("If a charge unity, placed on the conductor A_0 …") is printed in roman as an ordinary paragraph after "the important theorem, due to Green :—". Following the standing rule, it is marked up as an untitled `theorem` (`part1-ch3-theorem-green`). PreTeXt therefore numbers it between Theorems II and III (3.3), and III and IV become 3.4 and 3.5 (the titles "III" and "IV" are kept). Its closing display `n_1V_1 + n_2V_2 + &c.` is inside the statement.
- PDF 129: the two roman statements introduced by ":—" ("The potential of A_s due to a unit charge …", and "The potential at any point A_s …") are not called theorems in the text, so they are left as paragraphs.
- No proof is printed after any theorem, so the arguments are plain paragraphs, not `proof`.
- The words "Hence" (PDF 130), "or" and "Here" (PDF 132), which stand at the left of display lines, are set as prose before the display. The "or" between the two `F : F'` proportions (PDF 135) stays inside the display as `\text{or}`, because the two lines are aligned on `::`.
- The rows of dashes inside systems (1) and (2) (they stand for omitted rows) are written as seven `\text{-}` separated by `\qquad`.
- Σ (upright capital sigma used as summation sign with index subscripts, `Σ_r`, `Σ_1^t`) is written `\Sigma`, as printed, not `\sum`. In "E_r = Σ_1^t (V_t q_rt)" (PDF 132) the t is printed above and the 1 below, as transcribed.
- `d` in dQ/dφ, dp_rs/dφ is the ordinary italic d, and δ is used only in δQ, δφ, δE_r. Each was read on a zoom.
- Proportions are written `a : b :: c : d`.

## Conventions to add

- Proportion sign: `E : E' :: LV : L'V'` (plain colons; `::` for "as").
- Systems printed with rows of spaced dashes for omitted rows: one `mrow` with `aligned`, each dash row `\amp \text{-}\qquad\text{-}…`.
- Upright Σ used as a summation sign with subscript indices: `\Sigma_r`, not `\sum`.

## Renumbered divisions

None.

## Unreadable

None.
