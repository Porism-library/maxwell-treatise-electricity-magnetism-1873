# Notes: part2-ch10, Chapter X, Conduction in dielectrics

PDF 414-427, printed pp. 374-387, Arts. 325-334. The whole chapter is transcribed into `source/entries/part2-ch10.ptx`, from the heading on PDF 414 to the end of Art. 334 at the foot of PDF 427. Chapter XI begins on PDF 428.

## What was done

- Pass 1: read the OCR text of every page and looked at every page image; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked against the page images; every display read from 300-dpi zooms (`zoom/`). Articles are `section`s with empty titles; the three italic subheadings (PDF 415, 416, 425) are the titles of Arts. 326, 328 and 334, as in part1-ch6. Page comments at every page turn.
- Equations: `number="yes"`, printed number in each `Original` comment, ids `part2-ch10-eq-<first article of the run>-<n>` (runs (1)-(12) Arts. 325-326; (1)-(31) Arts. 328-330; (1)-(7) Art. 332). References are `xref text="custom"` with the printed number.
- Display count per page (scan = file): 414: 2; 415: 6; 416: 4; 417: 9; 418: 7; 419: 10; 420: 6 (with (30)-(31) one display of two rows); 421: 0; 422: 3 (see judgments); 423: 3; 424: 6; 425-427: 0.
- Figures: Fig. 25 (PDF 422) cropped as `assets/part2-ch10-figure-1`, Fig. 26 (PDF 425) as `assets/part2-ch10-figure-2`, each with an empty `caption` (the scan prints only "Fig. 25." / "Fig. 26.") and a description. Not redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Cross-references

- "Art. 83" (PDF 414): `xref` to `part1-ch2-art-83`.
- "Art. 126" (PDF 423): `<!-- XREF: part1-ch8, Art. 126 -->` (part1-ch8 has not been transcribed yet).

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 417, eq. (9): `\frac{1}{4\pi k}`, with no suffix on k, where (8) has k_1.
- PDF 424, eq. (5): `\log_e\frac{r_1}{r_2}`; the radii of the sheath are a_1, a_2 in (1) on PDF 423.
- PDF 422: `Q_0 - Q_1 = C_1 P_1`, `Q_1 - Q_2 = C_2 P_2` have suffixed C's, though the text has just said "C the capacity of each".
- PDF 419: "(20) ... by (13)": the reference is printed as (13); kept.

## Judgments for the reviewer

- PDF 414, line 3: a small mark after "consisting" has the shape of a comma ("described as consisting, of electric displacement"). Kept as a comma, with a comment in the file.
- PDF 417, eq. (3): a speck under the equals sign; read as "=" (comment in the file).
- PDF 419, eq. (24): printed on one line that runs into the left margin; set on two `mrow`s with the number on the second (a typographic change, with a comment).
- PDF 418 (10)/(11) and PDF 422 (Q_0 - Q_1 ... / Similarly Q_1 - Q_2 ...): the words "or" and "Similarly" stand at the left of the second line, so each line is its own display with the word as prose between them. The pairs P_1 - P_2 / P_2 - P_3 (PDF 422) and Q_0 - 2Q_1 + Q_2 / Q_1 - 2Q_2 + Q_3 (PDF 423) have no words between them and are each one display of two aligned rows.
- PDF 420: "In this case f_1' = 0, and f_1 = E_0(...)" is set in the text line, not centred, so it is inline maths.
- PDF 421, "electro-" / "chemical" broken at a line end: written "electrochemical", the spelling the book uses elsewhere (23 times closed in the OCR of the volume, against one hyphenated).
- Raised full stops after displays (e.g. (8), (10), (11), (12), PDF 415-416) are full stops.
- p / ρ: ρ in (1)-(5) (PDF 414-415) and ρ_1 in (5) of Art. 332 (PDF 424) have the round bowl and plain tail of ρ; the p's of Art. 328 have the serifed stem of italic p.

## Renumbered divisions

None.

## Conventions to add

- Italic subheadings before an article become that article's `title` (as part1-ch6 already does; not yet in conventions.md).
- Equation ids name the article where the printed run of numbers starts (`<entry>-eq-<article>-<n>`), as part1-ch2 does.
