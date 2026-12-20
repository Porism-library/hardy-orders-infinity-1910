# Notes: chapter V (ch5)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, macros.md, figures.md),
  job.yml and survey.yml.
- Pass 1: read PDF pages 40-50 against the Tesseract text layer and wrote `manifest.md`.
- Pass 2: wrote `source/entries/ch5.ptx`, from the heading "V." on p. 26 (PDF 40) to the
  last line above the heading "VI." on p. 36 (PDF 50). The prose comes from the OCR, checked
  line by line against the page images. All mathematics comes from zooms at 300 dpi, and at
  600 dpi where *a* and α had to be told apart. The zooms are in `zoom/`.
- Added one macro to `source/main.ptx`: `\asympbar`.
- Cropped Fig. 5 to `assets/ch5-figure-5.{pdf,svg}`. The `assets/` directory did not exist
  and the job's commands cannot create it, so I first wrote a placeholder
  `assets/ch5-figure-5.svg` (a permitted path); the crop then overwrote it. Box in points
  from the top left of PDF page 48: x 149, y 150, w 190, h 174. The box takes in the left
  labels φ(0) and f(0) and leaves out the caption "Fig. 5." and the text column.
- Pass 3: `validate.sh .` is clean, and every reference has its target.

## Structure

- §§ 1-6 are `section`s `ch5-art-1` … `ch5-art-6`. §§ 1-2 have no title (`<title/>`);
  §§ 3-6 keep their bold run-in titles.
- "(iv) Power series with gaps." (bold, p. 30 / PDF 44) is a titled `paragraphs` running to
  the end of § 4. The other case labels, (i), (ii), (iii), are words of their paragraphs.
- Numbered displays: § 4 (iii) (1)-(4), § 4 (iv) (1)-(2), § 5 (ii) (1). Each has a
  `<!-- Original: (n) -->` comment. PreTeXt numbers them through the chapter, so the
  printed numbers differ, and the dotted leaders are gone. (3) and (4) are printed side by
  side on one line (p. 30 / PDF 44); here they are two `mrow`s.
- Several footnote marks sit at the end of a displayed formula (p. 31 * † ‡, p. 32 * and §).
  PreTeXt allows no `fn` inside `md`, so each `fn` comes straight after its display. The
  mark therefore prints at the start of the next line, not on the formula.
- Passages in smaller type are not marked up (an XML comment notes each one): the
  "fonction à croissance irrégulière" paragraph and the next (pp. 26-27), case (i) of § 3,
  case (iv) of § 4 (pp. 30-33), case (ii) of § 5 (pp. 34-35), and the paragraphs on ϖ(x)
  (pp. 35-36).
- References to whole chapter II use `<xref ref="ch2"/>`, which prints "Chapter 2" where the
  book prints "II.". References into other chapters (I. § 2, II. §§ 1, 3, 4, 6, III. § 2,
  IV. § 1, VII. § 3, and "the footnote to p. 10") are kept as printed, each with an
  `XREF` comment. "§ 1", "§ 2" and "§ 5" are xrefs with the custom text "§ n". "Fig. 5" and
  "(1)" (cited twice in § 5) are xrefs.

## Judgments for the reviewer

1. **α versus a** (PDF 40, 41, 42, 46, 48, 49). The book uses two similar glyphs: a curly
   italic *a*, and a smaller, upright-looking letter that I read as α. On p. 34 (PDF 48) the
   two stand side by side in "y = α + a x, where …". Every one was read at 600 dpi:
   - p. 26: Borel's exponents x^{α±δ} and "llf ∼ αlx" are α.
   - p. 27: Boutroux/Lindelöf's x^α, α_1, α_k are α.
   - p. 28: φ = x^α e^{x^ρ}; "write a+ρ−1 for α"; ρx^{α+ρ−1}; but ψ' ≻ x^a e^{x^ρ}, t^a,
     t^{a−ρ+1}, x^{a−ρ+1} are *a*; and "a − 2ρ + 2 < β < α".
   - p. 32: 2^{αx}, α = (1+θ)2^{−1−θ}, (x/n^α)^n, α = (log b)/(log a) are α; Σ x^{a^n}/b^{na^n},
     "a is an integer" and χ(n) = a^n are *a*.
   - p. 34: OQ_0 = a, y = a + αx, α = (1−a)/a, l_n y = a + α l_n x, e^a(…)^α,
     e^{−a/α}(…)^{1/α}.
   - p. 35: "a = ½, α = 1".
2. **"for α"** (p. 28, PDF 42, line 2 of the paragraph beginning "If, e.g."). The last
   symbol is a small, damaged glyph (the OCR read "u"). Its shape matches the α glyph, so I
   wrote α. Please check it against the scan.
3. **`\asympbar`** (p. 26, PDF 40, "llf ≍ lx"). The symbol is ≍ with a horizontal bar
   between the two arcs: the survey's "ratio tends to a limit". It is built as
   `\mathrel{\overset{\smile}{\underset{\frown}{-}}}` and has not been seen in a build.
   Other chapters (I, p. 2) should reuse this macro.
4. **⩾ / ⩽** (p. 26, PDF 40, the display after "such that"). At 300 dpi these are straight,
   slanted ≥/≤ (`\geqslant`, `\leqslant`), not the curly ≽/≼ the survey describes for
   chapter I. The curly ≼ does appear at p. 31, footnote †, and p. 36 (`\preccurlyeq`).
   "0 ⩽ n" (p. 29) is also slanted. ≦/≧ with a double bar (`\leqq`, `\geqq`) appear at
   pp. 29, 31, 32, 33.
5. **φ** is written `\phi` (the stroked form, as printed), and ε in "(1 − ε_i)" (p. 31)
   is `\epsilon`.
6. **Raised decimal point** "·53…" (p. 32) is written `{\cdot}53\ldots`.
7. **Radicals** printed with a parenthesised radicand, √(2πi) and √(log_{10} n), are
   written `\sqrt{(…)}`.
8. **"θ = 0 or I."** (p. 32, footnote ‡, PDF 46). The last character looks like a capital
   I, not the figure 1; kept as "I".
9. **"the lower in the gap"** (p. 31, PDF 45). The first letter of "lower" looks heavy,
   like an I (the OCR read "Iower"). I took it for a damaged l.
10. **u that looks like n.** In this scan *u* often looks like *n* ("obviously", p. 28
    footnote). The footnote word I first read as "bnt" is "but" at 600 dpi. Other words were
    read the same way.
11. **Footnote "pp. 332"** (p. 30, PDF 44): the OCR read 382; the image shows 332.

## What looks wrong in the original (kept as printed)

- p. 29 (PDF 43): "|f(x_1) − φ(x_1)| < Σ (a_n + c_n) x_1^n": *c_n* where *b_n* would be
  expected.
- p. 31 (PDF 45): "tends to ∞ with n": *n* where *x* would be expected.
- p. 28 (PDF 42): "a − 2ρ + 2 < β < α", with the first letter *a*, as printed.
- Broken letters, kept as printed: "tban" (p. 30, footnote †, PDF 44); "considcrations"
  (p. 32, PDF 46); "wc" and "becn" (p. 33, PDF 47).
- p. 26: "We saw in I. (§ 2)": the construction is in chapter II; kept as printed.
- p. 31 (PDF 45): "Thus, if φ(x) = e^x, a_n = 1/n!, and ξ_i = i." is an incomplete
  sentence, as printed.

## Not settled / left for others

- The figure is a crop, not redrawn, and has an empty caption (the original prints only
  "Fig. 5."). PreTeXt will number it Figure 5.1.
- Running heads ("LOGARITHMICO-EXPONENTIAL SCALES", "DIFFERENTIATION AND INTEGRATION"),
  page numbers and the signature marks "H." (p. 33) and "3—2" (p. 35) are left out.
- No HTML or PDF build was made, as the job instructs, so `\asympbar` and the amssymb
  relations still need checking in both outputs.

## Checked against `transcription/conventions.md` (19 December)

This entry was written before the book conventions reached `main`. Checked against them afterwards:

- Macro line replaced by the book macro `\asympbar` (`\mathrel{{\asymp}\mkern-14mu{-}}`, ≍ with a bar laid over it; checked in a xelatex build).
- All small surds written `\surd` instead of `\sqrt{...}` (10: √(log₁₀n), √(2πi), √(2π), √x, √e); the large radical over a fraction on p. 32 stays `\sqrt{\left(...\right)}`.
- The raised decimal point in ·53… written as an ordinary point (.53…), not `{\cdot}53` (2).
- Cross-references, by the reviewer's rule (`conventions.md`): every reference to another chapter's article is now an `xref` to its `xml:id`, and PreTeXt prints its own number for it. Changed here: I. § 2, II. §§ 1, 3, 4, 6, III. § 2, IV. § 1 (2), VII. § 3; and "the footnote to p. 10" now links footnote † on p. 10 of chapter II (the Lindelöf/Le Roy note on the same formula). They resolve once those entries are merged; the full trial merge resolves every one.

## After the AI review (19 December)

Claude and Codex reviewed the entry as first transcribed; these are the fixes from their findings that I checked on the scan.

- PDF 46, footnote ‡: "θ = 0 or I" is now "θ = 0 or 1". The book prints the numeral one as I.
- PDF 46–47: damaged e's corrected: considcrations → considerations, wc → we, becn → been.
- PDF 44, footnote: "tban" really prints a closed b (compared at 1000 dpi with "than" on the same page). It is kept as printed, with a misprint comment.
- PDF 44, 47, 49: the references to this chapter's own §§ 1, 2, 5 are plain xrefs now, not custom "§ n" text, under the renumbering rule.

## After the second AI review (19 December)

Claude and Codex reviewed the entry again after the first round of fixes. These are the fixes from that review, each checked on the scan.

- PDF 40–41: the § 1 small type is three paragraphs, to the end of § 1, not two.
- PDF 41–42: the § 3 small type covers cases (i) and (ii), to the end of § 3. Before, the comment named (i) only.
- All small-type comments are now in the conventions' form.
- Quotations are `sq`.
