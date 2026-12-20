# Manifest: Appendix III, Some numerical illustrations

Printed pages 58-62, PDF pages 72-76.  The appendix starts on a fresh page (p. 58) and
the book's text ends on p. 62, followed by the printer's imprint (left out).

## 1. Front matter

None.  Heading: "APPENDIX III." over "SOME NUMERICAL ILLUSTRATIONS." (p. 58).  The running
heads read "SOME NUMERICAL RESULTS" (left out, as running heads).

## 2. Divisions

| original | page (PDF) | element | id |
|---|---|---|---|
| unnumbered opening paragraph | 58 (72) | `introduction` | (none) |
| 1. Table of the functions log x, log log x, log log log x, etc. | 58 (72) | `section` | `appendix-3-table-logarithms` |
| 2. Table of the functions e^x, e^{e^x}, e^{e^{e^x}}, etc. | 59 (73) | `section` | `appendix-3-table-exponentials` |
| 3. Table of the functions n!, n^n, n^{n^n} | 59 (73) | `section` | `appendix-3-table-factorials` |
| 4. Table to illustrate the convergence of the series | 60 (74) | `section` | `appendix-3-table-convergence` |
| 5. Table to illustrate the divergence of the series | 61 (75) | `section` | `appendix-3-table-divergence` |
| 6. Roots of certain equations | 61 (75) | `section` | `appendix-3-roots-equations` |
| 7. Some numbers of physics | 62 (76) | `section` | `appendix-3-numbers-physics` |

## 3. Numbered items

- Series (1)-(16) of § 4: an `ol` with `marker="(1)"` (the schema allows no id on `ol`),
  items `appendix-3-convergent-series-1` ... `-16`.  Cited in § 4's table (by row
  number) and in the text on p. 61 ("(7)", "(8)", "(11)"): `xref` with custom text.
- Series (1)-(6) of § 5: `ol`, items `appendix-3-divergent-series-1` ... `-6`.
- Five tables (one in each of §§ 1-5): bare `tabular`s, unnumbered and uncaptioned in the
  original (the section heading is their title).
- One footnote (*, p. 60) on "decimal places" in the header of table 4: a `tn` (table
  note), since PreTeXt allows no `fn` in a `tabular`.
- One unnumbered display (Machin's formula, p. 61), two unnumbered displays (p. 62).
- Labelled paragraphs (i)-(v) in § 6: kept as text labels at the start of paragraphs.

## 4. Numbering

The original numbers the seven parts 1.-7.; PreTeXt numbers the sections of a lettered
appendix (C.1 ... C.7): a numbering difference.  `<!-- Original: ... -->` before each.

## 5. Macros and notation

No new macros.  log_2 x etc. as `\log_2 x`; e_2 x as `e_2 x`.  Decimal raised point
written as an ordinary point (see notes, conventions).

## 6. Bibliography

None.  In-text citations of Proc. Roy. Soc. (vol. 21, p. 318; vol. 6, p. 397) kept as
printed text.

## 7. Figures and tables

No figures.  Tables as above.

## 8. Render risks

Towers of exponents four high (10^{10^{10^{10}}}, x^{10^{10^{10}}}).  `\displaystyle\sum`
in list items.

## 9. Unreadable

None.

## 10. What looks wrong in the original (kept)

See notes.md.

## 11. Judgments

See notes.md.
