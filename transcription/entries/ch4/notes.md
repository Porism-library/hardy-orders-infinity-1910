# Notes: chapter IV (ch4)

Entry: IV. "Special problems connected with logarithmico-exponential scales", printed
pp. 21-26, PDF 35-40.  Skill pdf-to-pretext c704db4.  Model claude-opus-5-5.

## What was done

- Read SKILL.md, references/scans.md, pitfalls.md, identifiers.md, numbering.md,
  macros.md, article-elements.md; survey.yml, main.ptx, publication.ptx.
- Pass 1: read PDF pages 35-40 with the Tesseract text beside them; manifest in
  `manifest.md`.
- Pass 2: prose from the OCR checked line by line against the page images; every formula
  read from 300-dpi zooms (`zoom/p35a.png` ... `zoom/p40b.png`).  Entry written in
  `source/entries/ch4.ptx`: five sections (`ch4-art-1` ... `ch4-art-5`), six numbered
  displays, eight footnotes, page comments for pp. 21-26.
- Added one macro to `source/main.ptx`: `\asympbar`.
- Pass 3: `validate.sh .` is clean; every reference has its target.  No HTML or PDF build
  (left to the worker and reviewer).

Bounds: begins at the heading "IV." on p. 21 (PDF 35), below the last lines of III; ends
with "... a mathematical curiosity." on p. 26 (PDF 40), above the heading "V.".  Footnote *
of p. 26, "(a+b)c = ac+bc, ...", is printed under V's opening but its mark is in IV's last
paragraph, so it is here; footnote † of p. 26 (Borel, *Leçons sur les fonctions entières*)
belongs to V and is left out.

## Differences from the original (typographic, recorded)

- Equation numbers: the original numbers displays per article, (1) (2) (3) in § 1, (a) in
  § 3, (1) (2) in § 4; PreTeXt prints 4.1-4.6.  Each keeps its original number in a
  comment, and every citation of them is an `xref`.
- Articles 1-5 are `section`s; § 2 has no printed title (`<title/>`).  "§ 3 above" (p. 24)
  is an `xref` and prints as "Section 4.3".
- Footnote marks printed on an equation number, "(1)*" (p. 21, PDF 35), and at the end of
  a display, "+ ... †," (p. 25, PDF 39), are hung on the word "by" before the display, since
  an `md` cannot hold a footnote.
- The footnote of p. 21 (PDF 35) has two displayed formulas; a `fn` cannot hold an `md`, so
  they are inline `m` (marked by comments).
- The laws (i)-(iii) (p. 25) and approximations (0)-(6) (pp. 23-24) keep their printed labels
  as text in the displays; their citations ("by (iii)", "between (3) and (5)") are text,
  not `xref`s.
- Borel's correspondence (p. 26, PDF 40) is one `array` with "by" as text in its first
  column; in the original "by" stands at the margin.  The dots in "2 . ω", "ω . 2",
  "ω . ½ . 1/ω" are set as `\cdot` (they look centred on the scan).
- Radicals printed without a vinculum, "√(x)", "√(lx)", "√x", are written `\surd(x)`,
  `\surd(lx)`, `\surd x`, which keep both the sign and the parentheses.
- λ is printed upright (p. 25); written `\lambda`.  The old ≠ with a vertical stroke
  (footnote, p. 26) is `\neq`.  Exponent "I+δ" (p. 23, first line of the display) is a
  1 in a heavier face, written 1.
- Small-capital roman chapter numerals in references ("ii. § 8") are written in capitals,
  "II. § 8", each followed by an `<!-- XREF -->` comment.
- The page-21 comment sits before the first section, after the chapter's title.

## Macro

`\asympbar` = `\mathrel{\overset{\smile}{\underset{\frown}{-}}}`: ≍ with a bar between the
arcs, p. 22 (PDF 36), twice ("l_ρ y^{μ'} ≍̄ l_ρ y", "the symbol ≍̄ may be replaced by ∼").
It is a built symbol: check it in both outputs.  Other entries (I, where the survey says
the symbol is defined) may want the same symbol; they should reuse this macro.

## Judgments for the reviewer

1. **Italic a against α.**  At 300 dpi the two differ only slightly (the italic a has a
   hook at the top left, α is rounder with a tail to the right).  Read as follows:
   - p. 21 (PDF 35): "however large be α ... x^α" — Greek (glyph closer to α; the sentence
     pairs it with β). An AI review later read it as a; the reviewer ruled on 2026-12-20
     that it is the short-tailed α, so it stays.
   - p. 23 (PDF 37), § 2 (ii): f = x^a(lx)^b, φ = e^{A(lx)^α(llx)^β}, (a, A, α > 0);
     "f = e(alx + bllx)"; then "If α < 1 ... if α > 1 ... If α = 1, β < 0 ... If α = 1,
     β = 0, a > A ..." — the conditions on the exponent are α, those compared with A are a.
     In "(a, A, α > 0)" the two glyphs are visibly different, which is the evidence.
   - p. 24-25 (PDF 38-39), § 4: x^α, (α > 0), "0 < β < α", "llf ∼ α" — Greek.
   - p. 25 (PDF 39), § 5, Thomae: f = x^a(lx)^{a_1}(l_2x)^{a_2}..., Of = a + a_1l_1 +
     a_2l_2 + ... — read as Latin a (the hooked form in "Of = a + a_1 ..."); least certain
     of all; a 600-dpi look would settle it.
2. p. 22 (PDF 36): f' = e_{r'}(l_{s'}x)^μ — no prime visible on μ at 300 dpi; kept μ.
3. p. 21 (PDF 35), footnote: the mark between "x^{Δ₁'}" and "δ₁x^{δ₂}..." looks like a
   period (no tail); kept ".".
4. p. 23 (PDF 37): ≼ in "f ≼ x" read as `\preccurlyeq` (curly ≺ with a bar beneath);
   p. 25 (PDF 39) "if f ≽ φ" as `\succcurlyeq`; p. 23 "μ + ν ≧ 1" as `\geqq`;
   p. 23 "φ ≍ lx, f ≍ x" as plain `\asymp` (no bar, unlike p. 22).
5. Equation (a) of § 3 (p. 23): read as italic a, not α.
6. p. 26 (PDF 40): a speck below and left of "ω . ½" in Borel's row is dirt, not a sign.

## What looks wrong in the original (kept as printed)

- p. 22 (PDF 36): "If r < r' it is clear that f ≺ φ." — φ, where f' is meant.
- p. 22 (PDF 36): exponent μ (not μ') in f' = e_{r'}(l_{s'}x)^μ (see judgment 2).
- p. 24 (PDF 38): "we have f ∼ ex^α" — x^α on the baseline, where e^{x^α} is meant.
- p. 24 (PDF 38): "though llf ∼ α" — llf ∼ α lx would be expected.
- p. 21 (PDF 35), footnote: a period between the two relations (judgment 3).

## Unreadable

Nothing.

## OCR

The Tesseract layer was good for the prose (a few misread words, such as "plansible",
"faunction", "valnes", "wight", corrected from the image) and useless for mathematics; the "[set sideways on the page: ...]" passages on
PDF 36 and 38 are the displays, read from the image.

## Checked against `transcription/conventions.md` (19 December)

This entry was written before the book conventions reached `main`. Checked against them afterwards:

- Macro line replaced by the book macro `\asympbar` (`\mathrel{{\asymp}\mkern-14mu{-}}`, ≍ with a bar laid over it; checked in a xelatex build).
- `foreign` for i.e., l.c., et seq. now carries `xml:lang="la"` (4).
- The a/α readings below were already by glyph and stay. The glyph description in judgment 1 is reversed against the book convention: α is the heavier letter hooked at the top left, a the round bowl with a stem. The readings on p. 23 were checked at 900–1200 dpi; see the next point for p. 25.
- a/α by Zach's rule (now in `transcription/conventions.md`): a = the glyph with the longer tail that looks more italic, α = the other; checked at 600–1000 dpi against p. 42 (PDF 56) and p. 23 (PDF 37). Changed on p. 25 (PDF 39): Thomae's f = x^a(lx)^{a₁}(l₂x)^{a₂}… → x^α(lx)^{α₁}(l₂x)^{α₂}…, and Of = a + a₁l₁ + a₂l₂ + … → Of = α + α₁l₁ + α₂l₂ + … (the full-size letters are the round, upright α; the superscripts follow them). Every other a/α in the chapter already agreed.
- Cross-references, by the reviewer's rule (`conventions.md`): every reference to another chapter's article is now an `xref` to its `xml:id`, and PreTeXt prints its own number for it. Changed here: I. § 5 (2), II. § 8, III. §§ 2, 3, VII. § 3; and "see p. 13 above" now links Pincherle's footnote † on p. 13 of chapter II. They resolve once those entries are merged; the full trial merge resolves every one.

## After the AI review (19 December)

Claude and Codex reviewed the entry as first transcribed; these are the fixes from their findings that I checked on the scan.

- PDF 37, § 1: "(every r)" is printed in italic (twice). It was upright and is now `\textit{(every }r\textit{)}`.

## After the second AI review (19 December)

Claude and Codex reviewed the entry again after the first round of fixes. These are the fixes from that review, each checked on the scan.

- Quotations are `sq` (single marks in the book).
