# Notes: Appendix II, A sketch of some applications, with references

Printed pp. 48-57, PDF 62-71. Skill pdf-to-pretext c704db4. File:
`source/entries/appendix-2.ptx`. No macros were added to `main.ptx`. There are no figures.

## What was done

- Pass 1: read the OCR (`./scan pagetext 62 71`) and each page image, and wrote
  `manifest.md` (divisions, ids, notation, misprints).
- Pass 2: transcribed the whole entry. It starts at the heading "APPENDIX II." on p. 48
  (below Appendix I's Borel entries) and runs to the foot of p. 57. Prose comes from the
  OCR, read against zooms sentence by sentence. Every formula is read from zooms at
  300 to 600 dpi. I put page comments where each printed page begins.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure (judgments to check)

- Lettered sections A-E are `section`s. PreTeXt numbers them in its own way, and the
  letters are kept in the `<!-- Original: A. -->` comments.
- The run-in heads (i), (ii), (iii) in A and 1., 2., 3. in D are titled `paragraphs`,
  with the label in the title ("(i) The logarithmic tests"; "1" for D 1, which has no
  words in its title). PreTeXt adds the final period.
- The footnote * is on the appendix title ("APPLICATIONS*", PDF 62). Titles cannot hold
  a footnote, so I moved it onto the first words, "The series", in A (i). A comment marks
  the move.
- PDF 70: "The fundamental result is: *if a_n ~ Cb_n, … then* f(x) ~ Cg(x)" is set in
  italics and the next sentence calls it "this theorem". Following the standing rule I
  marked it up as an unheaded `theorem`. The paragraph now ends at "The fundamental result
  is:", and PreTeXt adds a "Theorem" heading that the original does not print.
- The reference lists in brackets (PDF 63, 64, 71) are one `p` per printed line/entry,
  as the original indents them. The brackets are typed as printed.
- D 2 (i)-(iii) is an `ol marker="(i)"`.
- Displays that have *or* (italic) at the left margin are `md`s, with `\textit{or}\qquad`
  before the alignment point.

## Cross-references

- "the theorems of VI." (PDF 65) is `<xref ref="ch6"/>`. PreTeXt prints "Chapter 6",
  not "VI."; that is an acceptable wording difference.
- "(II. § 1)" (PDF 63, in the title of A (ii)), "IV. §§ 2, 5" and "V. §§ 3, 4" (PDF 64)
  are written as printed, each followed by an XREF comment. The original sets the chapter
  numerals in small capitals ("II.", "IV.", "V."). I wrote them as ordinary capitals.

## Glyph decisions

- Relations: the curly sign with a bar beneath is `\preccurlyeq` / `\succcurlyeq`
  (≼ ≽), and the plain curly sign is `\prec` / `\succ`. I zoomed to 600 dpi on PDF 62
  and 64.
- `u_n ⩾ 0` (PDF 62) is `\geqslant`. `f ≧ 0` (PDF 62) is `\geqq`. `0 ≦ x` (PDF 70) is
  `\leqq`. `q =|= 1` (PDF 70) is `\neq`.
- φ is printed with a straight stroke through the bowl, so it is `\phi` (ϕ), not
  `\varphi` (PDF 63-65). The survey calls it "open, curly" for the book in general;
  please check against other chapters.
- α or a: the "a" of "α > 0" (PDF 62, 67, 69), α_n (PDF 67, 68), α_1 … α_ν (PDF 68),
  and the exponents on PDF 69 are Greek α. Their shape differs from the italic a of a_n
  (PDF 64, 67, 70) and of "a > 1" (PDF 71), which are Latin. The reviewer may want to
  confirm "where α is a positive constant" (PDF 67, the exponent −α√(ln)).
- ν or v: the summation variable in "log ν / ν²" and "Σ ν^s" (PDF 66) has a pointed
  base, so it is ν. The v_n on PDF 63 is the rounded Latin v.
- Σ with no printed limits is `\Sigma`. Σ with printed limits above and below is `\sum`.
- Surds: the old √(…) with parentheses is kept as `\sqrt{(2\pi)}`, `\sqrt{(ln)}`,
  `\sqrt{\left(\frac{2\pi}{e\alpha}\right)}`. ⁿ√ is `\sqrt[n]{…}`.
- Π(n) (PDF 66-67) is `\Pi`. e{…} used as a function (PDF 68, 71) is kept as
  `e\{…\}`, not rewritten as an exponent.
- The italic f in this font looks like ʃ everywhere. The OCR's "junctions" (Hobson,
  PDF 63) is "functions" on the page.
- Low dots in formulas are `\ldots`. The multiplication dots in α . β / 1 . γ (PDF 65)
  are a period with spaces.

## Conventions to add

- ≼ ≽ for the curly sign with a bar: `\preccurlyeq`, `\succcurlyeq`.
- ⩾ is `\geqslant`. ≧ ≦ are `\geqq`, `\leqq`.
- Old surd with parentheses: kept as `\sqrt{(…)}`.
- Σ: `\Sigma` without limits, `\sum` with printed limits.
- Italic Latin abbreviations (et seq., i.e., e.g., ibid., l.c. supra) and en défaut are
  `foreign`. Italic titles of books and journals are `pubtitle`. Defined terms (integral
  function, function of finite order, μ-index) are `term`.
- Small-capital chapter numerals in cross-references are written as ordinary capitals.

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 62 (p. 48): in the divergence test for ∫^∞ f dx, the first condition is printed
  `f ≼ x^{-1}`. The sense requires ≽.
- PDF 69 (p. 55): `M(r) ≼ r^{1/2α} e^{(α/e) x^{1/α}}` has x in the exponent where r is
  meant.
- PDF 70 (p. 56): `Σ n^p x^n/(lx)^q` has (lx) where (ln) is presumably meant.
- PDF 70: the hypothesis `a_n ~ n^p/n ln … l_{m-1}n (l_m n)^q … (l_{m+k}n)^{q_k}` and the
  result after it use q, then q_1 … q_k, inconsistently. Kept.
- PDF 67 (p. 53): the sentence "… if |c_n| ≺ e^{−Δn}." ends with a faint period, which I
  kept.

## OCR corrections worth a glance (the page differs from the OCR)

- Stolz, S. 232 (OCR 282), Bromwich p. 378 (878), p. 238 (288), PDF 65-66.
- Pringsheim S. 343 (OCR 848), PDF 64.
- Barnes ser. 2, vol. 3 (OCR 8), PDF 66. Hardy vol. 3, p. 381 (OCR 8), PDF 71.
- "Acta Societatis Fennicae" (PDF 69): there is a speck over the c, which is not an
  accent.

## Unreadable

Nothing.

## Checked against `transcription/conventions.md` (19 December)

This entry was written before the book conventions reached `main`. Checked against them afterwards:

- Small surds written `\surd` instead of `\sqrt{...}` (10: √(2π), √(ln), √n, √x, √α), and ⁿ√γₙ, ⁿ√|cₙ| as `{}^{n}\!\surd`; the large radicals over fractions stay `\sqrt{\left(...\right)}`.

## After the AI review (19 December)

Claude and Codex reviewed the entry as first transcribed; these are the fixes from their findings that I checked on the scan.

- Factorials are `n!`, without `\,` (6 places), per the conventions.
