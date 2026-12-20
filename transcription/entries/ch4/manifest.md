# Manifest: chapter IV (ch4)

G. H. Hardy, *Orders of Infinity* (1910), chapter IV, "Special problems connected with
logarithmico-exponential scales", printed pages 21-26, PDF pages 35-40.
Begins below the end of chapter III on p. 21 (PDF 35); ends at the top of p. 26 (PDF 40),
above the heading of chapter V.  Footnote * of p. 26 belongs to IV (its mark is in IV's
last paragraph) and is transcribed; footnote † of p. 26 belongs to V and is left out.

## 1. Front matter

None: a chapter.  Heading "IV." over the title in capitals,
"SPECIAL PROBLEMS CONNECTED WITH LOGARITHMICO-EXPONENTIAL SCALES." Title stored in
ordinary case, without the final period.

## 2. Divisions

| original | page (PDF) | element | xml:id | title |
|---|---|---|---|---|
| IV. | 21 (35) | chapter | ch4 | Special problems connected with logarithmico-exponential scales |
| § 1 | 21 (35) | section | ch4-art-1 | The functions <m>e_r(l_s x)^\mu</m> |
| § 2 | 23 (37) | section | ch4-art-2 | (none: `<title/>`) |
| § 3 | 23 (37) | section | ch4-art-3 | Successive approximations to a logarithmico-exponential function |
| § 4 | 24 (38) | section | ch4-art-4 | Legitimate and illegitimate forms of approximation to a logarithmico-exponential function |
| § 5 | 25 (39) | section | ch4-art-5 | Attempts to represent orders of infinity by symbols |

## 3. Numbered items

No theorem-like blocks.  Numbered displays (numbering restarts in each article):

| original | page (PDF) | xml:id | cited |
|---|---|---|---|
| (1)* in § 1 | 21 (35) | ch4-equation-1-1 | footnote *, p. 21 |
| (2) in § 1 | 21 (35) | ch4-equation-1-2 | § 1 |
| (3) in § 1 | 22 (36) | ch4-equation-1-3 | not cited |
| (a) in § 3 | 23 (37) | ch4-equation-3-a | § 3, five times |
| (1) in § 4 | 24 (38) | ch4-equation-4-1 | § 4 ("the second equation (1)") |
| (2) in § 4 | 25 (39) | ch4-equation-4-2 | § 4 |

Labels that are not equation numbers, kept as text inside displays: the approximations
(0)-(6) of § 3 (pp. 24), the laws (i)-(iii) of § 5 (p. 25), the cases (i)-(iii) of § 2
(run-in labels of paragraphs).

## 4. Numbering

The book's publication file (blocks, equations level 1) numbers these equations 4.1-4.6.
The original's (1), (2), (3), (a), (1), (2) cannot be reproduced; each keeps its original
number in a comment.  Articles print as Sections 4.1-4.5.

## 5. Macros and notation

- `\asympbar` (new, added to `docinfo/macros`): ≍ with a horizontal bar between the arcs,
  p. 22 (PDF 36), "the ratio tends to a limit" (survey).  Built as
  `\mathrel{\overset{\smile}{\underset{\frown}{-}}}`.
- Written out, no macro: `\prec`, `\succ` (≺ ≻), `\preccurlyeq` (≼, p. 23),
  `\succcurlyeq` (≽, p. 25), `\asymp` (≍, p. 23), `\geqq` (≧, p. 23), `\sim`, `\equiv`,
  `\neq` (for the old =|= of footnote p. 26).
- Iterated logarithms `l x`, `l_2 x`, `l_s x` written `l_2x`, `llx` as printed;
  `e_r x` for iterated exponentials; `l2` for log 2.
- `\phi` (the printed form is the closed ϕ with a vertical stroke), `\epsilon` (lunate ϵ),
  `\lambda` (printed upright), `\omega`.
- The radical sign is printed with no vinculum, followed by parentheses: `\surd(x)`,
  `\surd(lx)`, `\surd x`, `e^{\surd lx}`.
- Thomae's order symbol: italic `O` (`Of`, `O(f\phi)`).

## 6. Bibliography

None in the chapter.  Works cited in footnotes, as printed: Thomae, *Elementare Theorie der
analytischen Funktionen*; Borel, *Leçons sur les séries à termes positifs*, *Leçons sur la
théorie de la croissance*; Pincherle "l.c. (see p. 13 above)".  Set with `pubtitle`.

## 7. Figures and tables

None.  Borel's correspondence of orders (p. 26) is a two-row array in a display.

## 8. Render risks

- `\asympbar` (built symbol): check in HTML and PDF.
- `\surd` followed by parentheses.
- Nested exponentials four deep (p. 22, p. 24).

## 9. Unreadable

Nothing unreadable.

## 10. What looks wrong in the original (kept as printed)

- p. 22 (PDF 36): "If r < r′ it is clear that f ≺ φ." (φ where f′ is meant).
- p. 22 (PDF 36): f′ = e_{r′}(l_{s′}x)^μ — exponent printed μ (no prime visible), though
  μ′ is defined with it and f′ = e_{r′}y^{μ′} follows.
- p. 21 (PDF 35), footnote: "x^{Δ₁′}." — a period between the two relations, where a
  comma would be expected.
- p. 24 (PDF 38): "f ∼ ex^α" (exponent on the baseline; e^{x^α} expected) and
  "llf ∼ α" (α lx expected).

## 11. Judgments

- Italic a against α (pp. 21, 23-25): settled glyph by glyph at 300 dpi, the hooked
  italic a against the rounder α; see notes.md for each place.
- Footnote marks printed on equation numbers or in displays (p. 21 "(1)*", p. 25 "+ ... †")
  are hung on the word before the display ("by"), since a footnote cannot sit in an `md`.
- p. 26 footnote * printed below chapter V's heading but belongs to IV.

## 12. Advice for the authors

None (public-domain book).
