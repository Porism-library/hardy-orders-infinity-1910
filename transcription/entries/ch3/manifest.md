# Manifest: chapter III, Logarithmico-exponential scales

Printed pages 16-21, PDF pages 30-35. Begins below the end of II. § 10 on p. 16 (PDF 30);
ends on p. 21 (PDF 35) before the heading "IV. Special problems connected with
logarithmico-exponential scales." Source of the words: the Tesseract text layer
(`transcription/original.txt`), read against the page images; mathematics from the images,
zoomed at 300 and 600 dpi (`transcription/entries/ch3/zoom/`).

## 1. Front matter

Chapter heading: "III." above "LOGARITHMICO-EXPONENTIAL SCALES." (capitals, final period).
Title stored as `Logarithmico-exponential scales` (no period). No other front matter.

## 2. Divisions

| original | page (PDF) | element | id |
|---|---|---|---|
| III. (chapter) | 16 (30) | `chapter` | `ch3` (given) |
| 1. | 16 (30) | `section`, empty title | `ch3-art-1` |
| 2. | 17 (31) | `section`, empty title | `ch3-art-2` |
| 3. | 20 (34) | `section`, empty title | `ch3-art-3` |
| 4. | 20 (34) | `section`, empty title | `ch3-art-4` |

## 3. Numbered and unnumbered items

| original | page (PDF) | class | id |
|---|---|---|---|
| unnumbered "Theorem." (bold run-in head, italic statement) | 18 (32) | `theorem` | `ch3-theorem-l-functions` |
| "Another interesting theorem is: *if f is any L-function ...*" (italic, inside running text, no head) | 20 (34) | `theorem` (changed after review; see notes) | `ch3-theorem-exponential-logarithm-bounds` |
| footnote * (Course of pure mathematics) | 16 (30) | `fn` | none |
| footnote * (Liouville, tract No. 2) | 18 (32) | `fn` | none |
| footnote * (implicit function theorem, W. H. Young) | 19 (33) | `fn` | none |
| footnote † (Rolle's theorem) | 19 (33) | `fn` | none |

No numbered equations. Displays unnumbered (`md`). The scales labelled (E) and (L) on
p. 17 carry their label at the left of the display; written inside the `md` as `(E)\qquad`.

## 4. Numbering

Book-wide publication file (not mine). Articles print as 3.1-3.4 instead of 1.-4.: an
acceptable numbering difference. Footnote marks *, † become PreTeXt's own.

## 5. Macros and notation

| notation | form used | note |
|---|---|---|
| greater/less increase ≻ ≺ | `\succ`, `\prec` | |
| curly ≼ with bar beneath | `\preccurlyeq` | footnote p. 16 |
| ≍ with an extra middle bar ("ratio tends to a limit") | new macro `\asympbar` = `\mathrel{\overset{\smile}{\underset{\frown}{-}}}` | p. 18, p. 20; no Unicode/standard LaTeX symbol; added to `docinfo/macros` |
| iterated log/exp | `l_2x`, `e_2x`, `lx`, `ex`, `\log x` | italic l as `l` |
| φ | `\phi` (closed, stroke through) | glyph checked on PDF 30, 35 |
| ϖ (number of terms) | `\varpi` | p. 20 |
| ϵ | `\epsilon` (lunate) | p. 17 |
| δ, Δ | `\delta`, `\Delta` | |

## 6. Bibliography

None as such. Footnote citations: Hardy, *Course of pure mathematics*; Hardy, tract No. 2
*The integration of functions of a single variable*; W. H. Young, *Proc. Lond. Math. Soc.*
vol. 7. Kept as printed in the footnotes (`pubtitle`).

## 7. Figures and tables

None.

## 8. Render risks

`\asympbar` (built symbol; check in HTML and PDF). `\preccurlyeq` (amssymb).

## 9. Unreadable

Nothing.

## 10. What looks wrong in the original (kept as printed)

Nothing in the mathematics. Letter damage in the scan, see notes.

## 11. Judgments

See `notes.md`.

## 12. Advice for the authors

Not applicable (1910 book).
