# Manifest: chapter I, Introduction (printed pp. 1-7, PDF 15-21)

## 1. Front matter

None in this entry. Heading on p. 1 (PDF 15): "I." over "INTRODUCTION." Title stored as
"Introduction" (capitals are the heading's typography; the final period is PreTeXt's).

## 2. Divisions

| original | page (PDF) | element | xml:id |
|---|---|---|---|
| Chapter I | 1 (15) | `chapter` (root, kept) | `ch1` |
| § 1 | 1 (15) | `section`, empty title | `ch1-art-1` |
| § 2 | 2 (16) | `section`, empty title | `ch1-art-2` |
| § 3 | 3 (17) | `section`, empty title | `ch1-art-3` |
| § 4 | 4 (18) | `section`, empty title | `ch1-art-4` |
| § 5 | 5 (19) | `section`, empty title | `ch1-art-5` |

The chapter ends on p. 7 (PDF 21) after the list of relations in small type (the end of
§ 5); chapter II's heading follows on the same page.

## 3. Numbered items

| original | page (PDF) | class | xml:id |
|---|---|---|---|
| Fig. 1 | 3 (17) | `figure` | `ch1-figure-1` |
| footnote * (Course of pure mathematics) | 1 (15) | `fn` | none |
| footnote * (relations mutually exclusive) | 3 (17) | `fn` | none |
| footnote * (Mr Littlewood) | 6 (20) | `fn` | none |

No numbered equations, no theorem-like blocks. The list "If f ≻ φ, ... then ..." (p. 4)
is unnumbered display lines, set as an `md`.

## 4. Numbering

Fixed by the book's publication file (divisions level 2): the articles print as 1.1-1.5
and Fig. 1 as Figure 1.1. Accepted difference; original numbers in comments.

## 5. Macros and notation

| notation | form | where |
|---|---|---|
| ≻, ≺ (greater/less increase) | `\succ`, `\prec` | throughout |
| ≍ (same increase) | `\asymp` | throughout |
| ≍ with a bar between the arcs (ratio tends to a limit) | new macro `\asymplim` = `\mathrel{\genfrac{}{}{0.4pt}{1}{\smile}{\frown}}` | pp. 2-4, 7 |
| curly ≻ / ≺ with a bar beneath (f > δφ, f < Δφ) | `\succcurlyeq`, `\preccurlyeq` | pp. 3-4, 6 |
| ~ | `\sim` | |
| φ (closed, stroked) | `\phi` | |
| ε (lunate) | `\epsilon` | p. 6, 7 |
| radical followed by parentheses, √(...) | `\surd(...)` | pp. 3, 7 |
| Landau's O | `O` | p. 5 |

## 6. Bibliography

None. The footnote on p. 1 cites Hardy's *Course of pure mathematics* in prose (`pubtitle`).

## 7. Figures

Fig. 1, PDF page 17, cropped by hand: `crop ... 17 214 123 101 154 assets/ch1-figure-1`
(points). Drawing only; the printed caption is just "Fig. 1.", so the caption is empty.

## 8. Render risks

`\asymplim` (built symbol) must be checked in both HTML and PDF builds.

## 9. Unreadable

Nothing unreadable.

## 10. What looks wrong in the original (kept)

- p. 1 (PDF 15): "and tbat x/(log x)": broken h, printed "tbat".
- p. 6 (PDF 20): "in equalities which (like the third above)": printed with a space.
- p. 7 (PDF 21): exponent of n^{n(1+ε)}: the 1 looks like a capital I (flag broken); taken as 1.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1910 book).
