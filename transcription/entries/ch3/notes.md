# Notes: chapter III, Logarithmico-exponential scales

Entry `ch3`, printed pages 16-21, PDF pages 30-35. Skill pdf-to-pretext c704db4.

## What was done

- Pass 1: read PDF 30-35 page images beside the Tesseract text (`original.txt`, lines
  807-1015); manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch3.ptx` from the heading "III. Logarithmico-exponential
  scales." (PDF 30) to just before the heading "IV." (PDF 35). Prose from the OCR checked
  against the images; every display and the inline formulas read from 300-dpi zooms, and
  doubtful glyphs at 600 dpi (`zoom/`). Four articles (§§ 1-4) as `section`s with empty
  titles, `ch3-art-1` ... `ch3-art-4`; one `theorem` (`ch3-theorem-l-functions`); four
  footnotes; no figures, no numbered equations.
- Added one macro to `source/main.ptx`:
  `\newcommand{\asympbar}{\mathrel{\overset{\smile}{\underset{\frown}{-}}}}`.
- Pass 3: `validate.sh .` is clean, and every reference has its target. HTML and PDF not
  built (the worker and the reviewer build them).

## Judgments for the reviewer to check

1. **The barred ≍ (PDF 32, theorem; PDF 34, § 4).** The relation "f ≍ φ with an extra
   middle bar" (Hardy's "ratio tends to a limit") has no standard symbol. Built as
   `\asympbar` (smile over a bar over a frown). **Check in both builds** that it sets as one
   relation at a readable size. If another entry adds a different macro for the same
   symbol, the book should settle on one.
2. **φ is `\phi`** (closed loop with a stroke through it, the TeX ϕ), not `\varphi`. The
   survey calls it "the open, curly phi", but the glyph on PDF 30 (footnote) and PDF 35
   (`φ^Δ`, `φ^a f_1`) is the closed form.
3. **≼ in the footnote on PDF 30** (`ψ ≼ ψ̄`, `ψ ≼ ψ_n`) is the curly form with a bar
   beneath, set as `\preccurlyeq`. The `ψ < ψ̄` in the same footnote is an ordinary `<`.
4. **The scale labels (E), (L) on PDF 31** stand at the left of their displays. Written
   inside the `md` as `(E)\qquad x, ex, …`: a typographic difference.
5. **ⁿ√ in § 2 (PDF 31)** is printed as a radical sign with a small n and no bar; written
   `{}^{n}\!\surd`.
6. **§ 4, "for every α; then" (PDF 35, line "Or the third holds for every α")**: the glyph
   is a damaged α (it looks like "u"; the left side of the loop is missing). Transcribed
   α; zoom `zoom/p35u.png`.
7. **Letters damaged in the scan.** In this scan the hairline arch of n is often lost, so
   that n looks like u, and in two places the h of "the" looks like b. The OCR read
   "cau" (PDF 31, "we can of course"), "aud" (PDF 32, "and so on"), "functious" (PDF 32),
   "au identical relation" (PDF 32), "auy greater" (PDF 35), and at 600 dpi "tbe" can be
   seen in "and the functions" and "In the first place" (both PDF 33). The same loss of
   the arch makes the n of "In" (PDF 33) look like u, so I took these for the scan's or
   the type's wear and not for wrong sorts, and transcribed "can", "and", "functions",
   "an", "any", "the". The "au" of "au identical" (PDF 32, `zoom/p32au6.png`) looks most
   like a real u (a turned n?). If the reviewer wants such letters kept as printed
   ("tbat"), these six places are the ones to change.
8. **Cross-references.** "(II. § 3)", "(II. § 5)" (footnote) and "(II. § 1)" point inside
   chapter II, so they are printed as they are, with `<!-- XREF -->` comments. "the
   general theorems of II." refers to the whole chapter, so it is `<xref ref="ch2"/>`,
   which PreTeXt prints as "Chapter 2".
9. **Italic statement in running text (§ 3, PDF 34).** "Another interesting theorem is:
   *if f is any L-function …*" has no heading, so it stays in the paragraph, with `em`
   around the italic words and the displays between them. It is not a `theorem`. The
   bold "Theorem." of § 2 (PDF 32) is a `theorem`; after it no "Proof" is printed, so the
   argument is plain paragraphs.
10. **Italic words.** Definitions and emphasis ("limits", "not", "logarithmico-exponential
    function", "L-function", "degree", "explicit") are `em`. Latin ("et seq.", "e.g.",
    "i.e.", "qua", "ex hypothesi") is `foreign`. Titles (*Course of pure mathematics*,
    *The integration of functions of a single variable*, *Proc. Lond. Math. Soc.*) are
    `pubtitle`.
11. **Displays.** The second line of the f_n display (PDF 32) is aligned under the "=" by
    `\phantom{f_n}`. The commas and dots in the f_n list are as printed: "… lψ^{(s)}" and
    "… χ^{(t)}" have no comma after the dots.
12. **Footnote marks** *, † become PreTeXt's own footnote numbers, and articles print
    as 3.1-3.4 where the book has 1.-4. Both are numbering differences.

## Unreadable

Nothing.

## What looks wrong in the original

Nothing in the text or the mathematics, apart from the damaged letters under judgment 7.
The "3" of "pp. 397" (footnote, PDF 33) is damaged but readable.

## Checked against `transcription/conventions.md` (19 December)

This entry was written before the book conventions reached `main`. Checked against them afterwards:

- Macro line replaced by the book macro `\asympbar` (`\mathrel{{\asymp}\mkern-14mu{-}}`, ≍ with a bar laid over it; checked in a xelatex build).
- √(−x²), √(ly) written `\surd(...)` instead of `\sqrt{(...)}` (3): the book prints the small surd without a vinculum.
- `foreign` for e.g., i.e., et seq. now carries `xml:lang="la"` (4).
- Cross-references, by the reviewer's rule (`conventions.md`): every reference to another chapter's article is now an `xref` to its `xml:id`, and PreTeXt prints its own number for it. Changed here: II. §§ 1, 3, 5. They resolve once those entries are merged; the full trial merge resolves every one.

## After the AI review (19 December)

Claude and Codex reviewed the entry as first transcribed; these are the fixes from their findings that I checked on the scan.

- PDF 31, PDF 33: the defined terms *logarithmico-exponential function*, *L-function* and *degree* are now `term`.
- PDF 34: "Another interesting theorem is: *if f is any L-function …*" is now an unheaded `theorem` (`ch3-theorem-exponential-logarithm-bounds`), as the standing rule asks. The words "Another interesting theorem is:" stay as a paragraph before it. This reverses judgment 9 above.

## After the second AI review (19 December)

Claude and Codex reviewed the entry again after the first round of fixes. These are the fixes from that review, each checked on the scan.

- PDF 33–34: *qua* and *ex hypothesi* are `foreign xml:lang="la"`.
