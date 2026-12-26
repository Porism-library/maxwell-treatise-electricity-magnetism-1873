# Notes: entry `plates` (PDF 467-494)

## What was done

- Read every page of the entry: divider leaf (PDF 467, verso 468 blank) and the thirteen plates
  Figs. I-XIII on the rectos PDF 469-493 (versos PDF 470-494 blank; the OCR's "set sideways" lines
  on PDF 480 and 494 are show-through of the stamp, nothing printed).
- Read every heading, caption and legend on zooms (300-600 dpi); the OCR of the engraved script
  is useless and was not used for the wording.
- Cropped each drawing with `./scan crop` into `assets/plates-figure-1` ... `-13` (boxes in
  manifest.md), checked crops for Figs. II, III and XIII and widened II and III.
- Wrote `source/entries/plates.ptx`: an `appendix` holding, per plate, a page comment, a paragraph
  "Art. n." whose number is an `xref` to that article's section (all targets exist), and a `figure`
  (`plates-figure-N`) with the engraved caption and legend as its caption, the crop, and a
  `description`. Not redrawn.
- `./scan validate`: clean; every reference has its target.

## Judgments for the reviewer

1. **Layout of each plate** (all pages). The printed heading "Fig. N. / Art. n." stands above the
   drawing. The numeral is kept only in `<!-- Original: Fig. N -->` (PreTeXt numbers the figures
   A.1 ...); "Art. n." is kept as a short paragraph just before the figure, with an `xref`. A
   reviewer may prefer the article reference inside the caption.
2. **Legends joined into the caption** (PDF 469, 471, 473, 475, 479, 481, 483). The legend lines
   below each caption (e.g. "A = 20. B = 5. P, Point of Equilibrium. AP = ⅔ AB.") are appended to
   the caption, separated by spaces, since a caption holds no line breaks. Fig. II's four legend
   lines (PDF 471) are recorded line by line in a comment.
3. **Final full stop of the caption dropped**, following the plate of Fig. 6 in part1-ch7
   (which drops it). Internal full stops kept.
4. **Binder's line and imprint not transcribed** ("[Clerk] Maxwell's Electricity, Vol. I." at the
   head, "For the Delegates of the Clarendon Press." at the foot of every plate), as in part1-ch7.
   Signature "VOL. I." on the divider likewise.
5. **Fig. VI, *s* or σ** (PDF 479). The legend's letter is an engraved script *s* (closed loop,
   no flag at the top as σ has), zoomed at 600 dpi; the same form appears in Fig. VIII (PDF 483).
   Transcribed `s`. part1-ch9, Art. 143, writes σ = 1 for this plate. Raised here because the two
   disagree; the plate itself is clear.
6. **Fig. II, "Ψ = 0.1"** (PDF 471): decimal point on the line; a small raised speck after the "1"
   read as no mark (comment in the file). "thus" is followed by a short engraved dotted line,
   rendered as a run of full stops.
7. **Stray marks**: "Art 143." on Fig. V (PDF 477) with the full stop after "Art" faint or missing,
   read as "Art."; "Art. . 202." on Fig. XII (PDF 491), stray dot not transcribed; a speck after
   "Harmonic" on Fig. VIII (PDF 483). All commented in the file.
8. **Page comments** use `page [unnumbered] (PDF N)`, since the page map gives the plates no
   printed numbers.
9. **Image widths** are chosen so that each plate fills most of the text width (crop width
   against the plate page); not measured against a text block, since the plates have none.
10. The library's perforated stamp "UNIV. OF CALIFORNIA" reaches into the lower right of several
    drawings (Figs. I-III, V) and stays in the crops.

## Looks wrong in the original (kept as printed)

- No full stop after "B = −5" and "AP = 2 AB" (Fig. II, PDF 471), after "i = 4" (Fig. VIII,
  PDF 483), after "Fig XIII" and "Art 203" heading items (PDF 493; heading in comments only); "Fig
  III." without a stop after "Fig" (PDF 473, comment only).
- Fig. VI's *s* = 1 against σ = 1 in Art. 143 (see judgment 5).

## Unreadable

Nothing.

## Renumbered divisions

None (the appendix has no subdivisions). The figures are renumbered by PreTeXt: Fig. I-XIII
become the appendix's figures 1-13, `xml:id` `plates-figure-1` ... `plates-figure-13`, matching
the `<!-- XREF: plates, Fig. N -->` comments in part1-ch7, ch9, ch10, ch11 and ch12.

## Conventions to add

- Plates: the binder's head line and the "For the Delegates of the Clarendon Press." imprint are
  not transcribed (already the practice in part1-ch7).
- Script *s* in the engraved legends of the plates is `s`.
