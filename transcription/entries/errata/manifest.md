# Manifest: errata (Errata. Vol. I.), PDF 35-36

## 1. Front matter

Heading "ERRATA. VOL. I." at the top of PDF 35; no author, no date. Inserted leaf after the
contents, outside the book's pagination; it prints its own page numbers 1 (PDF 35, top right)
and 2 (PDF 36, top left), and the running head "ERRATA. VOL. I." on PDF 36. Root element
`preface`, `xml:id="errata"`.

## 2. Divisions

None. A list of errata, one paragraph per erratum, with two indented passages to be substituted
or inserted (`blockquote`): `errata-p26-substitute` (PDF 35) and `errata-p404-insert` (PDF 36).
The first erratum's paragraph is `errata-p26`.

## 3. Numbered items

| printed | page | element | id |
|---|---|---|---|
| (9) | PDF 35 | display in the substituted passage, hand label `\tag{9}` | `errata-eq-9` |

Unnumbered displays: two on PDF 35 (the line integrals), one on PDF 36 (Heaviside's values).
Displays per page: PDF 35, 3; PDF 36, 1.

## 4. Numbering

The one label, (9), is the label of the equation of Art. 24 (entry `preliminary-measurement`)
that the passage replaces; written by hand with `\tag{9}` so that PreTeXt does not number it.

## 5. Macros and notation

No new macros. Old factorial sign `\underline{|i}` (conventions). Mean-square bracket of
p. 356: `\overline{\left.\frac{db}{dx}\right|}^{2}`.

## 6. Bibliography

None. One journal named in the text: *Phil. Mag.* (`pubtitle`).

## 7. Figures and tables

None.

## 8. Render risks

`\tag{9}` inside an `mrow`; `\underline{|2s}`; `\overline{\left. ...\right|}`. `<rq/>` for ditto marks.

## 9. Unreadable

Nothing.

## 10. What looks wrong in the original

- PDF 36, p. 404 insertion: the text prints the same italic *a* for the battery's and the
  galvanometer's resistance, where the formula sets *a* and α. Kept as printed.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None.
