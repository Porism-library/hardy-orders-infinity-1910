# Manifest: chapter II, Scales of infinity in general

Printed pages 7-16, PDF pages 21-30 (printed = PDF - 14).  The chapter begins below the
end of chapter I on p. 7 (PDF 21), after the heading "II." and "SCALES OF INFINITY IN
GENERAL."; it ends on p. 16 (PDF 30) above the heading "III." of chapter III.

## 1. Front matter

None.  The chapter title is "Scales of infinity in general" (printed in capitals with a
final period, which the `title` leaves out).

## 2. Divisions

Ten numbered articles, untitled, each a `section` with an empty `title`.

| original | page | identifier |
|---|---|---|
| § 1 | 7 | `ch2-art-1` |
| § 2 | 8 | `ch2-art-2` (parts (i), (ii) as paragraphs) |
| § 3 | 10 | `ch2-art-3` (all small type) |
| § 4 | 10 | `ch2-art-4` (all small type) |
| § 5 | 11 | `ch2-art-5` |
| § 6 | 12 | `ch2-art-6` |
| § 7 | 13 | `ch2-art-7` |
| § 8 | 14 | `ch2-art-8` |
| § 9 | 15 | `ch2-art-9` |
| § 10 | 16 | `ch2-art-10` |

## 3. Numbered and unnumbered items

| original | page | class | identifier |
|---|---|---|---|
| Theorem of Paul du Bois-Reymond (bold run-in head) | 8 | `theorem` with `creator` | `ch2-theorem-du-bois-reymond` |
| Poincaré's theorem (italic statement, no head) | 10 | `theorem` | `ch2-theorem-poincare` |
| descending-scale theorem (italic, no head) | 11-12 | `theorem` | `ch2-theorem-descending` |
| Hadamard, first (italic, no head) | 12 | `theorem` | `ch2-theorem-hadamard-ascending` |
| Hadamard, second | 12 | `theorem` | `ch2-theorem-hadamard-descending` |
| Hadamard, third | 12 | `theorem` | `ch2-theorem-hadamard-between` |
| (1) of § 7 | 13 | numbered `md` | `ch2-eq-7-1` |
| (2) of § 7 | 13 | numbered `md` | `ch2-eq-7-2` |
| (3) of § 7 | 13 | numbered `md` | `ch2-eq-7-3` |
| theorems 1.-3. of § 8 (italic) | 14 | three `theorem`s (changed after review) | `ch2-theorem-8-1` ... `ch2-theorem-8-3` |
| theorems 1.-3. of § 8, small type | 15 | three `theorem`s (changed after review) | `ch2-theorem-8-small-1` ... `ch2-theorem-8-small-3` |
| Fig. 2 | 9 | `figure` | `ch2-figure-joining-points`, image `ch2-figure-1` |
| Fig. 3 | 11 | `figure` | `ch2-figure-inverse-functions`, image `ch2-figure-2` |
| Fig. 4 | 12 | `figure` | `ch2-figure-intersections`, image `ch2-figure-3` |
| footnotes (* † on p. 8; * † ‡ § on p. 10; * on p. 12; * † on p. 13; * on p. 14) | | `fn` | none |

## 4. Numbering

Set by the book's publication file (not this job's): sections level 2, blocks and
equations level 1, figures level 1.  The build will print "Section 2.3", "Theorem 2.1",
"(2.2)", "Figure 2.1" where the original prints "§ 3", nothing, "(2)", "Fig. 2".  The
original's equation numbers restart in each article; the build's run through the chapter.
Citations "§ 2 (i)" are written `§ <xref text="local"/> (i)`, which prints "§ 2 (i)".

## 5. Macros and notation

No macros added; every notation is written with standard commands that MathJax and
LaTeX share:

| printed | written |
|---|---|
| curly greater/less (greater/less increase) | `\succ`, `\prec` |
| same increase | `\asymp` |
| curly with bar beneath (p. 16) | `\succcurlyeq`, `\preccurlyeq` |
| ratio tends to 1 | `\sim` |
| slanted ≥ (pp. 8, 12) | `\geqslant` |
| double-bar ≧ ≦ (pp. 9, 11, 14, 15) | `\geqq`, `\leqq` |
| φ (the closed, stroked phi of the font) | `\phi` |
| ϖ (p. 15-16) | `\varpi` |
| Σ as summation sign, with or without limits | `\sum` |
| surd without vinculum, √φ, √(φₙφₙ₊₁), √x | `\surd` |
| ∛x, ⁿ√x | `{}^3\!\surd x`, `{}^n\!\surd x` |
| bars over φ, ψ, F, λ | `\bar{...}` |
| labels P in Fig. 4 (sans serif) | `\mathsf{P}` (in the description only) |

## 6. Bibliography

None as a list; the references are in footnotes, transcribed as printed, journal and book
titles as `pubtitle`.

## 7. Figures

Three line drawings, cropped from the scan by hand with `pdftool.py crop` (boxes in
points from the top left of the PDF page), without their "FIG. N." label, which PreTeXt
supplies.  Widths as a share of a text block of about 268 pt.

| image | PDF page | box (x y w h) | width |
|---|---|---|---|
| `ch2-figure-1` (Fig. 2) | 23 | 192 178 122 183 | 45% |
| `ch2-figure-2` (Fig. 3) | 25 | 230 356 88 125 | 33% |
| `ch2-figure-3` (Fig. 4) | 26 | 195 364 128 114 | 47% |

## 8. Render risks

`\geqslant`, `\geqq`, `\leqq`, `\succcurlyeq`, `\preccurlyeq`, `\asymp`, `\varpi`, `\surd`
with a prescript (`{}^n\!\surd x`): all amssymb or core, all in MathJax; check in the
built PDF and HTML.

## 9. Unreadable

Nothing.

## 10. What looks wrong in the original (kept as printed)

- p. 11 (PDF 25): "solving the cquation": the first letter prints as c (no bar).
- p. 12 (PDF 26), footnote *: "pp. 319 et scq.": the e prints as c.  The same footnote
  formula on p. 14 prints "et seq." clearly.
- p. 13 (PDF 27): "so do both the ordinate or the abscissa" ("or" where "and" would be
  expected).

## 11. Judgments

See `notes.md`, which lists each with its page.

## 12. Advice for the authors

Not applicable (a book of 1910).
